# Tests as a Safety Net

<div class="code-sm">

```python
from initials import initials

def test_two_names():
    assert initials("ada lovelace") == "AL"

def test_extra_spaces_are_ignored():
    assert initials("  alan   turing ") == "AT"
```

</div>

<div class="cols">

<div class="code-sm">

```console
$ uv add --dev pytest
$ uv run pytest
5 passed in 0.01s
```

</div>

<!-- col -->

**Refactor:** change how code is organized, <span class="accent">not what it does</span>.

<span class="muted">Tests pass → refactor → tests still pass.</span>

</div>

<!-- notes -->
First thing tonight, because everything after depends on it. Before we change Breakout's organization, we need a way to prove we didn't change its behavior. That's a test suite: a safety net.
pytest is the tool most Python projects use. The rules: files named test_*.py, functions named test_*, and each one is plain assert, exactly like the self-checking homework. uv run pytest finds and runs them all.
uv add --dev pytest: a DEVELOPMENT dependency. You need it to work on the project, not to run it. It goes in a separate dev group in pyproject.toml. (The week6 folder is already a uv project with pygame-ce and pytest: uv sync.)
Demo: 00_pytest/, where every test starts out commented out. Run uv run pytest 00_pytest: collected 0 items, no tests ran. pytest found the file, but having no tests isn't a pass. Uncomment test_two_names: 1 passed. Then uncomment the rest a couple at a time, until 5 passed. (Have them predict test_extra_spaces_are_ignored first.) Then break initials() on purpose (drop .upper()) and run again: pytest shows exactly which tests failed and what it got: 'al' vs 'AL'. Put it back.
Refactoring is a precise word: change the structure, keep the behavior. You can only claim "keep the behavior" if something checks it.
Tonight the tests come AFTER the code: they pin down what it already does. Writing the test FIRST is test-driven development: after the lab.
