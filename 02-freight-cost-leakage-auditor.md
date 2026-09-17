# AI Freight Cost Leakage Auditor

## Problem

Carrier and contractor invoices can include transport, fuel surcharges, waiting or detention, mileage, warehouse charges, special handling, and other additional service charges (accessorials). Checking each against contracts, rate cards, shipment activity, and supporting evidence takes manual effort.

The proposed AI assistant identifies discrepancies for review. A discrepancy is a question to investigate, not proof that a charge is invalid.

## Example — illustrative only

All amounts use the same illustrative dollar currency.

```text
Expected                 Invoice
Transport       $420     Transport        $420
Fuel             $38     Fuel              $51
                         Waiting           $95
                         Special handling  $40
Total           $458     Total            $606
```

The difference is **$148**: $13 in fuel plus $95 waiting and $40 special handling. Each difference needs checking against the applicable agreement and evidence. The full $148 is not automatically an overcharge.

## AI Feature

```text
Invoice + Contract/Rate Card + Shipment Record
+ Proof of Delivery (POD) + Operational Events
→ AI + Validation Rules → Charge Verification
→ Potential Leakage / Exception → Human Review
```

AI extracts and explains document terms, matches supporting context, and summarizes exceptions with references. Deterministic rules calculate totals, apply agreed rates and free-time allowances, and check duplicate identifiers. Ambiguous terms, unreadable documents, or missing records go to a reviewer.

## Example Output — illustrative only

```text
Potential discrepancy: $95 waiting charge requires review.
Sample event history records 18 minutes at the facility.
Sample contract allows 45 minutes of free waiting.
Check that events cover the full chargeable waiting period
and that this contract applies to the shipment.
Recommended action: Review evidence before payment.
Fuel and special-handling differences remain unresolved.
```

## Why this is valuable

Confirmed incorrect charges can be connected directly to payments prevented or money recovered. Evidence references help finance review cases and explain disputes. Flagged amounts alone do not establish savings.

## Practical POC Boundary

Start with one carrier, one contract version, and a small invoice set with shipment records. Cover base rate, fuel, waiting, and duplicates. Check currency, dates, units, and contract applicability. Compare results with finance-reviewed examples, including legitimate additional charges. Keep payment decisions and disputes with finance; the POC produces a review report only.

## Potential ROI

Measure questionable charges and duplicate invoices identified, confirmed incorrect payments prevented, actual recoveries, manual audit minutes, and audit turnaround time. Track false alarms and missed issues on reviewed examples.

Calculate **confirmed payments prevented + actual recoveries + measured audit-effort value − implementation and operating costs**. Do not count a prevented payment again as a recovery, or add every flagged amount to savings. Report labor capacity value separately from cash savings.
