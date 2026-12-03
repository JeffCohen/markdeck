---
label: "Step back: rolls list"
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

@pytest.mark.skip
def test_one_spare(game):
    game.roll(5)
    game.roll(5)        # spare
    game.roll(3)
    roll_many(game, 17, 0)
    assert game.score() == 16
```

</div>

<!-- col -->

<div class="code-xs">

```python
# game.py

class Game:
    def __init__(self):
        self.rolls = []

    def roll(self, pins):
        self.rolls.append(pins)

    def score(self):
        return sum(self.rolls)
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Step Back</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">2 passed, 1 skipped</span></div>

</div>


<!-- notes -->
Green, with test 3 skipped. When a test is hard to pass, the design is telling you something. Don't fight it: skip the new test, get back to green, and refactor.
The change: roll() just remembers the rolls; score() does the scoring. Both old tests still pass, so the refactoring is safe.
pytest.mark.skip: a test you mean to come back to, which shows up as "skipped", not forgotten.
