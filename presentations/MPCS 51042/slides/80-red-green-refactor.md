# Red, Green, Refactor

<svg viewBox="0 0 1000 420" role="img" aria-label="The test-driven development cycle. Red: write a test for the next small behavior and watch it fail. Green: write the least code that makes it pass. Refactor: clean up the code with all the tests still passing. Then repeat with the next behavior." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:19px">
<circle cx="200" cy="200" r="120" fill="none" stroke-width="3" stroke="#ef4444"/>
<text x="200" y="185" text-anchor="middle" font-size="30" font-weight="600" fill="#ef4444">RED</text>
<text x="200" y="218" text-anchor="middle" font-size="16" fill="currentColor">write a test</text>
<text x="200" y="240" text-anchor="middle" font-size="16" fill="currentColor">watch it fail</text>
<circle cx="500" cy="200" r="120" fill="none" stroke-width="3" stroke="#22c55e"/>
<text x="500" y="185" text-anchor="middle" font-size="30" font-weight="600" fill="#22c55e">GREEN</text>
<text x="500" y="218" text-anchor="middle" font-size="16" fill="currentColor">the least code</text>
<text x="500" y="240" text-anchor="middle" font-size="16" fill="currentColor">that passes</text>
<circle cx="800" cy="200" r="120" fill="none" stroke-width="3" style="stroke:var(--md-accent)"/>
<text x="800" y="185" text-anchor="middle" font-size="30" font-weight="600" style="fill:var(--md-accent)">REFACTOR</text>
<text x="800" y="218" text-anchor="middle" font-size="16" fill="currentColor">clean it up</text>
<text x="800" y="240" text-anchor="middle" font-size="16" fill="currentColor">tests stay green</text>
<g stroke-width="2.5" stroke="currentColor" fill="none"><line x1="322" y1="200" x2="364" y2="200"/><line x1="622" y1="200" x2="664" y2="200"/></g>
<g fill="currentColor"><polygon points="378,200 364,207 364,193"/><polygon points="678,200 664,207 664,193"/></g>
<path d="M800 322 C800 410, 200 410, 200 336" fill="none" stroke-width="2.5" style="stroke:var(--md-muted)"/>
<polygon points="200,322 193,338 207,338" style="fill:var(--md-muted)"/>
<text x="500" y="404" text-anchor="middle" font-size="16" style="fill:var(--md-muted)">next small behavior</text>
</svg>

<!-- notes -->
Hour 1 wrote tests AFTER the code, to protect a refactor. Now we flip it: test-driven development (TDD) writes the test FIRST.
Red: write a test for the next small thing the code should do, and run it. It must fail, and fail for the right reason. A test you've never seen fail might not be testing anything.
Green: write the least code that makes it pass. Even something that looks like cheating (return ["gray"] * 5) counts: the next test will force a real solution. Small steps keep you from building things nobody asked for.
Refactor: now that it works, make it good: names, duplication, structure. The tests are the safety net from hour 1, so you can change code fearlessly.
Then pick the next small behavior and go around again. Each loop is a few minutes.
Why bother? You only write code a test asked for; every behavior has a test before it exists; and the tests shape the design (next slides: they'll tell us when we need an object).
