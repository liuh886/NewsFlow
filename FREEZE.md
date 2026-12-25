# Newsflow Freeze Notice

- **Freeze date:** `2026-12-26` (Asia/Shanghai)
- **Status:** Paused / frozen (100% reversible)
- **Repository:** `liuh886/NewsFlow` (not archived, so workflows and documentation remain directly editable/reversible)

## Scope

1. **GitHub Actions disabled server-side:** All 16 workflow entries on GitHub are set to `disabled_manually` (none `active` and none left in `disabled_inactivity`).
   - `publication-sync.yml` and `supabase-activity.yml` had previously been `disabled_inactivity`; after the initial freeze commit (`2ad2cc19`) on `main` briefly auto-reactivated them, both were explicitly disabled to `disabled_manually` (the transient push-triggered `Sync publication state` run `51816843320` failed in 14s without pushing any changes).
2. **Scheduled triggers commented out on `main`:** The `schedule:` blocks in `.github/workflows/publication-sync.yml` and `.github/workflows/supabase-activity.yml` are commented out while preserving `workflow_dispatch:`, preventing unintended cron execution if a workflow is re-enabled prematurely.
   - Stops `publication-sync.yml` scheduled runs (`cron: '17,47 * * * *'` twice-hourly + `cron: '0 16 * * *'` daily midnight check; ~1,440–1,470 runs/month).
   - Stops `supabase-activity.yml` daily keepalive (`cron: '17 3 * * *'`; ~30 runs/month).
3. **Preserved intact (nothing deleted):**
   - Source code, git history, and feature branches remain untouched.
   - Existing Newsflow Supabase tables and data remain untouched.
   - GitHub Pages configuration (`build_type: workflow`, source `main` `/`) remains untouched.

## Shared Supabase Note

Project ref **`blgwlycfcwvsupmqyqwn`** is shared with 6 other active apps. Pausing Newsflow's daily `supabase-activity.yml` heartbeat does **not** pause that Supabase database as long as the other apps remain active. Do **not** pause or delete the shared Supabase project or Newsflow's tables unless all dependent apps are reviewed first.

## Disabled Workflows Inventory

### Active workflows present on `main` (7)

| Workflow ID | File | Name | State at freeze |
| --- | --- | --- | --- |
| `330060332` | `.github/workflows/publication-sync.yml` | Sync publication state | `disabled_manually` (+ `schedule:` commented out) |
| `327954000` | `.github/workflows/supabase-activity.yml` | Supabase activity heartbeat | `disabled_manually` (+ `schedule:` commented out) |
| `326106374` | `.github/workflows/pages.yml` | NewsFlow Frontend | `disabled_manually` |
| `326046178` | `.github/workflows/ci.yml` | NewsFlow Repository Contract | `disabled_manually` |
| `326187313` | `.github/workflows/ci-governance.yml` | CI Governance | `disabled_manually` |
| `332395831` | `.github/workflows/candidate-ingress.yml` | Candidate ingress | `disabled_manually` |
| `331152014` | `.github/workflows/paid-discovery.yml` | Paid discovery probe | `disabled_manually` |

### Retired one-shot / temporary workflow records (9, keep disabled)

| Workflow ID | File | Name | State at freeze |
| --- | --- | --- | --- |
| `329817448` | `.github/workflows/health-audit-patch.yml` | One-shot health audit patch | `disabled_manually` |
| `336109055` | `.github/workflows/issue130-closeout.yml` | Issue 130 closeout patch | `disabled_manually` |
| `336117271` | `.github/workflows/issue130-display-closeout.yml` | Issue 130 display closeout | `disabled_manually` |
| `331162227` | `.github/workflows/paid-discovery-smoke-temp.yml` | Paid discovery smoke (temporary) | `disabled_manually` |
| `331165024` | `.github/workflows/pwa-installability-diagnostic.yml` | PWA Installability Diagnostic | `disabled_manually` |
| `335105817` | `.github/workflows/reader-check-once.yml` | Reader check path update once | `disabled_manually` |
| `335107505` | `.github/workflows/reader-contract-update-once.yml` | Reader contract update once | `disabled_manually` |
| `335107011` | `.github/workflows/reader-retired-path-scan-once.yml` | Reader retired path scan once | `disabled_manually` |
| `335102558` | `.github/workflows/reader-ui-consolidate-once.yml` | Reader UI consolidate once | `disabled_manually` |

## How to Unfreeze

1. Uncomment the `schedule:` blocks in `.github/workflows/publication-sync.yml` and `.github/workflows/supabase-activity.yml` on `main` (only if scheduled automation is wanted again), and verify with `npm run check` / YAML validation.
2. Re-enable the desired core workflows on GitHub:

```bash
for wf in \
  publication-sync.yml \
  supabase-activity.yml \
  pages.yml \
  ci.yml \
  ci-governance.yml \
  candidate-ingress.yml \
  paid-discovery.yml; do
  gh workflow enable "$wf" --repo liuh886/Newsflow
done
```

3. Remove the top freeze banner from `README.md` and remove or update `FREEZE.md`.
4. Leave the 9 retired one-shot/temporary workflows disabled.

## Optional: Read-Only Repository Archive

This repo was intentionally left unarchived (`isArchived: false`) so reversing the freeze stays frictionless. If you later want GitHub to mark the repo read-only, run:

```bash
gh repo archive liuh886/Newsflow
```

(To reverse later, run `gh repo unarchive liuh886/Newsflow`.)
