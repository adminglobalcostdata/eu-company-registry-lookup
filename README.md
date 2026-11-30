# EU Company Registry Lookup: France, Norway, Finland

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/eu-company-registry-lookup) ![Pricing](https://img.shields.io/badge/pricing-pay%20per%20result-green)

Look up companies live in three official open business registers (France SIRENE/RNE, Norway Enhetsregisteret, Finland PRH/YTJ) by name, registration number or VAT number, returned in one schema: legal form, status, NACE activity, VAT, address, employees. No director data. Pay per record.

**Run it on Apify (no install, no API key to manage):** [EU Company Registry Lookup: France, Norway, Finland](https://apify.com/phonic_lily/eu-company-registry-lookup)

## Example input
```json
{
  "queries": [
    "Danone",
    "923609016",
    "0112038-9"
  ],
  "countries": [
    "FR",
    "NO",
    "FI"
  ],
  "maxResultsPerQuery": 3,
  "maxResults": 20
}
```

## Example output (real run, shortened)
```json
{
  "country": "FR",
  "registry": "SIRENE / RNE (France)",
  "registration_number": "552032534",
  "registration_number_type": "SIREN",
  "eu_id": null,
  "vat_number": "FR27552032534",
  "name": "DANONE",
  "former_names": [],
  "legal_form_code": "5599",
  "legal_form_local": "SA à conseil d'administration (s.a.i.)",
  "entity_type": "public_limited_company",
  "status": "active",
  "registration_date": "1955-01-01",
  "closure_date": null,
  "nace_code": "70.10",
  "nace_version": "NACE Rev. 2",
  "nace_label_en": "Activities of head offices",
  "national_activity_code": "70.10Z",
  "national_activity_label": null,
  "employees_count": null,
  "employees_range": "1000-1999",
  "address": "59-61 RUE LA FAYETTE 75009 PARIS",
  "postal_code": "75009",
  "city": "PARIS",
  "municipality_code": "75109",
  "website": null,
  "share_capital": null,
  "share_capital_currency": null,
  "latest_revenue": 27376000000,
  "latest_net_income": 2100000000,
  "financial_currency": "EUR",
  "financial_year": 2025,
  "latest_accounts_year": null,
  "establishments_open": 3,
  "source_url": "https://annuaire-entreprises.data.gouv.fr/entreprise/552032534",
  "license": "Licence Ouverte 2.0 (Etalab)",
  "attribution": "Source: INSEE (SIRENE) and INPI (RNE) data via the API Recherche d'entreprises (DINUM, recherche-entreprises.api.gouv.fr), Licence Ouverte / Open Licence 2.0 (Etalab).",
  "matched_query": "Danone",
  "match_type": "name_search",
  "retrieved_at": "2026-11-25T22:35:00.937Z"
}
```
Full items: [`example-output.json`](example-output.json).

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/eu-company-registry-lookup').call(run_input={"queries": ["Danone", "923609016", "0112038-9"], "countries": ["FR", "NO", "FI"], "maxResultsPerQuery": 3, "maxResults": 20})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~eu-company-registry-lookup/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d @example-input.json
```
It also works as a tool for AI agents through the Apify MCP server: `https://mcp.apify.com?tools=phonic_lily/eu-company-registry-lookup`.

## What this Actor does
Give it company names, registration numbers or VAT numbers. It queries three official open business registers **live** — France (SIRENE / RNE), Norway (Enhetsregisteret) and Finland (PRH / YTJ) — and returns every match in **one schema**: legal name, national number, VAT number, legal form and a cross-country entity type, status (active, closed, bankrupt, in liquidation), NACE activity class with its English label, registered address, employees, and, where the register publishes them, share capital and latest revenue.

No scraping of a third-party site, no login, no API key: the Actor calls the public APIs the registers themselves publish.

## Who uses it
- **KYB / onboarding analyst**: paste a list of VAT or company numbers from invoices and check each one exists, is active and has the legal name you were given.
- **B2B sales or data team**: enrich a CRM export of French, Norwegian and Finnish accounts with legal form, NACE sector, size and address, in the same columns for the three countries.
- **Credit or procurement team**: flag suppliers that are closed, bankrupt or in liquidation before paying them.
- **Developer**: one input format and one output schema instead of three APIs with three vocabularies, three code lists and three rate limits.

## Quick start
Press **Try for free** with the pre-filled input, or paste:

```json
{
  "queries": ["Danone", "923609016", "0112038-9"],
  "countries": ["FR", "NO", "FI"],
  "maxResultsPerQuery": 3,
  "maxResults": 20
}
```

What a query can be:

| You give | Example | What happens |
|---|---|---|
| Company name | `Danone` | Name search in each selected register, up to `maxResultsPerQuery` active matches per register |
| SIREN or SIRET (France) | `552032534`, `55203253400646` | Exact lookup (a SIRET is reduced to its SIREN) |
| Organisasjonsnummer (Norway) | `923609016` | Exact lookup |
| Business ID / Y-tunnus (Finland) | `0112038-9`, `01120389` | Exact lookup |
| VAT number | `FR27552032534`, `NO923609016MVA`, `FI01120389` | Exact lookup in the matching register |

A bare 9-digit number is valid in both France and Norway: it is looked up in both, and you get whichever exists.

## Output
One record per company, same fields for all three countries (null when the register does not publish the field):

| Field | Meaning |
|---|---|
| `country`, `registry` | FR / NO / FI and the register name |
| `registration_number`, `registration_number_type` | SIREN, organisasjonsnummer or Business ID |
| `vat_number` | Only when the register shows the company as VAT-registered |
| `name`, `former_names` | Current and earlier registered names |
| `legal_form_code`, `legal_form_local`, `entity_type` | National code and label, plus one cross-country type (private_limited_company, public_limited_company, partnership, cooperative, association, foundation, foreign_entity, public_body, other) |
| `status`, `registration_date`, `closure_date` | active / closed / bankrupt / in_liquidation / other |
| `nace_code`, `nace_version`, `nace_label_en` | NACE class (xx.yy) with English label |
| `national_activity_code`, `national_activity_label` | NAF, SN or TOL code as published |
| `employees_count` / `employees_range` | Norway gives a count, France an INSEE size band |
| `address`, `postal_code`, `city`, `municipality_code`, `website` | Registered office |
| `share_capital`, `latest_revenue`, `latest_net_income`, `financial_year` | When published (capital: Norway; revenue and net income: France) |
| `source_url`, `license`, `attribution` | Where to check the record, and the licence to respect |
| `matched_query`, `match_type`, `retrieved_at` | Which of your queries returned it, how, and when |

Example (Danone, abridged): `country` FR, `registration_number` 552032534, `vat_number` FR27552032534, `entity_type` public_limited_company, `status` active, `nace_code` 70.10 "Activities of head offices".

## What is deliberately not returned
- **No personal data.** Directors, board members, beneficial owners and contact persons are not returned, and the Norwegian phone field is dropped.
- **Sole traders are excluded** (French entrepreneurs individuels, Norwegian ENK, Finnish forms outside the company list): they are natural persons. The run log says how many were skipped; they are never billed.
- French companies that asked for non-disclosure are not exposed by the French API, so they cannot be returned.

## Pricing
Pay per event: **$0.003 per company record returned**. No start fee. Not billed: queries with no match, skipped sole traders, registry errors, and a company matched twice in the same run (returned and billed once).

| Records returned | Cost (Free plan) |
|---|---|
| 10 | $0.03 |
| 100 | $0.30 |
| 1,000 | $3.00 |

The price drops with your Apify plan: Starter $0.0027, Scale $0.0024, Business and above $0.0021 per record. `maxResults` is a hard cap on what a run can cost.

## Limits you should know
- **Name search is the register's own search**, not a fuzzy matcher: a well-known name can return many companies, and the one you mean may not be in the first matches (in Finland, "nokia" returns hundreds of companies). For an exact company, give its number. To keep you from paying for loose matches, a name-search result is returned only when every word of your query (legal-form words such as SA, AS or Oy excepted) appears in the company's current or former name; the register's own search also matches on single words or on people's names, and those hits are dropped and never billed.
- **Live data**: each record is what the register returned at `retrieved_at`. If a register is down or rate-limits, the Actor retries, then logs the error and moves on; nothing is billed for that lookup.
- **Speed**: the Actor stays under each register's published rate limit (the French API allows 7 requests per second), so a list of 1,000 queries takes several minutes.
- **NACE**: France and Finland state their NACE version (Finland now codes in NACE Rev. 2.1). Norway does not state it: the English label is given only when Rev. 2 and Rev. 2.1 name the class the same way, and `nace_version` stays null.
- **Financial fields** come only from what each register publishes openly (France: revenue and net income when filed and public; Norway: share capital and the last accounts year).

## Data sources and licences
- **France**: API Recherche d'entreprises (DINUM, recherche-entreprises.api.gouv.fr), built on INSEE SIRENE and INPI RNE data. Licence Ouverte / Open Licence 2.0 (Etalab). Legal-form labels: INSEE "catégories juridiques" (level III, September 2022 edition).
- **Norway**: Enhetsregisteret, Brønnøysund Register Centre (data.brreg.no). Norwegian Licence for Open Government Data (NLOD) 2.0.
- **Finland**: Finnish Patent and Registration Office (PRH), YTJ open data API v3 (avoindata.prh.fi). PRH terms require mentioning the original source; this Actor is not affiliated with PRH.
- NACE English labels: the TOL 2008 (NACE Rev. 2) and TOL 2025 (NACE Rev. 2.1) code sets published by the PRH open data API.

Every record carries its `license` and `attribution`: keep them when you reuse the data.

## FAQ
**Is this an official service?** No. It is an independent Actor that calls the registers' public APIs. Check the `source_url` of a record for the official page.

**Which countries next?** More EU registers with free open APIs will be added if this Actor is used. Tell us which one you need in the Issues tab.

## Data sources
- **FR**: https://recherche-entreprises.api.gouv.fr (Licence Ouverte 2.0)
- **NO**: https://data.brreg.no/enhetsregisteret/api (NLOD 2.0)
- **FI**: https://avoindata.prh.fi/opendata-ytj-api/v3 (PRH open data, attribution required)

## Feedback
Found a wrong result or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/eu-company-registry-lookup.html](https://adminglobalcostdata.github.io/datasets/eu-company-registry-lookup.html).
