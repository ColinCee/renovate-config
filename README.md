# renovate-config

Shared Renovate rules for ColinCee repos. A repo uses them with:

```json
{ "extends": ["github>ColinCee/renovate-config"] }
```

Pull requests rebase only on a conflict. Rebasing whenever `main` moves reruns CI, so in a busy repo Renovate never sees a green check and never merges. A repo whose rules require up-to-date branches (homelab, flight-tracker-at-home) sets `"rebaseWhen": "behind-base-branch"` itself.
