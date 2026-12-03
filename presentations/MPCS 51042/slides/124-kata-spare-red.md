---
label: "One Spare (red)"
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
        self.total = 0

    def roll(self, pins):
        self.total += pins

    def score(self):
        return self.total
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 3: One Spare</span><br><span class="text-red-400">● red</span>&nbsp; <span class="muted">2 passed, 1 failed</span><br><span class="muted" style="font-family:var(--md-font-mono)">assert 13 == 16</span></div>

</div>

<!-- notes -->
Red. A spare (5, 5) then a 3: the first frame scores 10 + 3, the second frame 3, so 16. We get 13: no bonus.
Ask: how would you make this pass? Try it in roll()... roll() doesn't know whether a roll finishes a spare, or what comes next. The design is wrong: roll() is computing the score, but the method's NAME says score() should. Next slide.
