---
label: "Bowling Kata (five tests)"
---
# Emergent Design

<div class="cols">

<svg viewBox="0 0 1000 470" role="img" aria-label="A design drawn up front: a Game has 10 Frames; a Frame has 1 or 2 Rolls and a next Frame; a TenthFrame is a Frame with an extra Roll." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="380" y="10" width="240" height="108" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="500" y="38" text-anchor="middle" font-size="20" font-weight="600" style="fill:var(--md-accent)">Game</text>
<line x1="380" y1="52" x2="620" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="396" y="78" font-size="17" fill="currentColor">roll(pins)</text>
<text x="396" y="104" font-size="17" fill="currentColor">score()</text>
<polygon points="500,118 508,130 500,142 492,130" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M500 142 V170" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="512" y="164" font-size="16" style="fill:var(--md-highlight)">10</text>
<rect x="380" y="170" width="240" height="160" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="500" y="198" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Frame</text>
<line x1="380" y1="212" x2="620" y2="212" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="396" y="238" font-size="17" fill="currentColor">score()</text>
<text x="396" y="264" font-size="17" fill="currentColor">is_strike()</text>
<text x="396" y="290" font-size="17" fill="currentColor">is_spare()</text>
<text x="396" y="316" font-size="17" fill="currentColor">bonus()</text>
<path d="M380 226 H320 V300 H380" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="310" y="256" font-size="16" text-anchor="end" fill="currentColor">next</text>
<text x="310" y="280" font-size="16" text-anchor="end" style="fill:var(--md-highlight)">0..1</text>
<polygon points="620,241 632,233 644,241 632,249" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M644 241 H760" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="752" y="233" font-size="16" text-anchor="end" style="fill:var(--md-highlight)">1..2</text>
<rect x="760" y="200" width="200" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="860" y="228" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Roll</text>
<line x1="760" y1="242" x2="960" y2="242" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="776" y="268" font-size="17" fill="currentColor">pins</text>
<polygon points="500,330 510,348 490,348" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M500 348 V376" fill="none" stroke-width="2" stroke="currentColor"/>
<rect x="380" y="376" width="240" height="82" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="500" y="404" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">TenthFrame</text>
<line x1="380" y1="418" x2="620" y2="418" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="396" y="444" font-size="17" fill="currentColor">score()</text>
<polygon points="620,417 632,409 644,417 632,425" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<path d="M644 417 H860 V282" fill="none" stroke-width="2" stroke="currentColor"/>
<text x="872" y="304" font-size="16" style="fill:var(--md-highlight)">1</text>
</svg>

<!-- col -->

<div class="code-xs">

```python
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

</div>

<!-- notes -->
The design we drew up front, and the design the tests produced. No Frame, no Roll, no TenthFrame: one class, a list, and a loop over ten frames.
That's not a rule that classes are bad. It's that TDD only builds what a test asks for, and here no test needed more. If a requirement came along that did (show each frame's score on a scoreboard, say), a Frame class might well earn its place, and the tests would keep the change safe.
The kata's lessons: write the least code that passes; when a test is hard to pass, step back and fix the design; refactor on green, tests included; and a design can emerge, simpler than the one you'd have drawn.
If time: do the kata live from scratch, or have pairs do it. game.py and test_game.py here are the finished versions.
