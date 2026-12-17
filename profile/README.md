<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://checklane.sh/assets/email/checklane-logo-dark.png">
    <img alt="Checklane" src="https://checklane.sh/assets/email/checklane-logo.png" width="200">
  </picture>
</p>

<h3 align="center">Fast, affordable CI for teams shipping with agents.</h3>

<p align="center">
  <a href="https://checklane.sh">Website</a> ·
  <a href="https://checklane.sh/docs">Docs</a> ·
  <a href="https://checklane.sh/pricing">Pricing</a> ·
  <a href="https://checklane.sh/compare/github">Compare with GitHub</a> ·
  <a href="https://checklane.sh/github-actions-cost-calculator">Cost calculator</a>
</p>

<br>

Checklane runs your GitHub Actions jobs on AMD Ryzen Zen 5 runners for 75% less than GitHub. Your existing actions, secrets, service containers and caches work as they do on GitHub.

- 3,000 free minutes a month on 2 vCPUs.
- $0.001 per vCPU-minute on every machine size, billed by the second.
- Linux x64 runners from 2–16 vCPUs with 8–64 GB of memory, plus 10 GB of repository cache included.
- Every job runs in a fresh, isolated virtual machine hosted in Europe and destroyed when the job ends.

Switch a job by changing one line in your workflow:

```yaml
jobs:
  test:
    runs-on: checklane
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

Pick a specific size with `checklane-2vcpu`, `checklane-4vcpu`, `checklane-8vcpu` or `checklane-16vcpu`.

## Public repositories

| Repository | What it does |
| --- | --- |
| [checklane/disk](https://github.com/checklane/disk) | GitHub Action that mounts persistent disks between runs (coming soon). |
| [checklane/setup-php](https://github.com/checklane/setup-php) | Fork of `shivammathur/setup-php` with `use_builds_cache: true` on Checklane runners. |
| [checklane/guide-examples](https://github.com/checklane/guide-examples) | Runnable GitHub Actions workflow examples from the Checklane guides. |

## For AI agents

Connect Claude, Cursor, VS Code or Codex to the remote [MCP server](https://checklane.sh/docs/organization/mcp) at `https://mcp.checklane.sh` to read failed step logs, inspect per-step CPU and memory, check cache and spend, or re-run failed jobs.

You can also install Checklane’s [agent skills](https://checklane.sh/docs/skills) (`move-to-checklane`, `make-ci-more-efficient`, `fix-flaky-tests`):

```sh
npx skills add https://checklane.sh --skill move-to-checklane
```

Machine-readable docs live at [llms.txt](https://checklane.sh/llms.txt) and the public runner pricing API is described in [openapi.json](https://checklane.sh/openapi.json).

Questions? Email [support@checklane.sh](mailto:support@checklane.sh).
