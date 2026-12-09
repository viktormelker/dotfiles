---
name: python-testing
description: Use when writing, changing, or reviewing Python pytest tests, including regression tests, fixtures, parametrization, mocks, and assertions.
---

# Python testing

## Verify the test catches the behavior

1. Write a focused test for the feature or fix. Use the repository's test runner and run the test before changing production code. Check that it fails for the expected behavior, not because of a broken import, fixture, or typo.
2. Run the same test after the change and confirm it passes. If the fix already exists, use a safe pre-fix checkout or isolated copy for the failing run. If you cannot observe the failure, say so.
3. Keep the tests tied to the current change. Leave unrelated coverage improvements for a separate change.

## Keep tests readable

- Name each test for one observable behavior. Include at least one assertion. Multiple assertions are fine if they prove the same behavior; avoid rechecking unrelated details that other tests already cover.
- Keep inputs and expected values that explain the case visible in the test. Use pytest fixtures for setup, teardown, and ordering via fixture dependencies. Use plain functions for reusable data and pass meaningful values explicitly, including values used by database seed helpers.
- Use one `pytest.mark.parametrize` with explicit rows when testing the same behavior across multiple inputs. Don't nest parametrization or use it for a single case.
- Exercise production code through its interface. Mock dependencies when needed, but don't only assert what you configured the mock to return. Cover cases that can occur at real call sites. At an externally callable boundary, cover invalid inputs callers can actually send.
- Assert exact values that matter. Ignore unrelated fields or check only type or presence where that is the contract, such as a generated ID. Put reusable assertion helpers in a shared test module.

See [Fixture example](references/fixtures.md) for a database regression test that keeps the case visible.
