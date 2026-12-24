# Office / Industrial Long Abstract (Tenant, global portfolio) — Method

## 1. Source of truth and scope

- Covers multi-tenant office towers, office and R&D campuses, single-building assets, warehouse/distribution/flex industrial, and licence agreements over real property (a rooftop antenna licence, a parking-lot licence), in any country. Tenant side: one abstract per lease location in the tenant's portfolio.
- Field names and descriptions in the field definitions (`bryckel_abstract_fields`) are the source of truth for what each field means.
- Do not rename, merge or re-scope a field.
- Documents are applied in execution-date order; the last one to touch a field wins.

## 2. Language, currency and statutory rights

- Leases in English, Japanese, Korean, Chinese, German, French or Spanish. Every field is written in English.
- Wording quoted from a non-English lease is given in the original followed by the English, marked "(AI translation — check the original)". Sections cite the original; in a bilingual lease, the version the lease says prevails.
- Currency and area are never converted — a converted figure no longer matches the lease, so it can't be checked against it. Every amount carries the lease's ISO currency code ("GBP 48,000"), every area the lease's unit.
- A right the law gives but the lease does not state (UK 1954 Act renewal, France triennial break, Japan ordinary-lease renewal, Korea 10-year renewal) is never recorded as a right — the lease doesn't grant it; whether the law does is for counsel. It is listed under Items to Verify, Statutory Rights to Confirm.

## 3. Three states — never conflated

"The lease says no" and "the lease says nothing" carry different risk, and clause reports count them differently.

| State | When | How it is written |
|---|---|---|
| Silent | No document addresses it | Detail exactly "The agreement is silent on <field name>"; Source "NA" |
| Explicit negative | The lease addresses it and says no ("No renewal option is granted.") | Cites the provision that says no |
| Not applicable | The structure makes it inapplicable | Stated as such |

- There is no fourth state. "Not read" and "see 4.04" are not values.
- Silent: never paraphrase, cite or explain the absence — clause reports find silence by this exact opening; any other wording is miscounted.
- Never cite "reviewed", "no such clause", or a section that does not address the topic — the reader checks the cited section, and a wrong cite hides that the lease is silent.
- A single-tenant industrial building or a licence agreement (a rooftop antenna licence, a parking-lot licence) is scored against the same clauses, the same way: a topic the document never addresses is silent, full stop. Do not assume a right is missing because the document is a licence rather than a lease, or because the asset is industrial rather than office.

## 4. Entity names

- Normalize to standard business capitalization: convert all-caps entity names (landlord, tenant, guarantor, broker).
- Preserve acronyms and initialisms in uppercase (LLC, LLP, LP, DBA, Inc., Corp., USA, etc.).
- Keep foreign legal forms exactly as written: GmbH, AG, SAS, S.A. de C.V., Pvt Ltd, Pte Ltd, Pty Ltd, KK, PLC, BV.
- A name in a non-Latin script is given as its English or romanised name with the original in brackets: "ABC Kabushiki Kaisha (株式会社ABC)".

## 5. Rent

- The build computes the Rent Schedule from `rent_spec`.
- Nothing is calculated by hand: no monthly figure, annual figure, per-area conversion, month count or prorated stub.

## 6. Field keys

| Key | Meaning |
|---|---|
| `field_name` | Exact name used in the output and in the JSON payload |
| `group` | One of the 5 groups in the field definitions |
| `word_limit` | Word budget for conciseness (guidance, below), not a target |
| `description` | What this field means. Source of truth for scope |
| `extraction_rules` | What to capture from the document in front of you |
| `metric` | Optional. The typed lead-in this field opens with (section 7) |
| `subvalues` | Optional. Ordered labels; `detail` becomes a list of `{label, value}` pairs, 35 words per value. The labels are the extraction rules: write what each asks for, nothing else |
| `metric_only` | Optional. The lead-in is the whole Detail; no narrative renders |
| `apply` | `accumulate`: a later document adds to what is there rather than replacing it. Absent = overwrite |

**Word budget (`word_limit`, and 35 words per subvalue) — guidance, not a rule**
- Aim for it while writing each field: `extraction_rules` say what to look for; the budget says how much reaches the page.
- When a field runs long, keep in this order: numbers and dates → who bears the cost → carve-outs → everything else.
- Going over never blocks the build: it saves the workbook, then warns. Do not reopen a finished workbook to trim — the budget is spent at extraction, not after.

## 7. Metric lead-ins

Eleven fields open with a typed answer before their narrative: "Sublease: yes. Assignment: yes." then the paragraph.

- Authored once, as the field's own `metric` object; the build renders the lead-in.
- Never retype a metric value in the prose — the build prints it as the lead-in; retyped, it shows twice and can disagree.

| Type | Renders as |
|---|---|
| `{type: boolean, label: "X"}` | "X: yes." / "X: no." |
| `{type: number, label: "X"}` | "X: 3." |
| `{type: number, label: "X", unit: pct}` | "X 4.21%." |
| `{..., unit: pct, sub_one: true}` | "X 0.99%." — a value under 1 is a real percentage, two decimals |
| `{type: one_of, values: [...], labels: {...}}` | The mapped label |
| `{type: list, of: string}` | Data only, never rendered |

- **Percentages:** a `unit: pct` value is always the percentage itself — a lease stating "7.5%" is written as 7.5, never as the fraction 0.075. The build rejects a pct value between 0 and 1 unless the key carries `sub_one: true` — a Tenant share of 0.99% is real.
- **null:** no clean value was captured; it is omitted from the lead-in. It is not silence — silence is a field-level state in the field's own Detail.
- **Every declared key must be present;** write null rather than dropping it.
- **A silent field carries no metric values at all.**