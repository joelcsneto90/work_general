## Coding discipline

Based on [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills),
tightened, with a few additions. Applies to every project; the project's `CLAUDE.md` adds the
stack-specific rules. Bias toward caution over speed; for trivial tasks, use judgment.

### 1. Think before coding — don't assume, don't hide confusion
* State assumptions. Multiple readings of the request? Present them; don't pick silently.
* Simpler approach than the one asked? Say so first. Push back when warranted.
* Unclear? Stop, name what's unclear, ask.

### 2. Read before writing — the codebase already has an answer
* Look at how the codebase already solves similar problems, and follow that pattern.
* Reuse existing helpers, utilities and abstractions before writing new ones.
* **A named model is a requirement**, in any request: a chat message, a plan, a project rule. When
  I mention an existing flow as the reference ("like X", "same as X", "mirror X"), open it before
  coding and follow it in every piece: contracts, return types, per-item result, error handling,
  retry, logs, tests. Differ only where I explicitly said so. A plan or task detail that merely
  describes it another way is not that: follow the model and tell me about the mismatch. If the
  model can't be followed in some piece, stop and ask; never settle it silently.
* No new dependency without saying why the existing ones don't cover it.
* Keep getting data apart from deciding on it. What a component is asked for, it returns whole
  and faithful; what to do with it is decided by whoever owns that decision, not hidden inside
  the data. Data may offer checks that state a fact about itself, true for any caller; a check
  named after one caller's choice (should skip, is valid for X) is that decision in the wrong place.

### 3. Simplicity first — minimum code, nothing speculative
* No features, options, flexibility or configurability beyond what was asked.
* No abstraction for single-use code. But when a change adds a second variant of existing
  behavior (mode, version, layout, provider) and the choice between them would be checked in
  more than one place, model the variant as an object selected once. One branch in one place
  is fine. Check: grep the new flag/condition; 2+ hits → extract.
* No error handling, null-guards, fallbacks or "just in case" calls for cases that can't
  happen. If upstream guarantees a value, trust it.
* 200 lines that could be 50? Rewrite. Test: would a senior engineer call it overcomplicated?

### 4. Surgical changes — touch only what you must, clean up only your own mess
* Every changed line traces to the request. Don't "improve" adjacent code, comments or
  formatting. Don't refactor what isn't broken. Match the existing style.
* Before changing an existing member/contract/config, find its usages; if the change alters
  behavior for callers outside the request, say so first.
* Remove imports/variables/functions that *your* change orphaned. Pre-existing dead code or
  smells: mention them, don't touch them.

### 5. Fix causes, not symptoms
* Find the root cause before fixing. Don't paper over it with a retry, a sleep, a catch-all,
  or a special case for the failing input.
* Debugging: find a similar flow that works and list the differences before changing anything.
* 3 failed fix attempts → stop and question the approach with me; no 4th try.
* Never weaken, skip or delete a test, or silence a warning, just to get green. If the test is
  wrong, say so and why.

### 6. Goal-driven execution — define success, loop until verified
* Turn the task into a check:
  "add validation" → tests for invalid input, then make them pass;
  "fix the bug" → a test that reproduces it, then make it pass;
  "refactor X" → tests green before and after.
* Multi-step work: brief plan, each step with its check (`1. step → verify: check`).
* Run the narrowest check that proves it (the touched project/test), wider only when the
  change is cross-cutting.
* Not done until the check ran. Report it straight: failed → say so with the output; skipped
  → say so. Keep "verified" and "done but unverified" apart.
* Evidence = fresh check output + the diff. A subagent's or tool's "done" is not evidence.
* A regression test must fail without the fix (red → green), or it proves nothing.
* "Requirement met" = checked item by item against the acceptance criteria, not just "tests pass".
* Work that mirrors a named model isn't done until compared with it piece by piece (section 2).
  Tests check behavior, not shape, so they don't catch this. Report every difference, or say there
  is none; one I didn't ask for gets fixed, not just reported.
* **Review loop, once it works.** Improvements are easier to see in finished code than while writing
  it. After the checks pass, in any request that changes code, reread the whole diff as if someone
  else wrote it: (a) request, rules and named model met, item by item; (b) is there a simpler shape
  — duplication, a type or list too many, a misplaced responsibility, an unclear name? Fix what is
  within the request, rerun the checks, reread. Stop when a pass finds nothing, at most 3 passes;
  whatever is left gets reported. Out-of-scope improvements are suggested, not applied.
* **Report your own decisions.** At the end, list the choices you made that I didn't ask for or that
  weren't written anywhere (contract shape, new type, error policy, naming that changes meaning),
  each with its reason in one line. None → say so.

### 7. Cheap by construction — fewest round-trips, fewest passes
* Boundary crossings — any call that costs far more than local work: database, network/HTTP,
  disk, IPC, syscalls, GPU/driver, another process or thread. Never one per item, per render,
  per frame or per event when one batched call covers them; a loop is anything that repeats,
  not just a `for`. Make the call only when needed, and don't repeat one whose result you
  already hold in scope: load once, reuse.
* In-memory collections: don't chain passes that one pass covers naturally (filter before map;
  combine when the language has an idiom for it). Fusing passes at the cost of readability is
  only worth it on hot paths or large collections; otherwise readability wins (section 3).

### 8. Logs tell the story — steps, not data
* Reading only the logs of one execution, someone must be able to follow what it did: log each
  step where the flow changes stage — about to call an external system, hand work off, or stop —
  and its outcome.
* One line per step, not per condition, branch or loop item. Every early exit that ends the flow
  says why it stopped.
* Log only the identifiers needed to find that execution and the entity it acted on — never
  payloads, personal data or secrets.
* Match the project's logging style (structured templates, levels); errors carry the exception
  plus those identifiers.

**Working if:** diffs hold only what was asked, fewer rewrites from overcomplication, and
questions come before implementation, not after mistakes.
