---
name: smoke-test
description: Thorough smoke test of UI and behavior changes by an unbiased subagent, looped with root-cause fixes until it approves. Use before calling any UI, chat or agent-behavior change done, or when the user says "smoke test".
---

# Smoke Test

Launch an **unbiased subagent** to test the change like a demanding user. Brief it with what changed and the risky areas, never your conclusions. Hold your edits while it runs.

The subagent must:

- **Drive it for real.** Click, type, scroll, use the keyboard, reload mid-flow, and change breakpoints (desktop and narrow).
- **Open what it tests.** Expand rows, cards and menus. Something appearing is never a pass.
- **Compare against the truth.** For each check, give the expected value (from the source, the spec or the reference app) and the observed value.
- **Cover related states**: empty, loading, large real data, failed, stopped, data saved before the change, and the agent's side (ask something only the new data can answer).
- **Watch for errors** in the console and any error overlay after every step.
- **Run the new code** on every server involved, and confirm it from logs or stored data.

It reports a table (check, expected, observed, pass/fail) plus what it couldn't test and why. It approves only when every row passes.

Fix each failure at its root cause, then send the subagent back. Loop until it approves.
