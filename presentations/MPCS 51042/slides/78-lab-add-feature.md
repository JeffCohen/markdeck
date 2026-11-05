# Lab: One Feature, Two Designs

Pick one, and add it to **both** `02_functions` and `03_classes`:

* Rows are worth different points: the top row 50, down to 10
* The ball speeds up a little every 10 bricks
* The top row takes two hits to break
* A sixth row of bricks

Then keep `uv run pytest 02_functions 03_classes` passing, and add a test for your feature.

<span class="accent">Discuss: how many places did you change in each version? Why?</span>

<!-- notes -->
Pairs or solo. About 15 minutes. They edit the checkpoint files directly (02_functions/breakout_functions.py and 03_classes/breakout_classes.py).
Ordered roughly easiest to hardest. Row points and a sixth row are quick; two-hit bricks needs a hit count per brick, which forces a decision about the brick's data shape.
What they'll find with row points (the instructor solution in ~/mpcs/2026/lectures/instructor/week6/ does this one): each brick becomes (rect, color, points). In the functions version, that change ripples through make_bricks, hit_brick, and draw. In the classes version, every change stays inside Wall: nothing outside Wall knows what a brick looks like. That's encapsulation paying off.
In BOTH versions some existing tests break, because the tests unpack (rect, color) themselves. Good discussion: tests that reach inside an object's data break when its insides change. Testing through methods (len(wall), wall.hit(ball)) holds up better.
Speed-up every 10 bricks: in the functions version, hit_brick can check len(bricks) % 10; in the classes version, Wall.hit or Game.update does. Either way, whoever owns the data decides.
Debrief: put a few answers to "how many places?" on the board.
