# IronHold-Hosting

## GitHub Actions

- **No workflow starts on a commit** (owner's rule, 2026-12-26): no `push` on branches, no `pull_request`. They
  start only by hand (`workflow_dispatch`), on a version tag or a release; on a schedule only when light.
- This holds for new workflows too. The private repositories share 2000 free minutes a month: Windows counts
  2 times, macOS 10.
- Tests run locally before the push. Start a workflow on GitHub, or push a tag, only when it is really needed.
