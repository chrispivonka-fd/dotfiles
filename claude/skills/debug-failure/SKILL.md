---
name: debug-failure
description: Diagnose a failing test, build, CI job, or runtime regression from a symptom or log. Use to isolate the cause and verify a fix when requested.
argument-hint: "[symptom, test command, or CI run]"
model: anthropic.claude-sonnet-5-5[1m]
---

Investigate $ARGUMENTS using the user's scope and the repository's actual test
and build commands.

1. Identify the failing command or request, revision, environment, expected
   behavior, and first actionable error. For CI, inspect the failed job and
   check whether its runtime, flags, or fixtures differ from local runs.
2. Use the smallest safe local reproduction. If the failure only occurs in CI,
   compare the failed run with a relevant passing run. Separate a product
   regression from a flaky test, environment mismatch, or downstream symptom.
3. Follow the failing value or state to the first broken assumption. Test the
   leading explanation with a check that could rule it out. If reproduction
   is unavailable, identify the evidence gap and give the next discriminating
   check. Keep secrets and private data out of log excerpts.
4. When a fix is authorized, preserve the existing public contract and reuse
   the reproduction as a regression test where practical. A bounded text-only
   patch or test can go to `focused-implementer` without a model override.
   Integrate the patch and rerun the original failing check yourself. Use the
   current turn if the focused agent is unavailable. In a diagnosis-only task,
   report the candidate fix and the evidence for it.

Report the confirmed cause or best-supported hypothesis, where it originates,
and the exact check and outcome. Leave CI reruns, pushes, and other remote
changes to separate authorization.
