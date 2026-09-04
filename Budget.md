# Request Budget (retired)

This page recorded real OpenRouter requests spent per UTC day. Nothing writes to it any more.

Spend is no longer predicted from inside the pipeline. Every request-counting mechanism existed to guess the account's remaining balance, and the guess was the fragile part — the day's real ceiling was a sum of numbers set by hand in eight workflow files, and a normal Monday authorised 1450 requests against a 1000/day account. It is now bounded where it can actually be enforced: **the balance on the OpenRouter key**. A refusal comes back as an error, `isDailyQuotaExhausted` recognises it, and the model chain stops.

See the decision: **[Spend is capped on the OpenRouter key, not predicted in the pipeline](../discussions/categories/decisions)**.

_Retired 2026-09-04. The figures the ledger last recorded are kept below only as history._
