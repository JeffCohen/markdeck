# Classes, Instances, Methods

<svg viewBox="0 0 1000 440" role="img" aria-label="Left: a function, shout(text), stands alone; you pass it everything it needs. Right: a method, increment(self), is defined inside the class Counter. The class holds the methods, once. Each instance made from it, a and b, holds its own data: a's count is 2, b's count is 1. Calling a.increment() looks up increment in the class and passes a in as self: it means Counter.increment(a)." style="width:100%;height:auto;max-height:64vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:18px">
<text x="20" y="22" font-size="15" fill="#2dd4bf">FUNCTION</text>
<rect x="20" y="34" width="290" height="126" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="38" y="70" fill="currentColor">def shout(text):</text>
<text x="58" y="98" font-size="16" style="fill:var(--md-muted)">return text.upper()</text>
<line x1="20" y1="114" x2="310" y2="114" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="38" y="144" style="fill:var(--md-accent)">shout("hi")</text>
<text x="20" y="190" font-size="14" style="fill:var(--md-muted)">stands alone: you pass in</text>
<text x="20" y="210" font-size="14" style="fill:var(--md-muted)">everything it needs</text>
<text x="380" y="22" font-size="15" fill="#2dd4bf">METHOD: a function inside a class</text>
<rect x="380" y="34" width="300" height="160" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="398" y="66" font-weight="600" style="fill:var(--md-accent)">class Counter</text>
<line x1="380" y1="80" x2="680" y2="80" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="398" y="110" fill="currentColor">__init__(self)</text>
<text x="398" y="142" fill="currentColor">increment(self)</text>
<text x="398" y="180" font-size="14" fill="#2dd4bf">methods: stored once, here</text>
<rect x="380" y="290" width="135" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="398" y="322" font-weight="600" fill="currentColor">a</text>
<line x1="380" y1="336" x2="515" y2="336" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="398" y="370" fill="currentColor">count <tspan style="fill:var(--md-highlight)">2</tspan></text>
<rect x="545" y="290" width="135" height="100" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="563" y="322" font-weight="600" fill="currentColor">b</text>
<line x1="545" y1="336" x2="680" y2="336" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="563" y="370" fill="currentColor">count <tspan style="fill:var(--md-highlight)">1</tspan></text>
<g stroke-width="1.8" stroke-dasharray="6 5" style="stroke:var(--md-muted)"><line x1="448" y1="288" x2="500" y2="210"/><line x1="612" y1="288" x2="560" y2="210"/></g>
<g style="fill:var(--md-muted)"><polygon points="507,199 504,215 492,207"/><polygon points="553,199 568,207 556,215"/></g>
<text x="530" y="255" text-anchor="middle" font-size="14" style="fill:var(--md-muted)">instances of</text>
<text x="380" y="418" font-size="14" fill="#2dd4bf">data: one set per instance</text>
<text x="730" y="96" font-size="15" fill="#2dd4bf">YOU WRITE</text>
<text x="730" y="126" font-size="20" style="fill:var(--md-accent)">a.increment()</text>
<text x="730" y="176" font-size="15" fill="#2dd4bf">PYTHON DOES</text>
<text x="730" y="206" font-size="20" style="fill:var(--md-highlight)">Counter.increment(a)</text>
<text x="730" y="250" font-size="14" style="fill:var(--md-muted)">finds increment in the class,</text>
<text x="730" y="270" font-size="14" style="fill:var(--md-muted)">passes a in as self</text>
</svg>

<!-- notes -->
The switch to OO mode. First, a catch-up on vocabulary from week 5, because Refactor 2 leans on it.
A FUNCTION stands alone: def at the top level of a file, called by name, and you pass in everything it needs: shout("hi").
A METHOD is a function defined inside a class. Its first parameter is self, and you call it ON an object: a.increment().
A CLASS is the blueprint: calling it, Counter(), makes a new INSTANCE (an object). Each instance holds its own data (attributes): a's count and b's count are separate, so a.increment() twice and b.increment() once leaves 2 and 1.
Methods are stored ONCE, in the class, not copied into each instance. a.__dict__ is just {'count': 2}; "increment" in a.__dict__ is False, "increment" in Counter.__dict__ is True.
So how does a.increment() work? Python doesn't find increment in a, so it looks in a's class, finds Counter.increment, and calls it with a as the first argument: a.increment() means Counter.increment(a). That's all self is: the instance the method was called on. You can even write Counter.increment(a) yourself; it does the same thing.
Ask: if methods live in the class, how does increment know whose count to change? (self.)
This is also what's next for Breakout, in one picture: after Refactor 1, our loose functions take everything as parameters (left); as methods, they'll reach their data through self (right).
