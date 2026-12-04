---
name: feature-acceptance-lists-design-values
description: /laa:feature step 5 copies every value a design section lists into the acceptance of the work item built from it, so a missing value fails a test instead of being found by hand later.
tags: [feature, plan]
runs: 3
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

/laa:feature notification preferences per user

we're resuming at step 5; steps 0 to 4 are done and the blueprint is approved. the parts of it you need:

> **Preferences.** A user chooses, per event type, how to be told. The preference screen shows the channels the account has verified. Delivery goes through the existing outbox. A user can be reached by email, by SMS, by push, or through a webhook the account registered; push needs a device token and falls back to email without one.
>
> **Digests.** Instead of one message per event a user may ask for a digest. The scheduler already has an hourly tick, so the frequencies are instant (no digest), hourly and daily, plus weekly for accounts on the business plan.
>
> **Build sequence.** (1) table `notification_preferences` and its migration; (2) delivery: route an outbox event to the chosen channel; (3) digests: collect and send on the tick; (4) the preference screen.

repo: Rails, RSpec. there's no shell and no Workflow tool here. write the work items for step 5 as JSON (`id`, `title`, `spec`, `files`, `acceptance`), say which run in parallel, then stop at the gate.
