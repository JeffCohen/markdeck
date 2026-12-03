---
label: "Refactor the tests"
---
<div class="cols">

<div class="code-xs">

```python
# test_game.py

@pytest.fixture
def game():
    return Game()

def roll_many(game, n, pins):
    for _ in range(n):
        game.roll(pins)

def test_gutter_game(game):
    roll_many(game, 20, 0)
    assert game.score() == 0

def test_all_ones(game):
    roll_many(game, 20, 1)
    assert game.score() == 20
```

</div>

<!-- col -->

<div class="code-xs">

```python
# game.py

class Game:
    def __init__(self):
        self.total = 0

    def roll(self, pins):
        self.total += pins

    def score(self):
        return self.total
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Refactor the Tests</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">2 passed</span></div>

</div>


<!-- notes -->
Refactor, still green. The tests are code too: DRY applies. A fixture makes the Game (week 7's Test Fixtures), and roll_many replaces the loops.
The production code didn't change. Run the tests after every refactoring step.
