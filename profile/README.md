<p>
  <a href="https://checklane.sh">
    <img src="https://raw.githubusercontent.com/checklane/.github/main/profile/banner.png" alt="Checklane: Fast GitHub Actions runners, for 75% less." width="100%">
  </a>
</p>

[checklane.sh](https://checklane.sh) · [Docs](https://checklane.sh/docs) · [Pricing](https://checklane.sh/pricing) · [Compare](https://checklane.sh/compare/github) · [Status](https://status.checklane.sh)

Fast, affordable CI for teams shipping with agents. Checklane runs your GitHub Actions on faster machines for 75% less than GitHub. Start with 3,000 free minutes every month.

## What’s included

- **75% less than GitHub:** $0.001 per vCPU-minute on every machine size, billed by the second.
- **Your own machine for every job:** every job gets a clean virtual machine that nobody else uses, from 2 to 16 vCPUs.
- **Caching for GitHub Actions:** your cache is stored right next to our runners, with 10 GB per repository included.
- **Your agents see what failed, right away:** connect your agent to our MCP server. It gets the log of the failed step in one call.

## Connect your agent

Add the remote MCP server at `https://mcp.checklane.sh`:

```sh
claude mcp add --transport http checklane https://mcp.checklane.sh
```

Or install Checklane’s agent skills:

```sh
npx skills add https://checklane.sh --skill move-to-checklane
```

## Public repositories

- [`checklane/disk`](https://github.com/checklane/disk): mount persistent cache disks between jobs (coming soon).
- [`checklane/setup-php`](https://github.com/checklane/setup-php): `setup-php` with build caching enabled on Checklane runners.
- [`checklane/guide-examples`](https://github.com/checklane/guide-examples): runnable workflow examples from the Checklane guides.
