# renovate-config

Shared Renovate rules for ColinCee repos. A repo uses them with:

```json
{ "extends": ["github>ColinCee/renovate-config"] }
```

Pull requests rebase only on a conflict. Rebasing whenever `main` moves reruns CI, so in a busy repo Renovate never sees a green check and never merges. A repo whose rules require up-to-date branches (homelab, flight-tracker-at-home) sets `"rebaseWhen": "behind-base-branch"` itself.

Renovate merges one pull request per repo per run, about every 4 hours, so npm, Python package and mise updates share one pull request and Actions another. Kept apart: Docker images, Python itself, Biome, security fixes and majors. A repo rule that sets `groupName` replaces these groups, so it must keep Biome and Python apart itself. Majors wait for Colin, except GitHub Actions and development tools, which merge once checks pass. Actions wait 7 days after release, the rest 3.
