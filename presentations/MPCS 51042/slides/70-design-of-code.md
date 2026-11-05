# The Design of Code

<svg viewBox="0 0 1000 400" role="img" aria-label="Two programs that behave the same are not equally good. Good design means code that is easy to change: small pieces, honest names, one job each, and testable." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:20px">
<rect x="40" y="20" width="400" height="120" rx="12" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="240" y="70" text-anchor="middle" font-size="22" fill="currentColor">program A</text>
<text x="240" y="104" text-anchor="middle" font-size="16" fill="#2dd4bf">plays Breakout</text>
<rect x="560" y="20" width="400" height="120" rx="12" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="760" y="70" text-anchor="middle" font-size="22" fill="currentColor">program B</text>
<text x="760" y="104" text-anchor="middle" font-size="16" fill="#2dd4bf">plays Breakout, exactly the same</text>
<text x="500" y="88" text-anchor="middle" font-size="30" style="fill:var(--md-highlight)">=</text>
<text x="500" y="196" text-anchor="middle" font-size="24" fill="currentColor">Which is better?  The one that's <tspan style="fill:var(--md-accent)">easier to change</tspan>.</text>
<g font-size="19" text-anchor="middle">
<rect x="40" y="250" width="205" height="110" rx="10" fill="none" stroke-width="2" style="stroke:var(--md-accent)"/>
<text x="142" y="300" fill="currentColor">small pieces</text>
<text x="142" y="330" font-size="14" style="fill:var(--md-muted)">fits in your head</text>
<rect x="272" y="250" width="205" height="110" rx="10" fill="none" stroke-width="2" style="stroke:var(--md-accent)"/>
<text x="374" y="300" fill="currentColor">clear naming</text>
<text x="374" y="330" font-size="14" style="fill:var(--md-muted)">says what it does</text>
<rect x="504" y="250" width="205" height="110" rx="10" fill="none" stroke-width="2" style="stroke:var(--md-accent)"/>
<text x="606" y="300" fill="currentColor">one job each</text>
<text x="606" y="330" font-size="14" style="fill:var(--md-muted)">one reason to change</text>
<rect x="736" y="250" width="224" height="110" rx="10" fill="none" stroke-width="2" style="stroke:var(--md-accent)"/>
<text x="848" y="300" fill="currentColor">testable</text>
<text x="848" y="330" font-size="14" style="fill:var(--md-muted)">you can prove it works</text>
</g>
</svg>

<!-- notes -->
The theme for the rest of the course. So far: can you make it work? From here on: how should it be organized?
Two programs with identical behavior can be very different to live with. Code gets read far more often than it gets written, and it keeps changing: new features, bug fixes, other people.
The measure of good design: how easy is it to change safely? The four traits are what make that true.
Small pieces: a function you can read in one screen and hold in your head. Honest names: the name tells you what it does, so you don't have to read the body. One job each: each piece has one reason to change, so a change lands in one place. Testable: you can prove it still works after you change it.
Tonight: the Breakout game from last week, in three designs. Same game every time; only the organization changes.
Ask the class: who has opened their own code from a month ago and couldn't follow it?
