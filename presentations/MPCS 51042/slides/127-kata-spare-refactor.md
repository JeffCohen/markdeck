---
label: "Refactor: _is_spare"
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
        total = 0
        i = 0
        for frame in range(10):
            if self._is_spare(i):
                total += 10 + self.rolls[i + 2]
            else:
                total += self.rolls[i] + self.rolls[i + 1]
            i += 2
        return total

    def _is_spare(self, i):
        return self.rolls[i] + self.rolls[i + 1] == 10
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Refactor: Name It</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">3 passed</span></div>

</div>


<!-- notes -->
Refactor, still green. The condition needed a comment to explain it, so give it a name instead: _is_spare(i). The leading underscore: a helper, not part of Game's interface (week 6's convention).
