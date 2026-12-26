# Juno Ventures

Small, HTTP-only data tools published on the [Apify Store](https://apify.com/juno-ventures). Each one has a command-line client (Node.js and Python) and a copy-paste setup for the Apify MCP server, so Claude, Cursor and other AI agents can call it as a tool.

| Tool | What it does | Apify Actor | Public task | Code |
|---|---|---|---|---|
| ATS jobs | Public job postings from Greenhouse, Lever, Ashby and Workable in one schema | [ats-jobs-scraper](https://apify.com/juno-ventures/ats-jobs-scraper) | [remote tech jobs](https://apify.com/juno-ventures/ats-jobs-scraper/examples/remote-tech-jobs-greenhouse-lever-ashby) | [ats-jobs-mcp-and-cli](https://github.com/juno-ventures/ats-jobs-mcp-and-cli) |
| Website contacts | Business emails, phones, social profiles and tech signals from company websites | [website-contact-extractor](https://apify.com/juno-ventures/website-contact-extractor) | [B2B emails and socials](https://apify.com/juno-ventures/website-contact-extractor/examples/b2b-website-emails-and-socials) | [website-contact-extractor-mcp](https://github.com/juno-ventures/website-contact-extractor-mcp) |
| Domain availability | Bulk RDAP / WHOIS / DNS checks across 1,000+ TLDs, including .co.za | [domain-availability-rdap-whois](https://apify.com/juno-ventures/domain-availability-rdap-whois) | [startup brand check](https://apify.com/juno-ventures/domain-availability-rdap-whois/examples/startup-brand-domain-check) | [domain-availability-rdap-cli](https://github.com/juno-ventures/domain-availability-rdap-cli) |
| SA eTenders | South African government tenders from National Treasury's open data | [sa-etenders-feed](https://apify.com/juno-ventures/sa-etenders-feed) | [open IT tenders, last 30 days](https://apify.com/juno-ventures/sa-etenders-feed/examples/sa-open-it-tenders-last-30d) | [sa-etenders-feed-cli](https://github.com/juno-ventures/sa-etenders-feed-cli) |

## Use them from an AI agent (MCP)

Add the hosted Apify MCP server to your MCP client. The `tools` parameter pins exactly which Actors load; each becomes a tool named `{username}--{actor-name}`.

All four tools:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=juno-ventures/ats-jobs-scraper,juno-ventures/website-contact-extractor,juno-ventures/domain-availability-rdap-whois,juno-ventures/sa-etenders-feed"
    }
  }
}
```

One tool, for example ATS jobs:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=juno-ventures/ats-jobs-scraper",
      "headers": { "Authorization": "Bearer <APIFY_TOKEN>" }
    }
  }
}
```

Local stdio, for clients without remote MCP support:

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--tools", "juno-ventures/domain-availability-rdap-whois"],
      "env": { "APIFY_TOKEN": "<APIFY_TOKEN>" }
    }
  }
}
```

Without the `headers` block, clients that support OAuth open a browser sign-in to Apify on first connect. Running Actors always needs an Apify account or token. See the [Apify MCP server docs](https://docs.apify.com/mcp).

## Command line

Each code repo has a Node.js 18+ CLI and a Python 3.9+ CLI with JSON and CSV output. Set `APIFY_TOKEN` and run, for example:

```bash
node bin/domain-check.mjs --name acme --tld com,io,co.za --only-available
```
