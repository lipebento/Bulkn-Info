# Bulkn-Info

**The public information site for [Bulkn](https://apps.apple.com/), an iOS weightlifting app.**
Served by GitHub Pages from `main`. Nothing here is application code — the app lives in a separate
repository.

It exists for two URLs that App Store Connect requires and an app repository cannot serve:

| Page | URL | Needed for |
|---|---|---|
| [Privacy Policy](privacy.md) | `/privacy/` | External TestFlight, and App Review 5.1.3 (any HealthKit app) |
| [Support](support.md) | `/support/` | App Store submission |

## Editing

Write Markdown. Jekyll renders it with the `jekyll-theme-cayman` theme; there is no build step to
run locally and no HTML to hand-edit.

**Except `privacy.md`, which is generated — do not edit it here.** Its claims are grounded in the
app's source, so the commit that adds a network call or an SDK has to be the commit that updates
the policy, and it cannot do that from this repository. The source of truth is
`Docs/privacy-policy.md` in the app repo; publish a change with:

```bash
python3 Tools/sync-privacy-policy.py ../Bulkn-Info
```

run from the app repo's root. The script strips the internal notes, adds the front matter, and
refuses to write while the policy still contains an unfilled placeholder.

## A note on builds

**This repository holds no `.ipa`.** An App Store–signed archive — which is what the app's pipeline
produces — cannot be installed on a device at all, and an Ad Hoc one would need every tester's
device UDID registered, would expire in twelve months, and would publish those UDIDs inside its
embedded provisioning profile. TestFlight does the job properly. If a build artifact ever needs to
live somewhere, it belongs in a GitHub *Release* rather than in git history.
