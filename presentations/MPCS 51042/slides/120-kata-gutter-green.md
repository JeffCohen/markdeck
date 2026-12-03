---
label: "Gutter Game (green)"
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
```

</div>

<!-- col -->

<div class="code-xs">

```python
# game.py

class Game:
    def roll(self, pins):
        pass

    def score(self):
        return 0
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 1: Gutter Game</span><br><span class="text-green-400">● green</span>&nbsp; <span class="muted">1 passed</span></div>

</div>

<!-- notes -->
Green. The least code that passes: score() returns 0. It feels like cheating, and that's the point: the tests haven't asked for anything more yet.
Week 7's rule: write the least code that makes the test pass.
