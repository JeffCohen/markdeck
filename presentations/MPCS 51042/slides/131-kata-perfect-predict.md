---
label: "Perfect Game (predict)"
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

def test_perfect_game(game):
    roll_many(game, 12, 10)
    assert game.score() == 300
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

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 5: Perfect Game</span><br><span class="highlight">● ?</span>&nbsp; <span class="muted">run the tests</span></div>

</div>


<!-- notes -->
Predict before revealing. Twelve strikes: ten frames, plus the two bonus rolls the tenth frame earns. 300 is a perfect game.
Ask: what do we have to change to make this pass? Most people expect to write the tenth-frame code now: the TenthFrame class from the diagram.
