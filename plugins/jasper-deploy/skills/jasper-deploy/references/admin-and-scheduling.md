# Deploy options, input controls, scheduling, admin

Deep reference for `deploy_report.ps1` options, input controls, jobs/alerts, and
the admin services (permissions, attributes, users/roles/orgs, async run, options,
cache). `$skill` = the skill's `scripts/` dir; credentials resolve as in SKILL.md.

## Deploy — `deploy_report.ps1` (full options)
Wraps the jrxml in a reportUnit descriptor (jrxml inlined as base64) and PUTs it
to `/rest_v2/resources`, creating intermediate folders. JRS compiles the jrxml
server-side on first run.
```powershell
& $skill\deploy_report.ps1 `
    -Jrxml report\orders_by_region.jrxml `
    -TargetUri /reports/sales/orders_by_region `
    -Label "Orders by Region" `
    -DataSourceUri /datasources/sales_pg
```
Verified working: a live deploy returns `201 Created` and the report unit is
retrievable at its URI. The `-DataSourceUri` must already exist (see
data-and-semantic-layer.md). Re-deploying an existing report without `-Overwrite`
fails `409 versions not match` (optimistic locking).

Also:
- **`-Overwrite`** passes `?overwrite=true`. Observed on 10.0.0 this is NOT an
  in-place update: the unit is re-created (version 0, new creationDate) and its
  `inputControls` are dropped unless the body carries them (`deploy_report.ps1`
  now carries the live list over). It is still refused with `403 resource.in.use`
  while a dashboard references the report -- recompose with `-Replace` first
  (G21, G61).
- **SQL lint** (on by default): blocks a query that begins with `WITH`/non-`SELECT`
  before deploying (the JRS security validator rejects it at fill time anyway).
  `-SkipSqlLint` overrides.
- **`-ResourceFiles "name=path"`** — embed companion resources (resource bundles,
  images) in the report unit.

### Static input controls — `-Control "param:kind[:label[:extra]]"` (repeatable)
Attaches a JRS input control to the matching `$P{param}`, so the report prompts.
`kind` = `select`/`multiselect` (extra = `Food;Drink;…`, or `Label=value;…`) or
`single` (extra = `text|number|date|datetime`). Controls are created as standalone
repository resources under `<report>_controls/` and referenced (the verified
pattern — embedding controls in the report unit is rejected). Verify with
`GET /rest_v2/reports/{uri}/inputControls`.

### Query-backed controls — `-QueryControl` / `-QueryMultiControl` (`string[]`)
Controls whose option list comes from SQL. Format `"param|valueCol|visibleCols|SQL"`
(`|`-delimited; SQL is last so it may contain `|`; `visibleCols` comma-separated,
defaults to `valueCol`). Each gets a companion `query` resource on the report's
datasource (so `-DataSourceUri` is required). **Cascading:** reference a parent
control as `$P{parent}` in a child's SQL and pass the parent earlier in the array
— the child's options then filter by the parent's selection. (single = inputControl
type 4, multi = type 7.) **Verified end-to-end:** a Product_Family →
Product_Department cascade returns 16 / 4 / 6 departments for Food / Drink /
Non-Consumable via
`GET /rest_v2/reports/{uri}/inputControls/{child}/values?{parent}=…`. PowerShell
arrays take comma-separated values (`-QueryControl $a,$b`), not a repeated flag.

## Browse / delete deployed resources
```powershell
# list a folder's contents (drop &type= to see all resource kinds)
curl.exe -s -u "${user}:${pass}" "http://localhost:8081/jasperserver-pro/rest_v2/resources?folderUri=/reports/sales&recursive=true&type=reportUnit"
# delete one resource (204 No Content on success); the repo URI is appended after /rest_v2/resources
curl.exe -s -u "${user}:${pass}" -X DELETE "http://localhost:8081/jasperserver-pro/rest_v2/resources/reports/sales/orders_by_region"
```
Deleting a folder is recursive (removes the report units inside it). To redeploy
in bulk, loop `deploy_report.ps1 -Overwrite` over the `report\*.jrxml` files.

## Schedule a job — `schedule_job.ps1`
Recurring / triggered / one-off report delivery to the repository and/or by email
(thin wrapper over the `jobs` REST service; resolves creds like `deploy_report.ps1`
and passes its JSON body from a file). **Verified end-to-end** (create→list→get→
delete round-trips, wired into `smoke_test.ps1`).
```powershell
# one-off PDF saved to the repo at a future date
& $skill\schedule_job.ps1 -ReportUri /reports/sales/orders_by_region `
    -Label "Orders by region" -StartDate "2026-12-01 09:00:00"
