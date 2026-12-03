---
label: "All Ones (red)"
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
    def roll(self, pins):
        pass

    def score(self):
        return 0
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 2: All Ones</span><br><span class="text-red-400">● red</span>&nbsp; <span class="muted">1 passed, 1 failed</span><br><span class="muted" style="font-family:var(--md-font-mono)">assert 0 == 20</span></div>

</div>

<!-- notes -->
Red. Twenty rolls of one pin each should score 20. The hard-coded 0 can't pass this one, which is why we wrote it.
Ask: what's the least code that passes both tests?
