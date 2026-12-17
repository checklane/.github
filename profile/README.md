<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://checklane.sh/assets/email/checklane-logo-dark.png">
    <img alt="Checklane" src="https://checklane.sh/assets/email/checklane-logo.png" width="180">
  </picture>
</p>

### Fast, low-cost CI you don’t have to think about.

[Website](https://checklane.sh) · [Docs](https://checklane.sh/docs) · [Pricing](https://checklane.sh/pricing) · [Compare](https://checklane.sh/compare/github) · [Cost calculator](https://checklane.sh/github-actions-cost-calculator) · [Status](https://status.checklane.sh)

---

Checklane runs your GitHub Actions on AMD Ryzen Zen 5 runners for 75% less than GitHub, with caching already set up. Every job gets a clean, isolated Linux virtual machine built from GitHub’s own Ubuntu images, billed by the second at $0.001 per vCPU-minute. Start with 3,000 free minutes every month on 2 vCPUs.

## Platform

- **Runners:** Linux x64 virtual machines from 2 to 16 vCPUs with 8 to 64 GB of memory. Up to 64 concurrent vCPUs per organization.
- **Caching:** 10 GB of repository cache stored next to the runners, with built-in dependency caching for npm, pnpm, Go and more.
- **Persistent disks:** Mount heavy directories like `node_modules` or Go’s build cache directly between jobs with [`checklane/disk`](https://github.com/checklane/disk).
- **Spend limits:** Daily, weekly or monthly spend limits on prepaid credit that never expires.
- **MCP server:** Connect Claude, Cursor, VS Code or Codex to inspect runs, read failed step logs and re-run failed jobs directly.

## Quick start

Point any Linux job in your existing workflow at Checklane:

```yaml
jobs:
  test:
    runs-on: checklane
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

Target a specific machine size with `checklane-2vcpu`, `checklane-4vcpu`, `checklane-8vcpu` or `checklane-16vcpu`.

## Repositories

| Repository | Description |
| --- | --- |
| [`checklane/disk`](https://github.com/checklane/disk) | GitHub Action for mounting persistent cache disks between runs. |
| [`checklane/setup-php`](https://github.com/checklane/setup-php) | Fork of `shivammathur/setup-php` with `use_builds_cache: true` on Checklane runners. |
| [`checklane/guide-examples`](https://github.com/checklane/guide-examples) | Runnable GitHub Actions workflow examples from the Checklane guides. |

## MCP & agent skills

Connect your coding agent to the remote MCP server at `https://mcp.checklane.sh`:

```sh
claude mcp add --transport http checklane https://mcp.checklane.sh
```

Or install Checklane’s agent skills (`move-to-checklane`, `make-ci-more-efficient`, `fix-flaky-tests`) from `https://checklane.sh`:

```sh
npx skills add https://checklane.sh --skill move-to-checklane
```

---

[Documentation](https://checklane.sh/docs) · [MCP setup](https://checklane.sh/docs/organization/mcp) · [llms.txt](https://checklane.sh/llms.txt) · [OpenAPI](https://checklane.sh/openapi.json) · [support@checklane.sh](mailto:support@checklane.sh)
