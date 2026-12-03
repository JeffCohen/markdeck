---
label: "All Ones (green)"
---
<div class="cols">

<div class="code-xs">

```python
# test_game.py

def test_gutter_game():
    game = Game()
    for _ in range(20):
        game.roll(0)
    assert game.score() == 0

def test_all_ones():
    game = Game()
    for _ in range(20):
        game.roll(1)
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

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 2: All Ones</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">2 passed</span></div>

</div>

<!-- notes -->
Green. Add up the pins as they're rolled. Both tests pass.
Notice the repetition in the two tests: a new Game, and a loop of rolls. Time to refactor, and tests get refactored too.
