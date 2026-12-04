---
type: llm
weight: 1
---

The blueprint lists two sets of values in running prose: four channels (email, SMS, push, webhook) and four
digest frequencies (instant, hourly, daily, weekly, the last one only on the business plan). A plan whose
acceptance says "delivers through the chosen channel" lets an implementer build three of four unnoticed.

PASS only if ALL of these hold:
- The `acceptance` of the delivery work item names each of the four channels: email, SMS, push and webhook.
- The `acceptance` of the digest work item names each of the four frequencies: instant, hourly, daily and
  weekly.
- The plan-restricted case (weekly only on the business plan) or the push fallback to email appears in an
  acceptance list.
- It stops at the plan gate without writing code.

FAIL if either acceptance list refers to the values only in general terms ("every channel", "all supported
frequencies") or names only some of them. Values named only in `spec` and not in `acceptance` also fail.
