# AI Risk Officer · Due Diligence and Credit Review for Small Businesses

[中文](README.md)　|　[Field due diligence](https://mp.weixin.qq.com/s/e2Pv-XCqlXww3VVc6PgGsg)　|　[Credit review](https://mp.weixin.qq.com/s/bVCmqv6Xwx6gSMfXKnuNOg)

**What should a relationship manager ask before leaving a customer's premises? When a credit reviewer sees a risk flag, can they trace it back to the original evidence?**

AI Risk Officer helps banks assess small business loans. The **Due Diligence Assistant** guides interviews and evidence collection. The **Transaction Analysis Agent** reconciles operating cash flows. The **Credit Review Assistant** compares documents, explains discrepancies and identifies missing evidence. Bank officers make the final lending decision.

**My role** · I led product planning and worked directly with banks. Together with relationship managers and credit specialists, I mapped their workflows and identified where AI could help and where human confirmation was essential. I worked with machine learning and engineering teams on workflow design, evaluation cases, acceptance criteria and delivery of individual modules.

## A case in point · Has the factory renewed its lease?

> **Fictional example** · A factory's lease expires next month. The owner says it has been renewed for three years. A recent bank statement shows a payment to the landlord. What else does the reviewer need?

| Stage | Product assistance | Human judgment |
| --- | --- | --- |
| Site visit | Compare the lease expiry date with the interview. Prompt the relationship manager to ask about the new dates and any signed addendum. Link the lease and the relevant recording. | Ask for the renewal agreement. Capture a copy on site or record that it is still missing. |
| Transaction analysis | Locate the payment and show its date, amount, recipient and reference alongside the original transaction. | Establish whether it covers the old lease, the new term or a deposit. |
| Credit review | Present the lease, the owner's statement and the payment separately. Flag that the new term has yet to be documented. | Decide what to request. Check the parties, premises and dates once the agreement arrives. |

**Suggested review note while evidence is outstanding**

> The current lease expires next month. The owner reports a three-year renewal but has yet to provide a signed agreement. A payment to the landlord is on record. Its purpose and rental period remain unverified. Request the renewal agreement and an explanation of the payment.

This example illustrates a possible workflow across the three modules. Banks can select modules to fit their own processes. Transaction analysis can also run independently.

## Core capabilities

### 01 · Due Diligence Assistant

- **Before a visit**, turn registration data, industry context and risk indicators into specific questions. If a manufacturer lists only sales in its registered business scope, ask which operations are performed in-house, which are outsourced and where production occurs.
- **During the visit**, flag glare, blur or missing pages while the manager can still retake a photo. New evidence can prompt follow-up questions. A credit specialist can join by video and request a close-up of a machine's nameplate.
- **After the visit**, draft the bank's report with links to photos, documents and interview recordings. Track evidence collection and verification as separate states.

### 02 · Transaction Analysis Agent

The agent standardizes business and personal bank statements alongside WeChat Pay and Alipay records. Rules handle duplicates, transfers between the applicant's own accounts and cash-flow calculations. The model explains unusual patterns and links them to individual transactions. Entries with insufficient evidence remain open for review.

**Illustrative reconciliation** · Of CNY 120,000 in monthly inflows, CNY 30,000 came from the applicant's own accounts, CNY 80,000 is supported by sales records and CNY 10,000 remains unexplained. The report shows **CNY 80,000 in verified sales receipts** and **CNY 10,000 pending review**. A reviewer can inspect the reason for each classification.

### 03 · Credit Review Assistant

- **Document checks** extract fields from images and files, assess legibility and completeness, and flag inconsistencies. If the address on a storefront differs from the registered address, the reviewer sees both sources and can verify the operating location.
- **Credit assessment** brings together credit reports, transaction records, registration data and applicable review criteria. Reviewers can trace a recommendation to the relevant rule, document or transaction, annotate it and confirm their own assessment.

## How I evaluate the product

I worked with credit specialists to evaluate field extraction, transaction classification, risk flags and evidence citations separately. I compared prompt and model versions on the same cases, adding missed flags, false alarms and incorrect citations to the regression suite. In the lease example, the assistant should spot the discrepancy and avoid treating a verbal claim or a payment as proof of a new lease term.

| Due Diligence Assistant metric | Publicly reported result |
| --- | ---: |
| First-pass rate for due diligence | 90%+ |
| Time spent organizing case materials | 70% reduction |
| New staff training time | 60% reduction |
| Detection rate for key risks | 30% increase |

The figures are from [奇富数科’s public overview of the Due Diligence Assistant](https://mp.weixin.qq.com/s/e2Pv-XCqlXww3VVc6PgGsg). The article does not specify the sample or measurement period. These figures apply to that product overview only. See also the [public overview of credit review and transaction analysis](https://mp.weixin.qq.com/s/bVCmqv6Xwx6gSMfXKnuNOg). Both sources are in Chinese.

This personal portfolio presents the product and its capabilities. All scenarios and amounts are illustrative. The repository contains no customer records, internal bank rules or source code.
