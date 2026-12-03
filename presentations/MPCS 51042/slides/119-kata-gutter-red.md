---
label: "Gutter Game (red)"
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
# game.py: nothing yet
```

</div>

<div style="font-size:18px;line-height:1.6;margin-top:0.4em"><span class="fg" style="font-weight:600">Test 1: Gutter Game</span><br><span class="text-red-400">● red</span>&nbsp; <span class="muted">0 passed, 1 failed</span><br><span class="muted" style="font-family:var(--md-font-mono)">ImportError: cannot import name 'Game'</span></div>

</div>

<!-- notes -->
Red. The simplest game there is: twenty rolls, no pins. It fails because Game doesn't exist yet: pytest can't even import it. A failing test is the first step, and "it doesn't run at all" counts as failing.
The test is also the first design decision: Game has roll(pins) and score(). That's the whole interface the problem asks for.
