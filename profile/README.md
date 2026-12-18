<p>
  <a href="https://checklane.sh">
    <img src="https://raw.githubusercontent.com/checklane/.github/main/profile/banner.png" alt="Checklane: Fast GitHub Actions runners, for 75% less." width="100%">
  </a>
</p>

[checklane.sh](https://checklane.sh) · [Docs](https://checklane.sh/docs) · [Pricing](https://checklane.sh/pricing) · [Compare](https://checklane.sh/compare/github) · [Status](https://status.checklane.sh)

Checklane runs your GitHub Actions on AMD Ryzen Zen 5 virtual machines for 75% less than GitHub, billed by the second with caching built in. Start with 3,000 free minutes every month on 2 vCPUs.

## What’s included

- **Isolated Linux x64 runners:** 2 to 16 vCPUs with 8 to 64 GB of memory, built from GitHub’s own Ubuntu images.
- **Built-in caching:** 10 GB per repository stored next to the runners, plus persistent disks via [`checklane/disk`](https://github.com/checklane/disk).
- **MCP server & agent skills:** connect Claude, Cursor, VS Code or Codex to read failed step logs and re-run failed jobs.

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

- [`checklane/disk`](https://github.com/checklane/disk): mount persistent cache disks between jobs.
- [`checklane/setup-php`](https://github.com/checklane/setup-php): `setup-php` with build caching enabled on Checklane runners.
- [`checklane/guide-examples`](https://github.com/checklane/guide-examples): runnable workflow examples from the Checklane guides.
- [`checklane/mcp`](https://github.com/checklane/mcp): remote MCP server setup and tool reference for `https://mcp.checklane.sh`.
