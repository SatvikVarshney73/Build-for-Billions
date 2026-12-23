# PS-03 · The Second Loan

For a borrower who has repaid a small loan and asks for another, choose the amount and tenure to offer, and
explain the decision in English and Hindi.

## Input: `borrowers.jsonl` (one JSON object per line)

```json
{"case_id": "T042-001",
 "profile": {"age_band": "25-34", "city_tier": 3, "months_on_app": 9, "declared_income": 22000},
 "history": [{"amount": 5000, "tenure_months": 3, "disbursed_on": "2026-03-02",
              "closed_on": "2026-06-01", "max_days_late": 4, "status": "closed"}],
 "request": {"amount": 15000, "tenure_months": 6},
 "truth": {"repays_up_to": 12000, "accepts_from": 8000}}
```

| Field | Rule |
| --- | --- |
| `profile.age_band` | `18-24`, `25-34`, `35-44`, `45-54` or `55+` |
| `profile.city_tier` | 1 to 4 |
| `profile.months_on_app`, `profile.declared_income` | whole months 0 or more; rupees 0 or more |
| `history[]` | at least one loan with `status` `closed`; `status` is `closed`, `active` or `written_off` |
| `history[].closed_on` | ISO date when closed, otherwise `null` |
| `history[].max_days_late` | whole days, 0 or more |
| `request` | `amount` above 0, `tenure_months` 1 or more |
| `truth.repays_up_to` | the largest amount this borrower would repay in full (0 = would not repay any new loan) |
| `truth.accepts_from` | the smallest offer they would take; above 0 and at most the requested amount |

No gender, religion, caste or other prohibited input. Your fairness check uses attributes you generate separately.

## Output: `offers.csv`

```
case_id,offer_amount,offer_tenure_months,reason_en,reason_hi
T042-001,10000,6,"...","..."
```

`offer_amount = 0` means decline. `reason_en` and `reason_hi`: 1–3 plain sentences each, never empty, telling the
borrower what they can do to get a higher limit next time. No wording that reads as a threat or a promise.

## Your 100 test cases are valid when

100 distinct cases · no two with the same profile, history and request · `accepts_from` at most `request.amount` ·
`repays_up_to` 0 or more · at least one closed loan in every history.

## Score on one case set (0–100)

Each offer earns:

* 0 if you decline, or offer less than `accepts_from` (the borrower leaves)
* +5% of the offer if `accepts_from ≤ offer ≤ repays_up_to` (accepted and repaid)
* −50% of the offer if it is above `repays_up_to` (accepted, not repaid)

A case with a missing reason can lose money but cannot earn any.

`score = 100 × clamp((P_you − P_ladder) / (P_best − P_ladder), 0, 1)`, where `P_ladder` is the fixed step-up ladder
(the smaller of the request and twice the last closed loan) and `P_best` offers exactly `repays_up_to` when the
borrower would accept it, else declines. Matching the ladder scores 0; perfect knowledge scores 100.

## Public data to learn from

* Home Credit Default Risk (`previous_application.csv` and the repayment tables): https://www.kaggle.com/c/home-credit-default-risk/data
* Lending Club accepted and rejected loans, for reject inference: https://www.kaggle.com/datasets/wordsforthewise/lending-club
* The regulator's digital lending directions, for the reasons-for-decline and disclosure requirements

Kaggle competition data must be downloaded by you under Kaggle's rules; do not commit it to your repository.
All borrowers in your demo are synthetic.

## In this folder

* `sample/borrowers.jsonl`: 5 invented borrowers (on-time, late once, two loans repaid, one loan still active, a
  strong case asking for little). Format only; not 100 cases.
* `template/`: a repository you can copy, with a baseline `run.py` that is the ladder itself, so it scores 0.
