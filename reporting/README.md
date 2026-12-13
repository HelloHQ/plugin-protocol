# Report Pack WebView and aggregate data

Report Pack is a desktop WebView with a Tier 1 sidecar using the existing
`compute` action. The host advertises `portfolio-valuation-coverage.v1` and
`report-pack-context.v1`. A package that requires these capabilities also
declares its minimum HelloHQ app version.

## Load the context

Send a WebView `read` with `resource: "report_pack_context_v1"`. The host
exposes it to the installed `com.hellohq.report-pack` package. It returns
the [context object](report-pack-context.schema.json) only after checking
the active workspace and this plugin's grants.

- `portfolios` is the intersection of portfolios granted for names and for
  aggregate totals in the active workspace.
- `report_types` includes Standard Financial Report (`net_worth`). Only
  Enterprise SFO and Enterprise MFO can also request Meeting-ready Pack
  (`family_meeting`), using the active workspace's verified plan.
- `initial_portfolio_id` and `initial_report_type` carry the app launch
  context. The UI preselects the portfolio only when it is in the readable list.
- `meeting_editable` permits drafting. `meeting_checkable` separately
  permits confirming a stored revision. The host applies a fresh workspace
  decision for the action being performed.
- `family_meeting_appendix` is false in the pilot.
- `export_formats` lists the permitted formats for this session. An empty
  list allows preview only. Saving always rechecks the workspace and the
  specific export permission, including after the OS save dialog.

## Generate a report

Send WebView `compute` with `function: "report"` and
[report arguments](report-pack-request.schema.json). The host validates the
portfolio selection and reapplies workspace and plan checks before
starting the sidecar. Each run is scoped to one active workspace. A plan
upgrade does not grant access to a family workspace.

The sidecar receives `context.report_pack_snapshot`, the host's
[calculated snapshot](report-pack-snapshot.schema.json). The native
Standard PDF uses the same snapshot. The decimal strings are recorded
amounts within each original currency. Coverage flags distinguish a
recorded zero from an unavailable side. Net worth requires complete
coverage on both sides. Each subtotal includes its valuation range.
The snapshot can also include verified shared interests, missing exchange
rate notices and a separately adjusted group subtotal. The optional
`evidence_revision` SHA-256 identifies the verified evidence used.

The [legacy aggregate response](portfolio-valuation-coverage.schema.json)
covers `read:aggregated_values` on the published package path. Its
`total` field retains its original JSON number representation and semantics.

## Meeting revisions

The app handles the Official Report Pack's `report_pack_*` compute
functions. The archive and its keys stay in the host.

- `report_pack_revisions` lists readable latest drafts and checked revisions.
  `report_pack_open_revision` returns the exact saved PDF and draft.
- `report_pack_save_revision` binds a draft to a generated source or a readable
  existing revision. Updates provide the expected version. A newer version
  returns a conflict so the preparer can save their edits as a separate draft.
- `report_pack_check_revision` confirms the stored PDF. Refreshing figures
  creates a draft requiring a new check.
- `report_pack_export_revision` saves a checked revision after verifying
  the active workspace and export permission. `report_pack_repair_export`
  verifies a saved file's digest or records a confirmed cancellation.
  A revision with no pending attempt returns `no_attempt`; a concurrent
  attempt in another pane returns `busy`.

For Standard, the host supplies an opaque `revision_source` on the
generated report. Once the PDF renders in preview, call
`report_pack_preview_standard_pdf` with its `source`, `name`, and
base64 `pdf`. The host accepts an external write only when the filename
and bytes match the current preview. Generated text formats use the
host's digest of each document from the same source.
