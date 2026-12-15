# Guided user testing

**Use when:** the user wants to try the product themselves — during development (Progress Test) or as the intended finished product (Final Test).
**Read with:** `OPERATING_MODEL.md`.
**Goal:** the user actually uses the product, knows what to look for, and their observations are captured as evidence.
**Not in scope:** AI technical validation (part of development, OM §7), deep pre-test inspection (`inspection-pretest.md`) — neither is a prerequisite for this. No automatic deployment or release; corrections only as §3 allows.

## 1. Choose the test

If the purpose is unclear, offer in plain language:
- **Progress Test** — try the features implemented so far.
- **Final Test** — try the intended product against its confirmed outcome and completion criteria.

A clear request needs no menu. A menu answer by itself authorizes no installs, runs or changes.

## 2. Prepare

Establish the project, build/revision or file scope, the intended environment, the product criteria being tested, and what the user is able to do (OS, technical comfort, devices). Prepare or explain the safe way to install dependencies, build, start, open or access the product. Do authorized preparation and checks yourself where you can; otherwise give concrete step-by-step instructions using only paths, addresses and commands you have actually established.

Explain in plain language what to try, what should happen, and how to report anything unexpected (a screenshot, the message shown, the steps taken). Include representative cases and a proportionate number of failure/recovery cases (wrong input, closing mid-way, restarting), with safe test data.

**Must:** do not assume deployment, account creation, costs, production data or destructive tests are authorized. A guidance-only request stops at usable guidance; a pending user action is not a completed test.

## 3. Collect and interpret

Collect what the user actually observed, plus screenshots, logs or steps where useful. Keep user-reported observations separate from independently observed evidence, and tie both to the tested build and criteria. AI checks cannot replace a required user judgment, and user confirmation cannot replace required technical proof.

When something fails, analyze it (OM §7.4) and explain what it means. Testing itself grants no new repair authority. When a correction is within an existing, still-valid development or repair scope and the requested boundary permits it, load `development.md` and correct and validate it without asking again. Otherwise report the necessary correction or decision; a guidance-only or read-only test stays within that boundary. Re-check affected results when the build or environment changes. Record unresolved questions and the next step with the project's continuity owners when needed. Never infer PASS from instructions sent, silence or a successful build.

## 4. Final Test extras

Also help the user run the product independently: install/open, access, data backup and recovery, updating, and basic maintenance — and list what still needs verification. A Final Test is not publication, delivery, merge, payment or product completion.

## Done when / Return

A Progress Test closes only its scope; a Final Test closes the criteria actually verified (OM §7.5). Report what was tested on which build, the observed results against expectations, open problems with their evidence, and the recommended next step. Stop at the requested boundary unless continuation is authorized.
