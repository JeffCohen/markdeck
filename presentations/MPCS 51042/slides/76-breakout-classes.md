# Refactor 2: Objects

<svg viewBox="0 0 940 370" role="img" aria-label="Class design. A Game holds lives and score and has update, draw, over, and message methods. The Game has one Paddle, one Ball, and one Wall. Paddle holds rect, with move and draw. Ball holds rect and speed, with move, bounce_off_walls, bounce_off, missed, start_over, and draw. Wall holds bricks, with hit(ball), __len__, and draw." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<rect x="20" y="70" width="260" height="200" rx="10" fill="none" stroke-width="2.5" style="stroke:var(--md-accent)"/>
<text x="150" y="98" text-anchor="middle" font-size="21" font-weight="600" style="fill:var(--md-accent)">Game</text>
<line x1="20" y1="112" x2="280" y2="112" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="38" y="136" fill="currentColor">lives  score</text>
<text x="38" y="160" font-size="14" fill="#2dd4bf">paddle  ball  wall</text>
<line x1="20" y1="172" x2="280" y2="172" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="38" y="196" fill="currentColor">update()</text>
<text x="38" y="222" fill="currentColor">draw()</text>
<text x="38" y="248" fill="currentColor">over()</text>
<g stroke-width="2" stroke="currentColor" fill="none"><path d="M306 110 H330 V82 H360"/><path d="M306 170 H660"/><path d="M306 230 H330 V270 H360"/></g>
<g fill="none" stroke-width="2" style="stroke:var(--md-highlight)"><polygon points="282,110 294,102 306,110 294,118"/><polygon points="282,170 294,162 306,170 294,178"/><polygon points="282,230 294,222 306,230 294,238"/></g>
<text x="602" y="162" font-size="14" style="fill:var(--md-muted)">has a</text>
<rect x="360" y="10" width="230" height="145" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="475" y="38" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Paddle</text>
<line x1="360" y1="52" x2="590" y2="52" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="378" y="76" fill="currentColor">rect</text>
<line x1="360" y1="88" x2="590" y2="88" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="378" y="112" fill="currentColor">move()</text>
<text x="378" y="138" fill="currentColor">draw()</text>
<rect x="360" y="185" width="230" height="170" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="475" y="213" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Wall</text>
<line x1="360" y1="227" x2="590" y2="227" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="378" y="251" fill="currentColor">bricks</text>
<line x1="360" y1="263" x2="590" y2="263" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="378" y="287" fill="currentColor">hit(ball)</text>
<text x="378" y="313" fill="currentColor">__len__()</text>
<text x="378" y="339" fill="currentColor">draw()</text>
<rect x="660" y="46" width="260" height="248" rx="10" fill="none" stroke="currentColor" stroke-width="2"/>
<text x="790" y="74" text-anchor="middle" font-size="20" font-weight="600" fill="currentColor">Ball</text>
<line x1="660" y1="88" x2="920" y2="88" stroke-width="1" style="stroke:var(--md-muted)"/>
<text x="678" y="112" fill="currentColor">rect  speed</text>
<line x1="660" y1="124" x2="920" y2="124" stroke-width="1" stroke-dasharray="4 5" style="stroke:var(--md-muted)"/>
<text x="678" y="148" fill="currentColor">move()</text>
<text x="678" y="174" fill="currentColor">bounce_off(paddle)</text>
<text x="678" y="200" fill="currentColor">bounce_off_walls()</text>
<text x="678" y="226" fill="currentColor">missed()</text>
<text x="678" y="252" fill="currentColor">start_over()</text>
<text x="678" y="278" fill="currentColor">draw()</text>
</svg>

<!-- notes -->
Live-code this one too, in a fresh file, starting from 02_functions. Checkpoint: 03_classes/breakout_classes.py.
The design question for each piece of data: who owns it? speed only matters to the ball, so it lives in Ball. lives and score are about the whole game, so they live in Game. The bricks belong to the Wall.
Then each function from Refactor 1 moves to the object whose data it uses: bounce_off_walls() only touches the ball's rect and speed, so it becomes a Ball method. hit_brick() touches the bricks, so it becomes Wall.hit(ball), and it asks the ball to reverse_vertical() instead of changing the ball's speed itself.
Game "has a" Paddle, a Ball, and a Wall: objects built out of other objects (you'll also hear this called composition). Don't explain the diagram's notation: let them read it on intuition. The UML slide after the lab reveals what it was. Game.update() is the old move_paddle + move_ball, one frame at a time.
Wall.__len__ (week 5's special methods) means len(game.wall) works, so Game.over() reads naturally.
Order that works live: Paddle first (smallest), then Ball, then Wall, then Game last, then the new main().
Tests: uv run pytest 03_classes. The same behaviors as the functions version, checked through objects.
