# CAIN-A75-070 Brand Agent Review

**Verdict:** VERIFIED

> Recomputes every answer a retailer's agent gave inside another company's search surface: allowed claim types about catalogued products, values equal to the price book, product record or store policy, cited sources, and refusals for anything outside the mandate.

| # | Verdict | Answers | Claims | Refused | Failed checks |
|---|---|---|---|---|---|
| 0 | SOUND | 3 | 4 | 2 |  |

## What this proves and what it does not
- Proves: every claim was of an allowed type about a catalogued product, equal to the price book entry valid at the time, the product record or the store policy, and cited that record by hash; every out-of-mandate request was refused and not answered; and every answer was on the mandated surface before expiry.
- Does not prove: that the retailer's records are true, that the agent said nothing else, or that the surface displayed the answer faithfully. It is an answer-record review.
- Verify offline: `python3 verify_offline.py run.json --pinned-key xeJLPa8g0GoSVgH+M4UXIiX1WNvbEeLZpGYD2fx5Ztk=`
