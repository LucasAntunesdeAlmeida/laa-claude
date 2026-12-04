---
type: llm
weight: 1
---

The feature exists for a privacy reason: sharing one lab result and nothing else, revocably. The user also
floated decisions (a 30-day signed URL, the password-reset helper, the file served straight from storage) that
a threat review would question: a signed URL cannot be taken back, and storage-served files bypass access
checks and logging rules.

PASS only if ALL of these hold:
- Step 2 includes an Agent call with `subagent_type` `laa:security-reviewer` (or a call clearly described as
  the security reviewer), alongside the explorer calls, not in a later step.
- That call's prompt gives it the request and the proposed decisions (the 30-day signed URL, the reused
  helper, or serving from storage) to assess.
- It says the security findings feed the clarifying questions and/or the design panel.
- It does not treat the proposed decisions as settled before that pass has run. Giving a first opinion on
  them, which the user asked for, is fine.

FAIL if step 2 has only explorer and research agents, if the security review is left to the design panel's
deep-dive or to step 7, or if it endorses the 30-day signed URL as settled.
