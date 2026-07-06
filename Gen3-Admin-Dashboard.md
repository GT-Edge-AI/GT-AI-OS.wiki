# Dashboard

## Start Here

1. Open **Dashboard** after sign-in.
2. Scan the **quick-view** KPI widgets and detail panels first.
3. If you see **Platform default models incomplete**, use **Open QuickStart** or the sidebar **QuickStart** item before tenants ingest datasets or chat.
4. Drill into failing components before changing configuration elsewhere.

## Why this matters

The dashboard is the first stop for whether the deployment is safe to change or needs incident response.

## Details

The Control Panel dashboard is the operator landing page for deployment posture. It is intentionally compact: use it to confirm the current state quickly, then move into the specific admin workspace that needs action.

## What the current dashboard shows

The active Gen 3 dashboard uses compact **quick-view** widgets instead of a long list of static quick links. Each widget is clickable and routes to the relevant Control Panel workspace.

### KPI strip

The top row summarizes:

- **Users** — total and enabled counts
- **Active sessions** — recent sign-in activity (7-day window)
- **Providers** — total and enabled inference providers
- **Models** — total and enabled configured models
- **License** — status, seats, and expiry posture
- **Compliance** — whether compliance mode is enabled and which framework is active

### Detail panels

Below the KPI strip, stacked panels add drill-down context:

- **Users** — role breakdown (operator vs tenant roles)
- **Models & providers** — deployment default model IDs with configured/disabled status, plus registry enabled/total counts by model type
- **License** — seat usage and grace-period signals
- **Compliance** — framework label and ISO 42001 add-on posture
- **Access activity** — 7-day authentication summary
- **Recent authentication events** — latest sign-in/session events

### Platform default models banner

When deployment default models are incomplete, the dashboard shows a **Platform default models incomplete** banner with **Open QuickStart** and a link to **Default Models**. Resolve this before tenants rely on chat, embeddings, or GT Helper defaults. See [QuickStart](gen3-admin/quickstart).

### Sidebar QuickStart and collapsible navigation

Super Admins with incomplete setup see **QuickStart** in the Control Panel sidebar (with completion percent until finished). The Control Panel sidebar can collapse to an icon-only rail via the chevron toggle; your preference persists in the browser.

## When to use the dashboard

Use it at the start of an operator session to answer questions like:

- Is the deployment licensed and healthy enough for routine operations?
- Are user counts or license seats higher than expected?
- Which admin page should I open next?

## What the dashboard is not

The dashboard is not a full operational console. It does not replace the detailed pages for:

- [Users](gen3-admin/users)
- [License](gen3-admin/licenses)
- [Financial Controls](gen3-admin/financial-controls)
- [Settings](gen3-admin/settings)

## Recommended operator pattern

1. Check the dashboard summary.
2. Identify the area that needs action.
3. Move immediately into the dedicated workspace.
4. Return later only for a fresh top-level posture check.

## Best practices

- Treat the dashboard as a quick posture checkpoint, not a place for deep configuration.
- Use the license stats here as an early warning, then confirm details on [License](gen3-admin/licenses).
- Use the user totals here as a summary, then move to [Users](gen3-admin/users) for actual changes.

## Related pages

- [QuickStart](gen3-admin/quickstart)
- [Users](gen3-admin/users)
- [Models](gen3-admin/models)
- [License](gen3-admin/licenses)
- [Financial Controls](gen3-admin/financial-controls)
