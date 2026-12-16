# Pravko for Claude

Pravko (https://www.pravko.bg) is the data layer for Bulgarian law. This plugin connects Claude to Pravko's primary legal sources and adds a research skill that reads, quotes, verifies, and cites them.

## What is included

### MCP Server (`pravko`, read-only)

Connects to `https://www.pravko.bg/api/mcp` over Streamable HTTP with OAuth sign-in and exposes seven read-only tools:

- `search`: search Bulgarian acts and articles in force, court decisions (ВКС, ВАС, КС, appellate and lower courts, EU Court), administrative practice (НАП, НОИ, КЗП, КЗЛД, and official EU guidance), official forms, Commercial Register company profiles, Parliament bills since 2001, and the EU consolidated financial sanctions list.
- `fetch`: read any source by ID, including legislative history (`history:<lawId>`), historical EU consolidated versions (`asOf`), and official English texts of EU acts and EU Court judgments (`lang: "en"`).
- `get_article`: read a specific article by act name or abbreviation and article number, along with neighbouring articles and citing court decisions.
- `check_citation`: verify 1 to 25 verbatim quotes against stored Bulgarian statute text, court decisions, or official English EU articles.
- `legal_facts`: read live-verified statutory rates, thresholds, floors, ceilings, limitation periods, and deadline facts, with automatic withholding if a statute changed.
- `compliance_calendar`: generate a Bulgarian ЕООД filing and payment calendar for a calendar year and company profile, listing covered items alongside explicit `notCovered` and `withheld` disclosures.
- `treaty_coverage`: check live whether Bulgaria holds a double-taxation treaty with a given country.

### Skill (`bulgarian-legal-research`)

A structured research method for Bulgarian and EU legal questions: name the right acts, search in Bulgarian legal terminology, read before quoting, verify quotes with `check_citation`, pull statutory figures from `legal_facts`, check treaties via `treaty_coverage`, and cite every primary source with its URL.

## Install

- **Claude web and desktop (connector):** [Add Pravko in Claude](https://claude.ai/directory/connectors/pravko)
- **Claude Code (plugin):**

```text
/plugin install pravko --marketplace pravko-bg/pravko-plugin
```

- **API key setup for automation:**

```bash
claude mcp add --transport http pravko https://www.pravko.bg/api/mcp \
  --header "Authorization: Bearer YOUR_PRAVKO_API_KEY"
```

When you install the plugin and run your first tool call, Claude opens Pravko's OAuth sign-in flow. Free accounts include 200 requests per month; Pro and Max subscriptions include the API and court practice search, with optional prepaid credits beyond the monthly allowance.

## Data and security

- This plugin contains no local executable code, hooks, or scripts.
- Tool calls communicate only with `https://www.pravko.bg/api/mcp` over HTTPS using your Pravko OAuth token or API key.
- Every tool is read-only; Pravko never writes to your account or external systems.
- Each tool call sends only the tool arguments (search terms, source IDs, act/article references, quotes to check, or company profile flags) and your sign-in credential.
- Pravko logs call metadata (time, tool, status) to count usage and does not store search queries against your account.

## Disclaimer

Pravko provides legal information, not legal advice. For decisions about a specific case, consult a qualified lawyer.

Support: admin@pravko.bg | Privacy: https://www.pravko.bg/privacy#api | Terms: https://www.pravko.bg/terms
