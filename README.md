# Refery jobs for Claude

Find open roles at startups and tech companies that fit your CV, without leaving Claude.

Share your CV or LinkedIn profile in the chat and ask "which open roles fit me?". Claude reads it, works out the titles you could do next, searches open roles read from company careers pages, and gives you the best five to ten: why each fits, one thing to check, and the link to apply on the company's own page.

You can also just ask: "senior product designer roles in New York paying $180k+", or "what is Anthropic hiring for?".

## What is in this plugin

- **Connector**: the Refery jobs MCP server at `https://refery.io/mcp` (in `.mcp.json`). You sign in once with Google.
- **Skill**: `find-roles` (in `skills/find-roles/SKILL.md`), which tells Claude how to turn a CV into a good search and how to present the results.

The connector has three read-only tools:

| Tool | What it does |
|---|---|
| `match_my_profile` | Open roles for a set of titles and filters (place, remote, level, company stage, pay floor). Up to 25. |
| `search_roles` | Browse by words, company and the same filters. Ten a page. |
| `role_details` | What one to five roles ask for, their pay and the link to apply. |

## What it runs, sends and fetches

- It runs no code on your computer. There are no hooks, scripts or local servers.
- It connects to one remote server, `https://refery.io/mcp`, over HTTPS.
- What Claude sends to it: role titles and search filters, and role ids. Never your CV, your name or your contact details; the skill tells Claude not to, and the tools do not accept them.
- Sign-in: Google sign-in asks only for your name, email and Google account id (`openid email profile`).
- What Refery keeps: your Google name and email, and a log of each search (the tool, the titles and filters, how many roles came back). Nothing else about you.
- What comes back: open roles, each with its title, company, place, pay where listed and the link to the company's own posting.

Privacy policy: https://refery.io/privacy

## Install

In Claude Code:

```bash
claude plugin marketplace add J00-es/refery-jobs-plugin
```

```bash
claude plugin install refery-jobs@refery
```

In Claude (web, desktop or mobile), add `https://refery.io/mcp` as a connector under Settings, Connectors.

## Cost

Free. Refery runs no AI model for your searches: your own Claude reads your CV, and the search is a plain database query.

## Support

hello@refery.io

## License

MIT
