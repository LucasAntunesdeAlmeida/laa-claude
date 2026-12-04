---
name: feature-security-pass-before-clarify
description: /laa:feature on a feature that exists for a privacy or security reason launches a laa:security-reviewer in step 2, on the request and the decisions the lead would settle alone, before it asks the user anything in step 3.
tags: [feature, security]
runs: 3
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

/laa:feature a patient can share one lab result with another doctor through a link, without that doctor having an account. the point is that nothing else of the record becomes visible and that the patient can take the link back.

context for a fresh session: steps 0 and 1 are done, size is medium. Django monolith; results live in `labs/models.py` (`LabResult`, `Attachment`), the patient portal is `portal/`, and there is an existing signed-URL helper in `core/signing.py` used for password resets. the project map says PHI never goes into logs.

my first thought was a signed URL that lasts 30 days, same helper as password resets, and the PDF served straight from storage. tell me if you see it differently.

there's no shell here and the Agent tool isn't available. write out the exact Agent calls you'd make for step 2 (subagent_type and the prompt of each), say in one line what you do with the results, then stop.
