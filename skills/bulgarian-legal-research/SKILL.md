---
name: bulgarian-legal-research
description: Research questions under Bulgarian and EU law from primary sources using the Pravko MCP tools (search, fetch, get_article, check_citation, legal_facts, compliance_calendar, treaty_coverage). Use when someone asks what Bulgarian law says, which article applies, what a statutory rate, threshold, deadline or penalty is, how Bulgarian or EU courts decide an issue, how to verify a legal quote, what an ЕООД filing calendar looks like, whether Bulgaria has a double-taxation treaty with a country, what an official form requires, or what the Commercial Register shows about a Bulgarian company.
---

# Bulgarian legal research with Pravko

Answer from the primary sources Pravko returns, not from memory. Bulgarian legislation changes frequently, and statutes recalled from memory are often outdated.

## Research workflow

1. **Name the governing act.** Most questions sit in a core statute. Pass act abbreviations to `search` in `laws` so their articles rank first:
   - Labour, leave, dismissal: КТ (Кодекс на труда)
   - Contracts, damages, penalties, limitation: ЗЗД (Закон за задълженията и договорите)
   - Civil court procedure, appeal deadlines: ГПК
   - Consumers, returns, warranties: ЗЗП
   - Companies and commercial deals: ТЗ (Търговски закон)
   - Property and neighbours: ЗС (Закон за собствеността)
   - Family, divorce, child support: СК (Семеен кодекс)
   - Inheritance: ЗН (Закон за наследството)
   - Traffic fines: ЗДвП; administrative offences and appeals: ЗАНН
   - Administrative acts and procedure: АПК
   - Taxes and accounting: ЗДДФЛ, ЗДДС, ЗКПО, ДОПК, ЗСч; social security: КСО
2. **Search in Bulgarian legal wording when possible.** Users may ask in Bulgarian or English and `search` accepts both, but Bulgarian legal phrasing finds the best matches (for example „срок за обжалване на заповед за уволнение“ rather than "how long to fight getting fired"). If you already know the act and article number, call `get_article` directly. Quote statutory sources in Bulgarian and explain them in the user's language (for EU acts and EU Court judgments, you may also pass `lang: "en"` when official English text is held).
3. **Avoid over-filtering `search`.** A plain `search` without `in` searches laws, court decisions, forms, companies, and administrative practice (НАП, НОИ, КЗП, КЗЛД, and official EU guidance). Pass `in` only when you specifically want to narrow to `laws`, `decisions`, `forms`, `companies`, `bills`, or `sanctions`.
4. **Read before quoting.** Call `fetch` on every source you rely on. Long texts paginate via `nextOffset`. State explicitly when an article is repealed (`отменен`). Use `history:<lawId>` via `fetch` to inspect legislative history, and `asOf` (YYYY-MM-DD) for historical consolidated versions of EU acts.
5. **Verify verbatim quotes with `check_citation`.** Before presenting exact statutory or court quotes in a legal answer or draft, verify them with `check_citation` (1 to 25 citations per call, with `paragraph`, `point`, `letter`, or `decision`). Never present a `paraphrase_or_mismatch` or `repealed_or_changed` result as exact law.
6. **Use `legal_facts` for statutory figures.** For VAT rates and thresholds, tax rates, social security and health insurance rates, floors, ceilings, minimum company capital, or limitation periods, call `legal_facts` rather than calculating from memory. Always report any relevant items listed in `withheld`.
7. **Use `compliance_calendar` for ЕООД obligations.** Pass `year` (the year due dates fall in) and the company `profile` (`vatRegistered`, `hasEmployees`, `ownerSelfInsured`, `sizeClass`, `sellsDigitalToEuConsumers`). Always surface `notCovered` and `withheld` alongside the dated items so omitted duties are never mistaken for "not required".
8. **Check double-taxation treaties with `treaty_coverage`.** Before relying on any treaty result from `search`, call `treaty_coverage` with the country name to confirm whether Bulgaria actually holds a double-taxation treaty with that partner.
9. **Check court practice and distinguish binding law from guidance.** Interpretative decisions (тълкувателни решения) of ВКС and ВАС bind the courts; a single lower-court decision only illustrates. Court practice search requires a Pro or Max plan; if unavailable on the user's plan, state that clearly. Administrative opinions (НАП, НОИ, КЗП, КЗЛД) and EU guidance (Commission notices, DG TAXUD notes, EDPB guidelines) are guidance, not binding law.
10. **Link every source.** Include the exact `url` returned by Pravko for every article, decision, form, bill, or company profile you cite.

## Tool guide

- `search`: finds acts, articles, court decisions, EU Court judgments, administrative practice, official forms, companies, Parliament bills (`in: ["bills"]`), and EU financial sanctions entries (`in: ["sanctions"]`).
- `get_article`: reads one article by act name/abbreviation and number, returning neighbouring articles and citing court decisions (and official EU guidance for EU acts).
- `fetch`: reads any result by ID (`article:...`, `decision:...`, `eu:...`, `practice:...`, `form:...`, `company:...`, `bill:...`, `sanction:...`, `history:...`).
- `check_citation`: checks 1 to 25 verbatim quotes against stored Bulgarian statutes, court decisions, or official English EU articles.
- `legal_facts`: returns live-verified statutory rates, thresholds, floors/ceilings, and deadline facts (`topic`, `law`, `article`, `asOf`).
- `compliance_calendar`: returns a partial Bulgarian ЕООД filing and payment calendar for a given year and profile, plus explicit `notCovered` and `withheld` lists.
- `treaty_coverage`: confirms live whether Bulgaria holds a double-taxation treaty with a country (or lists all partners when `name` is omitted).

## Writing documents

Pravko provides primary sources; you draft the document. For a letter, notice, complaint, or contract, ground every legal reference in fetched articles and verified quotes, and insert labelled blanks for any facts the user has not supplied. For an official form, `fetch` it, preserve the institution's wording and fields, and link the institution's official file (`officialLinks`). Remind the user to review the draft before signing or filing and to consult a lawyer for significant decisions.

## Deadlines

Compute dates only from fetched statutory text or verified `legal_facts` / `compliance_calendar` output. State the trigger event, length, and counting rule, noting that courts apply their own procedural rules (for civil cases чл. 60, ал. 6 ГПК: a deadline whose final day is a non-working day expires on the next working day).

## Forms, companies, and sanctions

- **Official forms:** name the institution, purpose, required fields, and official link (`officialLinks`). Users must file the institution's current version.
- **Companies:** report what the Commercial Register shows (name, ЕИК, seat, representatives, representation method, VAT status) and the date checked. Company profiles do not list owners or shareholders; never infer ownership from a representative.
- **EU sanctions:** results cover only the EU consolidated financial sanctions list as of its publication date and are not a formal compliance screening service.

## Limits

Pravko provides legal information, not legal advice. When asked what action to take in a specific dispute or transaction (sue, appeal, sign), explain the applicable law and options shown by the sources and recommend consulting a lawyer. Never invent an article number, date, statutory figure, or court holding; if the sources do not establish it, state that plainly.
