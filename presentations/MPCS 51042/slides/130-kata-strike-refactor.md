---
label: "Refactor: _is_strike, sum"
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

def test_one_strike(game):
    game.roll(10)       # strike
    game.roll(3)
    game.roll(4)
    roll_many(game, 16, 0)
    assert game.score() == 24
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
            if self._is_strike(i):
                total += sum(self.rolls[i:i + 3])
                i += 1
            elif self._is_spare(i):
                total += sum(self.rolls[i:i + 3])
                i += 2
            else:
                total += sum(self.rolls[i:i + 2])
                i += 2
        return total

    def _is_strike(self, i):
        return self.rolls[i] == 10

    def _is_spare(self, i):
        return self.rolls[i] + self.rolls[i + 1] == 10
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Refactor: Look Again</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">4 passed</span></div>

</div>


<!-- notes -->
Refactor, still green. _is_strike(i), to match _is_spare.
Then look again at the arithmetic. A strike is 10 + the next two rolls: that's the sum of three rolls starting at i. A spare is the two rolls that make 10, plus the next: also the sum of three rolls. An open frame: the sum of two. Slices say it directly.
The design got simpler as it grew, not more complicated.