# every day forever, two formats, emailed
& $skill\schedule_job.ps1 -ReportUri /reports/sales/orders_by_region `
    -StartType now -OccurrenceCount -1 -RecurrenceInterval 1 -RecurrenceIntervalUnit DAY `
    -OutputFormats PDF,XLSX -MailTo ops@example.com
& $skill\schedule_job.ps1 -Action list -ReportUri /reports/sales/orders_by_region  # list/get/delete (-Id N)
```
`-StartType` `now|at` (default `at` if `-StartDate` given). For a recurring job set
`-OccurrenceCount -1` plus `-RecurrenceInterval`/`-RecurrenceIntervalUnit`
(`MINUTE|HOUR|DAY|WEEK`). `-Parameters @{p="v"}` bakes in report params.

### Pause / resume / restart, state, snapshot / restore (1.4.0)
Plan by default; `-Apply` writes under a journaled run (undo with
`recover_run.ps1 -RunId <id> -Rollback -Apply`). A prod profile also needs
`$env:JRS_ALLOW_PROD_WRITE = '1'` set by a human.
```powershell
& $skill\schedule_job.ps1 -Action state  -Id 101,103            # read-only: id, state, next fire, label
& $skill\schedule_job.ps1 -Action pause  -Id 101,103            # plan
& $skill\schedule_job.ps1 -Action pause  -Id 101,103 -Apply     # pauses only the jobs that are NORMAL/EXECUTING
& $skill\schedule_job.ps1 -Action resume -Id 101 -Apply         # missed triggers are NOT re-run
& $skill\schedule_job.ps1 -Action pause  -All -Apply            # every job, as an explicit id list
& $skill\schedule_job.ps1 -Action snapshot                      # read-only -> out\job-snapshots\<env>-<ts>.json
& $skill\schedule_job.ps1 -Action restore -Snapshot <file> -Apply
```
- **Never an empty list (G66).** The REST service treats an empty pause/resume
  list as "every job"; the script refuses one, and `-All` is expanded to ids.
  Selecting nothing (no `-Id`, no `-All`) is an error.
- Rollback of a pause resumes exactly the jobs that run paused; jobs that were
  already paused stay paused.
- `restart` is "restart FAILED jobs" (REST ref p.231-232): it creates a one-shot
  copy of each listed job that is in an error state and runs it now. NORMAL,
  EXECUTING and PAUSED jobs are skipped, `-All` is refused, and the run is
  journaled as irreversible.
- `restore` matches a snapshot job by id only when its label and report URI
  also agree (after an export/import rebuild an id can belong to another job),
  else by label + report URI (one match only); unmatched or vanished jobs are
  listed and make the exit code 2. EXECUTING counts as running. A snapshot
  taken on another server URL / env is refused (exit 2) unless
  `-AllowOtherServer` (same scheduler under a new URL).
- Changing a job's owner is not possible through the UI or REST. The KB's route
  is a direct `UPDATE jireportjob SET owner = ...` on the repository database:
  a DBA change after a DB backup, never run by the skill.

## Copy / move a resource -- `relocate_resource.ps1` (1.4.0)
Copy (POST) or move (PUT) ONE resource into another folder; it keeps its name.
Plans by default; `-Apply` writes under a journaled run (rollback: delete the
copy, re-import an overwritten target from its backup, or move it back).
```powershell
& $skill\relocate_resource.ps1 -Source /reports/a/orders_by_region -TargetFolder /reports/b           # plan
& $skill\relocate_resource.ps1 -Source /reports/a/orders_by_region -TargetFolder /reports/b -Move -Apply
& $skill\relocate_resource.ps1 -Source /reports/a/orders_by_region -TargetFolder /reports/new -CreateFolders -Apply
```
Refused with exit 2 and no write: missing source; folder source (v1 is single
resources only); target folder equal to the source's folder; existing target
without `-Overwrite`; `-Move -Overwrite`; the repository root; a move of a
resource a dashboard uses (G67); a missing target folder without
`-CreateFolders`. The checks fail closed: when the folder or dashboard lookup
cannot answer, the relocate is refused. A move of a report that scheduled jobs
run is NOT refused: the server repoints the jobs to the new URI (STAGE 10.0,
2026-11-19), so the plan prints a WARNING naming them, because their output
folder stays where it was; a failed job lookup is a warning too. A copy/move the
server refuses (4xx) is journaled SKIPPED, so a rollback does not touch it.

## Data alert — `manage_alert.ps1`
Fire a notification when a watched numeric report element crosses a threshold:
```powershell
& $skill\manage_alert.ps1 -ReportUri /reports/sales/orders_by_region `
    -Label "Edge count high" -ElementUuid <element-uuid> -Operator ">" `
    -Threshold 500000 -MailTo ops@example.com
