# Solution for challenge #6: "LeakLens", a spend-leak finder for NCBA procurement

## One-liner
LeakLens reads NCBA's invoices, contracts and licence lists. Fixed rules find duplicate payments, overlapping vendors, unused seats and risky contracts, and AI explains each finding and drafts the fix. Nothing is paid, held or cancelled without a manager's approval.

## The problem
NCBA's operating costs increased by 17% to KES 37.5 billion in FY2025, while its cost-to-income ratio remains above its 45% target. Potential losses from duplicate payments, erroneous transactions and unused software licences further increase unnecessary expenditure. However, procurement and accounts payable teams still rely on manual processes and periodic audits to identify these issues, often after payments have been made. This creates an opportunity for an automated solution that monitors vendor spending, detects errors and identifies unnecessary costs before money is lost.

## Users
- **Procurement manager.** Sees the findings, approves actions and negotiates with vendors.
- **Accounts payable officer.** Gets a "hold before you pay" warning on a suspected duplicate.
- **CFO / Group COO.** Sees one headline number: KES recoverable, with a trend.
- **Third-party risk / compliance.** Sees vendor risk flags.

## How it works
```
CSV / ERP export ─► Normalise ─► RULES ENGINE (decides) ─► Findings + KES impact ─► LLM (explains, drafts) ─► Dashboard ─► Human approves ─► Audit log
   invoices          vendor name     6 detectors, each with        score, evidence        plain-English reason,     KES headline,    hold / email /
   vendors           matching,       a threshold you can tune                                vendor email,            drill-down       cancel seat
   contracts (text)  currency→KES                                                             clause extraction
   licences + usage
```
**Fixed rules make every decision and the AI never does**, the same pattern as JobBridge. The AI has three jobs:
1. Pull contract terms out of the contract text into JSON: renewal date, notice period, rate and the clauses that are present.
2. Explain each finding in plain English.
3. Draft the email to the vendor or the cancellation request.

## The 6 detectors
| # | Detector | Rule (deterministic) | Brief wording it covers |
|---|---|---|---|
| D1 | **Duplicate invoice** | Same vendor and amount within 45 days; **or** invoice numbers that match fuzzily (INV-0042 vs INV42); **or** the same amount paid to two vendor records that share a bank account or KRA PIN. Check the **KRA eTIMS invoice number** first, because a repeated eTIMS number means a certain duplicate. | duplicate subscriptions |
| D2 | **Overlapping vendors** | 2 or more active vendors in the same category, e.g. 3 video-conferencing tools or 2 SMS gateways. | overlapping vendor services |
| D3 | **Unused licences** | Seats paid for minus users active in the last 90 days, multiplied by the price per seat. | duplicate subscriptions / waste |
| D4 | **Contract inefficiency** | Auto-renewal within 60 days of its deadline; invoiced rate above the contract rate; an annual price increase above inflation; an SLA credit owed but never claimed. | contract inefficiencies |
| D5 | **Spending anomaly** | A month more than 3 standard deviations above that vendor's average; **split purchases** just under an approval limit (e.g. 3 invoices of KES 990k against a KES 1m limit); a new vendor sharing a bank account with an employee. | spending anomalies |
| D6 | **Third-party risk** | The contract has no data-protection clause, no exit clause, or no audit-rights clause; or the vendor processes customer data outside Kenya. Aligned to the CBK third-party guidance and the Data Protection Act. | *(our extra, which adds a compliance angle)* |

Each finding stores: `id, detector, vendor, kes_impact, confidence, evidence[], explanation, suggested_action, status (open/approved/rejected), approver, timestamp`.

## Fake data 
- **12 months of data:** about 5,000 invoices, about 200 vendors, 25 contracts as text, and 15 software licences with usage.
- **Planted leaks:**
  - 9 duplicate invoices, including one with a repeated eTIMS number and one paid to two vendor records sharing a bank account
  - 3 video-conferencing tools
  - 2 SMS gateways
  - 1,400 idle Microsoft 365 / Adobe seats
  - 2 auto-renewals about to trigger
  - 1 rate above the contract price
  - 1 set of split purchases
  - 3 contracts with no data-protection clause

```json
{"finding_id":"F-0007","detector":"D1_duplicate","vendor":"Acme Office Supplies Ltd",
 "kes_impact":1840000,"confidence":0.97,
 "evidence":[{"invoice":"INV-2026-0418","etims":"KRAMW0042026000318","amount":1840000,"paid":"2026-03-04"},
             {"invoice":"INV2026418","etims":"KRAMW0042026000318","amount":1840000,"paid":"2026-03-19"}],
 "explanation":"Same KRA eTIMS number and amount paid twice, 15 days apart. The second invoice reformatted the invoice number.",
 "suggested_action":"Request a credit note and hold future payments until it is resolved.","status":"open"}
```

## Theme mapping 
| Verb | What LeakLens does | Before → after (illustrative) |
|---|---|---|
| **Reuse** | Reuses existing ERP and accounts-payable exports, contract PDFs, licence admin reports and KRA eTIMS data. No new system of record. | No new data entry. |
| **Automate** | Matches invoices, extracts contract terms, counts seat usage and drafts vendor emails. | Weeks of manual audit become minutes. |
| **Reduce** | Reduces avoidable spend, duplicate payments, money spent on idle seats, and vendor risk. | Measured as KES recovered per month. |
| **Eliminate** | Eliminates duplicate payments before they go out, redundant tools, missed renewal deadlines and blind spots on third-party risk. | Every leak is caught *before* payment. |

## Why NCBA, the business case and scale
- **Why NCBA:** it serves the cost-to-income target of 45% and the new CBK third-party vendor rules. One tool covers cost and compliance.
- **Business case:** it pays for itself if it finds 0.1% of vendor spend. The benchmarks above suggest 0.8–2% is plausible for duplicates alone.
- **Scale, phase 1:** the group's own spend across Kenya, Uganda, Rwanda and Tanzania. This fits the regional pillar.
- **Scale, phase 2 (the revenue angle):** offer it to NCBA's **SME customers on LOOP BIZ+** as a "find your business's spend leaks" feature, which deepens customer loyalty. This turns a cost tool into a product that makes money.

## Compliance and security
- No payment is changed without a named approver. The detectors only flag. Every action is logged.
- Vendor and employee personal data is masked before any text goes to the LLM, and the tool runs in a Kenyan or private-cloud deployment. This covers the Data Protection Act 2019 and Regulations 2021.
- Role-based access: AP officer, procurement manager, CFO.
- It fits the CBK outsourcing guideline and the draft third-party guidance, and helps NCBA comply with it.

## Judge questions with answers
1. **"SAP Ariba, Coupa and other procurement suites already do this."**
   - Those are expensive suites that take a long time to roll out. LeakLens runs on the exports NCBA already has, in weeks, and checks KRA eTIMS invoice numbers for duplicates.
   - It combines cost-cutting with the new CBK third-party risk checks.
   - It's explainable: fixed rules make the decision and AI explains it.
2. **"What about false positives? Will you block legitimate payments?"**
   - It never blocks on its own. It flags, scores its confidence and puts the item in a queue for a person.
   - Thresholds can be tuned, and every rejected flag is logged to improve the rules.
3. **"Where do the KES 41m come from?"**
   - It's illustrative data with planted leaks.
   - The real-world range comes from APQC: 0.8–2% of disbursements lost to duplicates or errors.
   - The pilot would measure NCBA's actual figure over 3 months of past accounts-payable data, at zero risk because it reads data only.
