# Refactor 1: Small Functions

<svg viewBox="0 0 1000 420" role="img" aria-label="The old main loop had four commented sections. Each comment becomes a function name: handle events becomes handle_events; move the paddle becomes move_paddle; move the ball and bounce it becomes move_ball, which itself splits into bounce_off_walls, bounce_off_paddle, and hit_brick; draw everything becomes draw." style="width:100%;height:auto;max-height:68vh;color:var(--md-fg);font-family:var(--md-font-mono);font-size:17px">
<text x="20" y="22" font-size="15" fill="#2dd4bf">BEFORE: main(), about 80 lines</text>
<text x="600" y="22" font-size="15" fill="#2dd4bf">AFTER: one function each</text>
<rect x="20" y="36" width="420" height="376" rx="10" fill="none" stroke="currentColor" stroke-width="1.6"/>
<text x="36" y="64" fill="currentColor">while running:</text>
<g style="fill:var(--md-highlight)">
<text x="56" y="100"># 1. Handle events</text>
<text x="56" y="168"># 2. Move the paddle</text>
<text x="56" y="236"># 3. Move the ball</text>
<text x="56" y="352"># 4. Draw everything</text>
</g>
<g style="fill:var(--md-muted)" font-size="14">
<text x="76" y="124">for event in ...: (8 lines)</text>
<text x="76" y="192">if keys[...]: (6 lines)</text>
<text x="76" y="260">walls, paddle, bricks,</text>
<text x="76" y="282">missed it... (24 lines)</text>
<text x="76" y="376">fill, draw, message (18 lines)</text>
</g>
<g stroke-width="2" style="stroke:var(--md-accent)">
<line x1="300" y1="95" x2="586" y2="95"/><line x1="300" y1="163" x2="586" y2="163"/>
<line x1="300" y1="231" x2="586" y2="231"/><line x1="300" y1="347" x2="586" y2="347"/>
</g>
<g style="fill:var(--md-accent)">
<polygon points="598,95 586,101 586,89"/><polygon points="598,163 586,169 586,157"/>
<polygon points="598,231 586,237 586,225"/><polygon points="598,347 586,353 586,341"/>
</g>
<g font-size="19" fill="currentColor">
<text x="604" y="101">handle_events()</text>
<text x="604" y="169">move_paddle()</text>
<text x="604" y="237">move_ball()</text>
<text x="604" y="353">draw()</text>
</g>
<g font-size="16" fill="currentColor">
<text x="640" y="268">bounce_off_walls()</text>
<text x="640" y="294">bounce_off_paddle()</text>
<text x="640" y="320">hit_brick()</text>
</g>
<path d="M618 244 V316" fill="none" stroke-width="1.5" style="stroke:var(--md-muted)"/>
<g stroke-width="1.5" style="stroke:var(--md-muted)"><line x1="618" y1="263" x2="632" y2="263"/><line x1="618" y1="289" x2="632" y2="289"/><line x1="618" y1="315" x2="632" y2="315"/></g>
</svg>

<!-- notes -->
Live-code this in 01_one_loop/breakout.py; students code along. Checkpoint if anyone falls behind: 02_functions/breakout_functions.py.
The trick: when you've written a comment to explain a block of code, the comment is usually a function name waiting to happen. "# 2. Move the paddle" becomes move_paddle(). Now main() can say what it does instead of how.
Order that works live: move_paddle first (smallest, no return value), then draw, then handle_events (returns running and restart), then move_ball last and split it: bounce_off_walls, bounce_off_paddle, hit_brick (returns the points).
After each extraction: uncomment the next numbered block of tests in 01_one_loop/test_breakout.py (steps 1-6 follow this order), run uv run pytest 01_one_loop, and play a few seconds. Each commented test imports its own function inside the test, so uncommenting one too early fails only that test.
Deciding parameters: a name the block READS that was set earlier is a parameter. A name it ASSIGNS that's used later must be returned, unless the object is changed in place (paddle and ball are Rects, speed and bricks are lists). lives and score are ints, so they come back. speed comes back too, because speed = [4, -4] rebinds the local name instead of changing the list (speed[:] = [4, -4] would change it in place, and then no return is needed).
Notice what each function needs passed in. move_paddle needs paddle. move_ball needs ball, speed, paddle, bricks, lives, score, and has to hand back speed, lives, and score. That's the next slide.
Why hit_brick RETURNS the points instead of changing score: score is an int, and ints are immutable. A function can't change the caller's int; it can only return a new one (callback: week 3, and the UnboundLocalError slide).