& $skill\manage_alert.ps1 -Action list -ReportUri /reports/sales/orders_by_region  # list/get/delete (-Id N)
```
`-ElementUuid` is the design `uuid` of the JR7 `<element>` to watch (the alerts UI
captures it by click; via REST you supply it — creation only validates the
descriptor shape, not element existence, so it's resolved at fire time).
`-Operator` accepts the JRS enums (`equals|notEqual|less|lessOrEqual|greater|
greaterOrEqual`) or the symbols `== != < <= > >=`. Firing drives the
evaluate→notify pipeline to the SMTP send; actual delivery needs a reachable mail
host configured server-side (see the alerts section of `references/jrs-rest-api.md`).
**Two shape gotchas the script handles** (both surfaced as `400` otherwise): the
alert's `mailNotification.toAddresses` is a wrapper object `{address:[…]}`, **not**
a bare array (unlike jobs); and `baseOutputFilename` is required even for an
email-only alert.

## Async report run — `run_report_async.ps1`
Run a report through the `reportExecutions` service (submit → poll `…/status` until
`ready` → download `…/outputResource`). The proper path for large/slow fills that
time out on the synchronous `/reports/{uri}.{fmt}` endpoint. The final download
uses a direct `curl -o` so binary output is byte-intact. **Verified** (32 KB PDF
round-trip). (Raw curl recipe is in reports.md.)
```powershell
& $skill\run_report_async.ps1 -ReportUri /reports/foodmart/top_5_customers_revenue -OutFile out\rpt.pdf
& $skill\run_report_async.ps1 -ReportUri /reports/sales/orders_by_region_param `
    -Format xlsx -Parameters @{ minOrders = 100 } -OutFile out\orders.xlsx
```

## Saved report options — `manage_options.ps1`
Named saved sets of input-control values stored beside a report
(`/rest_v2/reports{uri}/options`). **Verified** create→list→run→delete on
`county_summary_param`/`minEdges` (the 50k option ran to the 17-county filtered
PDF). **Gotcha:** to *run* with the saved values, run the option's OWN sibling URI
as a report (`GET /reports/<folder>/<id>.pdf`) — a `?reportOptions=<id>` query on
the report URL does **not** apply them.
```powershell
$rpt = "/reports/foodmart/sample_report"
& $skill\manage_options.ps1 -Action create -ReportUri $rpt -Label Food_Snacks -Values @{ category="Food"; department=@("Snacks","Dairy") }
& $skill\manage_options.ps1 -Action list   -ReportUri $rpt
& $skill\manage_options.ps1 -Action run    -ReportUri $rpt -Id Food_Snacks -OutFile out\opt.pdf
& $skill\manage_options.ps1 -Action delete -ReportUri $rpt -Id Food_Snacks
```

## Clear a server cache — `manage_cache.ps1`
`DELETE /rest_v2/caches/{id}` (invalidate the Ad Hoc / query result cache after the
data changes). The service is DELETE-only — there is no list-all GET. **Verified:**
`queryCache` → `204`.
```powershell
& $skill\manage_cache.ps1 -CacheId queryCache
```

## Permissions — `manage_permissions.ps1`
Get/set/clear repository ACLs via the `permissions` service:
```powershell
& $skill\manage_permissions.ps1 -Action get   -Uri /reports/sales -Effective
& $skill\manage_permissions.ps1 -Action set   -Uri /reports/sales -Recipient role:/ROLE_USER -Mask 30
& $skill\manage_permissions.ps1 -Action clear -Uri /reports/sales      # back to inherited (204)
```
`-Recipient`/`-Mask` are parallel arrays (one mask per recipient); `set` uses
`Content-Type: application/collection+json` (NOT `…collection.permission+json`,
which `415`s). Masks: 1=administer, 2=read+delete, 18=read+write, 30=read-only,
32=execute-only. **Verified:** set → confirm → clear round-trip.

## Attributes — `manage_attributes.ps1`
Get/set/delete a key-value attribute at server / org / user scope (usable in
datasource/report expressions as `{attribute('name')}`):
```powershell
& $skill\manage_attributes.ps1 -Scope server -Action set -Name dbHost -Value db.prod.internal
& $skill\manage_attributes.ps1 -Scope user   -UserName jdoe -Action set -Name region -Value west
& $skill\manage_attributes.ps1 -Scope server -Action delete -Name dbHost
```
**Verified:** server-scope set → get → delete round-trip. **Two gotchas the script
handles:** (1) a bare `PUT /attributes` REPLACES ALL ~134 system attributes, so the
server scope is **always `?name=`-scoped**; (2) PowerShell 5.1 treats `?` as a
variable-name char, so the path is built with `${base}` braces (else `"$base?name"`
silently drops the base and `405`s).

