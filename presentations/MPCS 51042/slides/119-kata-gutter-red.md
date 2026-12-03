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

<div style="margin-top:10px">
<svg viewBox="0 0 1000 160" role="img" aria-label="A bowling scoresheet: ten frames, each with small boxes for its rolls (X for a strike, / for a spare, - for no pins) and a running total. The tenth frame has three boxes. Final score 0." style="width:100%;height:auto;color:var(--md-fg);font-family:var(--md-font-mono)">
<text x="56.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">1</text>
<rect x="10" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="42" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="57.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="72" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="87.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="56.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="148.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">2</text>
<rect x="102" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="134" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="149.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="164" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="179.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="148.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="240.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">3</text>
<rect x="194" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="226" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="241.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="256" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="271.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="240.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="332.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">4</text>
<rect x="286" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="318" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="333.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="348" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="363.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="332.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="424.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">5</text>
<rect x="378" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="410" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="425.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="440" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="455.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="424.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="516.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">6</text>
<rect x="470" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="502" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="517.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="532" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="547.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="516.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="608.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">7</text>
<rect x="562" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="594" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="609.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="624" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="639.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="608.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="700.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">8</text>
<rect x="654" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="686" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="701.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="716" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="731.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="700.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="792.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">9</text>
<rect x="746" y="40" width="92" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="778" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="793.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="808" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="823.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<text x="792.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
<text x="914.0" y="28" text-anchor="middle" font-size="18" style="fill:var(--md-muted)">10</text>
<rect x="838" y="40" width="152" height="110" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="900" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="915.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="930" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="945.0" y="62" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">-</text>
<rect x="960" y="40" width="30" height="30" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="914.0" y="125" text-anchor="middle" font-size="28" fill="currentColor">0</text>
</svg>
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
