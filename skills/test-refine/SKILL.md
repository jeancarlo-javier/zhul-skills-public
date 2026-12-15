---
name: test-refine
description: Make a test suite earn its keep. Fix tests that cannot fail, remove tests that are not needed, add only the tests that are missing, and simplify the rest. Use when you write, change, fix, review or clean up tests, when a test fails, or on /test-refine.
---

A test earns its place only if it fails when the code under test is wrong.
Scope: the tests the user names, otherwise the tests the current change touches. Keep the project's test framework and conventions.

Do what the task asks and no more:

- **Improve, review or clean up tests:** sections 1 to 5.
- **Add tests:** section 1, then write only the needed ones.
- **Simplify tests:** section 3. Report weak or missing tests you notice; do not fix or add them.
- **Make a failing test pass:** this is a code task, not a test task. Read the requirement. If the code is wrong, fix the code. Change the test only if the test contradicts the requirement, and say so. Leave every other test as it is and report gaps you notice.

## 1. Which tests are needed

A test is needed only if all four are true:

1. **Break:** you can name a change to the code that makes it fail, and that change is a bug. A changed constant, message wording or internal structure is a decision, not a bug.
2. **Source:** the expected value comes from outside the code under test: the requirement, spec, docs, changelog, ticket or a worked example. Search for it first. Ask the user only if nothing settles it. Never take it from the logic, helpers or output of the code under test.
3. **Seam:** it observes behavior through the public interface.
4. **Gap:** no other test, type or compiler check catches the same break.

Needed: a bug fix (the test fails without the fix); logic with a branch, loop, parser, calculation or state change; validation of outside input; money, security, data writes; the contract your code emits at a boundary; each edge the code or the requirement treats differently, on both sides of the limit.

Not needed: config, wiring, pure delegation; getters, constructors, constants; behavior of the framework or a library; a second input for the same branch; what a wider test already catches; tests written for coverage.

## 2. Judge each test in scope

- **Cannot fail:** the expected value is computed the way the code computes it; it asserts only that a value exists or that nothing crashed; it asserts what its own mock was set to return. Rewrite it with a literal expected value from the source, on the real code.
- **Fails without a bug:** it asserts a constant, exact wording, private state, or the calls between internal parts. Assert the behavior that depends on them, or delete it.
- **Lies:** a mock does what the real dependency never does, or lacks fields the real one has. Replace only what is outside the system (network, clock, randomness, sometimes files and the database), and make the replacement answer as the real one is documented to, for success and for each failure. Run your own code for real, the parts the code under test calls included.
- **Unstable:** it sleeps, depends on test order or shares state. Wait for the condition. Give each test its own state.
- **Duplicate:** several inputs for one branch. Keep one, or merge them into one table of cases with literal expected values.
- **Real behavior, badly written:** fix or merge it. Never delete it.
- **Missing:** change the code in your head: a constant, a branch, a limit, a validation, a side effect. A change that no test catches and that passes section 1 gets one test.

## 3. Simplify

After the tests are correct: one table for tests of the same shape; names that state the behavior; one behavior per test; shared setup only when it repeats; delete helpers and fixtures nothing uses. A shorter suite must catch every bug the longer one caught.

## 4. Guardrails

- When you were asked to improve, add or simplify tests, do not change the code under test. A correct test that exposes a bug stays, failing. Report the bug first in your reply: what the requirement says, what the code does. This does not apply when you were asked to make a failing test pass: then the fix is the task.
- Before you delete a test, name which of the four conditions it fails.
- Run the suite before and after if you can. For each test you added or fixed, break the code, see the test fail, then revert. If you cannot run tests, say so.

## 5. Report

Short, by group, skip empty groups: bugs found; removed (why); fixed; merged; added (the break each one catches); left untested (why); what you ran.