## Usage / access events (psql; no REST surface)
"Who ran what" lives only in the repository *metadata* PostgreSQL (table
`jiaccessevent`, populated when access-event auditing is ON). There is no REST
surface for it, so query it read-only with `psql`, using the `repoDb`
connection from `jrs.config.json` (default `localhost:5433/jasperserver`):
```powershell
psql -h localhost -p 5433 -U postgres -d jasperserver -X -c "select count(*) from jiaccessevent"
```
Join `jiaccessevent.resource_id` to `jiresource`/`jiresourcefolder` for URIs and
to `jiuser` for user names; filter `updating = false` for reads only.
**Gotcha (G59):** the live metadata DB is the JRS-**bundled** PostgreSQL on
**:5433**; a stale decoy `jasperserver` DB on :5432 has an EMPTY
`jiaccessevent`. `doctor.ps1` flags a 0-row result.

## Diagnostic log collectors (REST)
The supported way to capture server-side logs around a failing report without
trawling catalina.out: start a collector, reproduce, stop, download the bundle.
Lifecycle **verified** on `/rest_v2/diagnostic/collectors`:
- start: `POST` `{name, verbosity}` -> 200 `{id, status: RUNNING}`
- stop: `PUT .../{id}` with the same body and `status: STOPPED` -> 200
  `SHUTTING_DOWN` (finishes async)
- download: `GET .../{id}/content` (`Accept: application/zip`)
- list: `GET` (204 when none); delete: `DELETE .../{id}`

No wrapper script ships since 2.0; call these with the REST helpers in
`_jrs_common.ps1` (`Invoke-JrsRest`, `Invoke-JrsDownload`).
**Sharp edges (gotchas.md G53/G54):** a bare collection
DELETE wipes ALL collectors (always DELETE by `{id}`); the zip's
`diagnostic.log.jsEncrypted` is encrypted with the server key (a support
bundle — only `collectorSettings.xml` is plaintext); collector names must be
unique among live collectors (duplicate → `400` validateName); and **verbosity
stays at the `LOW` default** — starting a `HIGH` collector breaks every
type-filtered repository search on JRS 10.0.0 until Tomcat restarts (G54).

## Users, roles & organizations (admin)
Tenant/identity administration over the REST v2 `users`, `roles`, and
`organizations` services. All resolve credentials the same way as the other scripts
and pass JSON bodies from a file. **Verified end-to-end** (create→get→delete
round-trips for roles and users; org list + read).

**`manage_users.ps1`** — user CRUD + role assignment. `create`/`delete`/`get` hit
`/rest_v2/users/{username}` (or `/rest_v2/organizations/{org}/users/{username}` when
`-Organization` is given); `PUT` both creates and updates (idempotent on username).
**Gotcha:** the JRS auth password is `-JrsPassword` here, because `-Password` is the
*new user's* initial password.
```powershell
& $skill\manage_users.ps1 -Action list   -Organization organization_1
& $skill\manage_users.ps1 -Action create -UserName jdoe -FullName "Jane Doe" `
    -Password "Secret123!" -Roles ROLE_USER,ROLE_ADMINISTRATOR -Organization organization_1
& $skill\manage_users.ps1 -Action delete -UserName jdoe -Organization organization_1
```

**`manage_roles.ps1`** — role CRUD (`/rest_v2/roles/{name}`, `PUT` create/update).
Pass `-Organization` for a tenant-scoped role.
```powershell
& $skill\manage_roles.ps1 -Action list
& $skill\manage_roles.ps1 -Action create -Name ROLE_ANALYST -Organization organization_1
& $skill\manage_roles.ps1 -Action delete -Name ROLE_ANALYST -Organization organization_1
```

**`manage_organizations.ps1`** — organization (tenant) CRUD. **Gotcha:** create is
**POST on the collection** (`/rest_v2/organizations?createDefaultUsers=true`, WADL
id `putOrganization`), not a `PUT {id}`; `update` is a read-modify-write `PUT {id}`
(so e.g. setting `-Theme` doesn't blank other fields) — the same `{"theme":…}`
activation `deploy_theme.ps1 -Activate` performs.
```powershell
& $skill\manage_organizations.ps1 -Action list
& $skill\manage_organizations.ps1 -Action create -Id acme -TenantName "ACME Inc"
& $skill\manage_organizations.ps1 -Action update -Id organization_1 -Theme corporate
& $skill\manage_organizations.ps1 -Action delete -Id acme
```
