---
label: "One Strike (red)"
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

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 4: One Strike</span><br><span class="text-red-400">● red</span>&nbsp; <span class="muted">3 passed, 1 failed</span><br><span class="muted" style="font-family:var(--md-font-mono)">IndexError: list index out of range</span></div>

</div>

<!-- notes -->
Red, and not the failure you'd guess. A strike then 3, 4: the first frame scores 10 + 3 + 4, the second 3 + 4, so 24. Predict what happens first: most say "17".
It crashes instead: IndexError. A strike is a frame of ONE roll, so this game has only 19 rolls. The loop still reads two rolls per frame, and the tenth frame runs off the end of the list.
Ask: what's different about a strike? The next frame starts one roll later, not two.
