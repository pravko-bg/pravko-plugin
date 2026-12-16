# Pravko for Claude

[Pravko](https://www.pravko.bg) is the data layer for Bulgarian law. This plugin connects Claude to Pravko's primary legal sources (`https://www.pravko.bg/api/mcp`) and adds a research skill (`bulgarian-legal-research`) that reads, quotes, verifies, and cites them.

## What Pravko holds

Pravko exposes seven read-only tools over HTTPS:

- `search`: search Bulgarian acts and articles in force, court decisions (ВКС, ВАС, КС, appellate and lower courts, EU Court), administrative practice (НАП, НОИ, КЗП, КЗЛД, and official EU guidance), official forms, Commercial Register company profiles, Parliament bills since 2001, and the EU consolidated financial sanctions list.
- `fetch`: read any source by ID, including legislative history (`history:<lawId>`), historical EU consolidated versions (`asOf`), and official English texts of EU acts and EU Court judgments (`lang: "en"`).
- `get_article`: read a specific article by act name or abbreviation and article number, along with neighbouring articles and citing court decisions.
- `check_citation`: verify 1 to 25 verbatim quotes against stored Bulgarian statute text, court decisions, or official English EU articles.
- `legal_facts`: read live-verified statutory rates, thresholds, floors, ceilings, limitation periods, and deadline facts, with automatic withholding if a statute changed.
- `compliance_calendar`: generate a Bulgarian ЕООД filing and payment calendar for a calendar year and company profile, listing covered items alongside explicit `notCovered` and `withheld` disclosures.
- `treaty_coverage`: check live whether Bulgaria holds a double-taxation treaty with a given country.

## Getting started

Add the connector directly in Claude at [claude.ai/directory/connectors/pravko](https://claude.ai/directory/connectors/pravko), or see setup steps for every supported app at [pravko.bg/integrations](https://www.pravko.bg/integrations).

The first time Claude calls a Pravko tool, a browser window opens so you can sign in to your Pravko account. Free accounts include 200 requests per month; Pro and Max plans include higher monthly allowances and court practice search.

## Ask it

- Какъв е срокът за обжалване на заповед за уволнение по КТ?
- Каква е практиката на ВКС по чл. 344 КТ?
- Check whether Bulgaria has a double-taxation treaty with India.
- Build a 2026 compliance calendar for a VAT-registered micro ЕООД with no employees.
- Verify this verbatim quote against чл. 45 ЗЗД.

## Privacy

- Every tool is read-only; Pravko never modifies your account or writes external documents.
- Your assistant sends Pravko only the parameters of each tool call (search terms, source IDs, act and article references, quotes to verify, or calendar profile flags) together with your Pravko sign-in.
- Pravko logs call metadata (time, operation, status) to track monthly usage and does not store search queries against your account.
- Read the full [Privacy Policy](https://www.pravko.bg/privacy#api) and [Terms of Use](https://www.pravko.bg/terms).

## Disclaimer

Pravko provides legal information, not legal advice. For decisions about a specific case, consult a qualified lawyer.

## Support and License

Support: admin@pravko.bg | License: [MIT](LICENSE)
