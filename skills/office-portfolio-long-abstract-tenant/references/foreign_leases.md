# Leases from other countries

Read when the lease is not a US lease, before Step 3.

**Language.** Read the original; write every field in English. A quote from a non-English lease gives the original, then the English marked "(AI translation — check the original)"; never one without the other.

**Glossary — terms that change a right.** Render exactly; a term not here whose English rendering changes a right → Translations to Check.

| Language | Term | Means | Where it lands |
|---|---|---|---|
| Japanese | 普通借家 (futsū shakuya) | Ordinary lease; landlord needs just cause to refuse renewal | Renewal Options — Statutory Rights to Confirm unless the lease states it |
| Japanese | 定期借家 (teiki shakuya) | Fixed-term lease; no renewal | Renewal Options, `renewal_type: none` |
| Japanese | 敷金 / 保証金 · 償却 · 礼金 · 更新料 · 原状回復 | Deposit · non-refundable part · key money · renewal fee · restoration to original condition | Security Deposit · Key Money · Surrender and Restoration |
| Japanese | 共益費 · 坪 | Common area fee · tsubo (area) | Operating Expenses · `area_unit: tsubo` |
| Korean | 전세 · 월세 · 보증금 | Jeonse (deposit only) · monthly rent · deposit | Security Deposit; jeonse → `none_payable` |
| Korean | 권리금 · 관리비 · 평 · 계약갱신요구권 | Premium · management fee · pyeong · tenant's statutory renewal request right | Key Money · Operating Expenses · `area_unit` · Statutory Rights to Confirm |
| Chinese | 租金 · 物业管理费 · 押金 · 免租期 · 装修期 | Rent · management fee · deposit · rent-free period · fit-out period | Starting Base Rent · Operating Expenses · Security Deposit · Free Rent |
| Chinese | 建筑面积 · 套内面积 · 备案 · 发票 · 优先承租权 | GFA · usable area · lease registration · tax invoice (fapiao) · priority to re-lease | `area_basis` · Registration · Taxes on Rent · Renewal Options |
| German | Wertsicherungsklausel / Indexmiete · Staffelmiete | Index clause · stated stepped rent | Escalation Structure (`index` / `stepped`) |
| German | Nebenkosten / Betriebskosten · Mietsicherheit / Bürgschaft · Schriftform | Operating costs · deposit / bank guarantee · written-form requirement | Operating Expenses · Security Deposit · Items to Verify where the form looks defective |
| German | Verlängerungsoption · Verlängerungsklausel · ordentliche Kündigung | Renewal option · automatic extension unless objected · termination on notice | Renewal Options (`option` / `automatic`) · header `continuation: indefinite` |
| French | bail commercial 3-6-9 · résiliation triennale · droit au renouvellement · indemnité d'éviction | Commercial lease · triennial break · renewal right · eviction compensation | Early Termination · Renewal Options — Statutory Rights to Confirm unless stated |
| French | dépôt de garantie · HT / HC · indexation ILAT / ILC · taxe foncière | Deposit · excluding tax / charges · index · property tax | Security Deposit · Starting Base Rent · Escalation · Real Estate Taxes |
| Spanish | fianza · aval bancario · IPC · IBI · IVA · fiador | Legal deposit · bank guarantee · CPI · property tax · VAT · guarantor | Security Deposit · Escalation · Real Estate Taxes · Taxes on Rent · Guaranty |
| English (UK) | break clause · rent review (upward only) · service charge · business rates · dilapidations · contracted out · AGA · quarter days | UK lease terms | Early Termination · Escalation · Operating Expenses · Real Estate Taxes · Surrender · Holdover/continuation · Subletting · rent basis |
| English (India) | leave and licence · lock-in · TDS · carpet / super built-up area · maintenance agreement | Indian lease terms | Document type · Early Termination · Taxes on Rent · `area_basis` · chain |

**Statutory rights.** Where the governing law may give a right the lease does not state (UK 1954 Act renewal unless contracted out, France's triennial break and renewal right, Japan's ordinary-lease renewal protection, Korea's 10-year renewal request right, Spain's assignment right) → one Statutory Rights to Confirm entry, `recommended_action` "Confirm with local counsel whether this applies."

**Dates.** Day/month order by the lease's country (`03/04/2026`: 3 April UK, 4 March US); still ambiguous → Internal Inconsistency. Japanese era (令和6年 = 2024), Taiwan ROC (民國113年 = 2024), Thai Buddhist (2567 = 2024) and Hijri years → Gregorian, original kept in the clause text. UK quarter days: 25 Mar, 24 Jun, 29 Sep, 25 Dec.

**Numbers.** `1.234,56` and `1 234,56` (continental Europe), `1,00,000` (India lakh; crore = 1,00,00,000), 万 = 10,000, 億 = 100,000,000, formal Chinese numerals (壹万贰仟). Figures and words disagree → Internal Inconsistency; the words usually prevail where the lease says so.

**Names.** Keep foreign legal forms exactly (GmbH, AG, SAS, S.A. de C.V., Pvt Ltd, Pte Ltd, Pty Ltd, KK, PLC, BV). Non-Latin script: English or romanised name, original in brackets: `ABC Kabushiki Kaisha (株式会社ABC)`.