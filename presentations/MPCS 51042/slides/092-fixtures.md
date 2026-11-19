# Test Fixtures

<div class="code-sm">

```python
import json
from pathlib import Path
import pytest
from movie import Movie

@pytest.fixture
def arrival():
    path = Path(__file__).parent / "arrival.json"
    return json.loads(path.read_text())

def test_title(arrival):
    assert Movie.from_json(arrival).title == "Arrival"

def test_year(arrival):
    assert Movie.from_json(arrival).year == 2016
```

</div>

<span class="muted">A parameter named <code>arrival</code> → pytest runs the fixture and passes in what it returns. Fresh for every test.</span>

<!-- notes -->
A fixture is setup that tests share: the test data, or an object in a known state. Write it once, as a function marked @pytest.fixture.
The magic is the parameter name. test_title asks for arrival, so pytest finds the fixture called arrival, runs it, and passes in the result. No call, no import of the fixture.
Each test gets a fresh one. If test_title changed the dict, test_year still gets a clean copy: tests can't leak into each other.
Path(__file__).parent: the folder this test file is in, so it finds arrival.json no matter where you ran pytest from.
Why a saved JSON file instead of calling the real API? Tests should be fast, run offline, and give the same answer every time. The live API is slow, needs a key, and its data changes (ratings move daily).
The older style also works: setup_function() runs before every test in the file. Fixtures are what pytest recommends: each test says what it needs. (A plain function named setup() no longer runs; pytest 8 dropped it.)
