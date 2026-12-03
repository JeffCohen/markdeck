---
label: "One Spare (green)"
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
            if self.rolls[i] + self.rolls[i + 1] == 10:
                total += 10 + self.rolls[i + 2]
            else:
                total += self.rolls[i] + self.rolls[i + 1]
            i += 2
        return total
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 3: One Spare</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">3 passed</span></div>

</div>

<!-- notes -->
Green. Unskip the test. Now score() walks the rolls two at a time, one frame per pass of the loop. A spare adds the next roll as its bonus.
i is the index of the frame's first roll. Ten frames: range(10).
