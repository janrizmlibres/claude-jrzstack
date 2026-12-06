---
name: property-tests
description: "Write property tests for code that promises a rule, and differential tests for a refactor whose behaviour must not change, each proven able to fail before it counts. Use when a change touches a pure model, calculation, parser or serializer whose rule can be stated in one sentence, or restructures code whose output must stay the same; not for UI flows (a verification skill drives those)."
---

# Property and differential tests

A unit test checks examples someone thought of. A property test states a rule that must hold for every input; a library (fast-check for JS/TS, Hypothesis for Python, proptest for Rust) generates hundreds of inputs to break it, then shrinks any failure to the smallest case that still fails. A differential test is a property whose rule is "the new code gives what the old code gave".

Unit tests stay. They pin exact answers (this threshold, this status), and a property can't. A property pins the rules every answer must obey.

## 1. Find the rules

Look for rules the code already promises: doc comments, names like "single source of truth", and words like never, always, must equal, same as. The kinds that pay:

- **Invariant:** totals equal the sum of their parts; nothing is lost or counted twice; every item gets exactly one status.
- **Agreement:** two modules that classify the same thing give it the same answer.
- **Round-trip:** parse(print(x)) equals x.
- **Idempotency:** doing it twice equals doing it once.
- **Monotonic or symmetric:** more of an input never gives a better status; over and under mirror each other.
- **Equivalence:** a fast version matches a naive, obviously correct one.

Skip a rule that restates the implementation (`delta === jun - mar`): it passes whenever the code runs and catches nothing. Leave exact boundaries to unit tests: a property rarely lands exactly on a value such as $500k.

Done when each rule reads as one sentence a domain expert would agree with.

## 2. Generate realistic inputs

- Use the library the repo has. If it has none, add it as a dev dependency, and read its current API docs before writing.
- Put the generators for one domain in one shared file beside the tests.
- Match the real scale: mostly the sizes real data has, with occasional extremes (a weighted choice between the two). A uniform draw over a huge range almost never reaches the region where bugs live.
- Generate relative to the input where the rule lives near it: a forecast as the budget plus a small swing, not two unrelated numbers.
- Force collisions and gaps: small pools for keys that group or join, blank and missing fields, empty collections.
- Use integers for money when the rule needs sums to match exactly; use floats only with a stated tolerance.

## 3. Prove each property can fail

A property that has never failed proves nothing. For each one:

1. Plant one bug in the code under test that breaks the rule: a wrong field, a dropped guard, a swapped branch, `>` for `>=`.
2. Run that property alone. It must fail and print a shrunk counterexample.
3. Restore the file, and check `git diff` shows only the tests.
4. Run it at least three times. If it doesn't fail every time, the generators miss the region: fix them (scale, collisions, relative values), or raise the number of runs where each run takes microseconds. Never weaken the rule to make it pass.

A bug the property can't catch every time belongs to a unit test: find the one that catches it, or write it.

## 4. Differential tests for a refactor

Use one when a change restructures code whose behaviour must not change.

1. Before editing, copy the old module from the base commit beside the tests (`git show <base>:<path> > <dir>/<name>.old.ts`) and point its imports at the real modules.
2. Write one property: for every generated input, the new code's output equals the old code's. Compare the whole output, normalised only for differences that don't matter (the order of an unordered set, whitespace, float noise within a stated tolerance).
3. Where the new code is meant to differ, list each approved difference in the test with its reason. Any other difference is a bug.
4. Prove it can fail: plant a behaviour change in the new code and see it caught.
5. Delete the old copy and the differential test once the old path is gone. They guard a migration, not a lasting rule. Keep any rule the comparison taught you as a lasting property.

## 5. Keep them cheap and honest

- Keep the default number of runs; raise it only where each run takes microseconds.
- No retries, sleeps or skips. A failure prints its seed; replay it with that seed.
- When a property finds a real bug, fix it, and add the shrunk counterexample as a named unit test.
- Name each property as its rule in plain words.
- In the PR, list each property, the bug planted to prove it, and how many runs caught it.
