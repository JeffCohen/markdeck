# UML Essentials

<svg viewBox="0 0 1000 420" role="img" aria-label="UML class diagram basics. A class is a box: its name on top, its methods below; for example Ball with move, bounce_off(paddle), missed, and draw. Aggregation, has a: Game has a Paddle, drawn as a line with a hollow diamond on the Game end. Inheritance, is a: ToughBrick is a Brick, drawn as a line with a hollow triangle pointing at the parent, Brick." style="width:100%;height:auto;max-height:66vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:18px">
<text x="20" y="22" font-size="15" fill="#2dd4bf">A CLASS</text>
<rect x="20" y="34" width="280" height="200" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="160" y="68" text-anchor="middle" font-size="21" font-weight="600" style="fill:var(--md-accent)">Ball</text>
<line x1="20" y1="84" x2="300" y2="84" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="40" y="120" fill="currentColor">move()</text>
<text x="40" y="150" fill="currentColor">bounce_off(paddle)</text>
<text x="40" y="180" fill="currentColor">missed()</text>
<text x="40" y="210" fill="currentColor">draw()</text>
<text x="20" y="264" font-size="14" style="fill:var(--md-muted)">top: the class name</text>
<text x="20" y="284" font-size="14" style="fill:var(--md-muted)">below: its methods</text>
<text x="380" y="22" font-size="15" fill="#2dd4bf">AGGREGATION: has a</text>
<rect x="380" y="34" width="200" height="120" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="480" y="66" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Game</text>
<line x1="380" y1="80" x2="580" y2="80" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="398" y="112" fill="currentColor">update()</text>
<text x="398" y="138" fill="currentColor">draw()</text>
<polygon points="582,94 602,82 622,94 602,106" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<line x1="622" y1="94" x2="780" y2="94" stroke-width="2" stroke="currentColor"/>
<rect x="780" y="34" width="200" height="120" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="880" y="66" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Paddle</text>
<line x1="780" y1="80" x2="980" y2="80" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="798" y="112" fill="currentColor">move()</text>
<text x="798" y="138" fill="currentColor">draw()</text>
<text x="380" y="182" font-size="14" style="fill:var(--md-muted)">a Game has a Paddle: the diamond sits on the whole</text>
<text x="380" y="242" font-size="15" fill="#2dd4bf">INHERITANCE: is a</text>
<rect x="380" y="254" width="200" height="120" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="480" y="286" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">ToughBrick</text>
<line x1="380" y1="300" x2="580" y2="300" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="398" y="332" fill="currentColor">hit()</text>
<line x1="580" y1="314" x2="758" y2="314" stroke-width="2" stroke="currentColor"/>
<polygon points="758,300 780,314 758,328" fill="none" stroke-width="2" style="stroke:var(--md-highlight)"/>
<rect x="780" y="254" width="200" height="120" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="880" y="286" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Brick</text>
<line x1="780" y1="300" x2="980" y2="300" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="798" y="332" fill="currentColor">hit()</text>
<text x="798" y="358" fill="currentColor">draw()</text>
<text x="380" y="402" font-size="14" style="fill:var(--md-muted)">a ToughBrick is a Brick: the triangle points at the parent</text>
</svg>

<!-- notes -->
The reveal: flip back to the Refactor 2 diagram. You read that all night without me explaining it, right? Mostly intuitive. That's UML. Here's a bit more about it.
UML, the Unified Modeling Language, came out of the 1990s with over a dozen kinds of diagrams and a lot of ceremony. Most of it is rarely used today. But the basic class diagram is still the quickest way to sketch a design on a whiteboard, so here's the part worth knowing.
A class is a box: the name on top, the methods below. You can add a middle section for attributes (the Refactor 2 diagram did), but name plus methods is usually enough.
Aggregation, "has a": a line with a hollow diamond on the WHOLE. Game has a Paddle. In code: self.paddle = Paddle() inside Game.__init__.
Inheritance, "is a": a line with a hollow triangle pointing at the PARENT. ToughBrick is a Brick. In code: class ToughBrick(Brick). That's week 8; a two-hit brick was one of the lab ideas, so anyone who built it can picture this.
Read the arrows out loud: "Game has a Paddle", "ToughBrick is a Brick". If the sentence sounds wrong, the arrow is wrong.
That's all the UML we'll use. Those diamonds on Game in the Refactor 2 diagram were aggregation all along. Then sketch whoever's lab design changed the classes.
