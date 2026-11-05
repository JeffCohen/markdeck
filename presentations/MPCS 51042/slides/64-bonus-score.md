# Bonus: Make Score Better

<div class="cols">

<div class="code-sm">

```python
class Score:
    def __init__(self, points=0,
                 rounds=0, coops=0):
        self.points = points
        self.rounds = rounds
        self.coops = coops
```

</div>

In `play_match`, each round becomes:

<div class="code-sm">

```python
c = 1 if move == "cooperate" else 0
Score(points, 1, c)
```

</div>

<!-- col -->

Then make the leaderboard say:

<div class="code-sm">

```text
1427 pts, 97% cooperative  Ada
1408 pts, 99% cooperative  Grudger
1371 pts,  4% cooperative  Always Keep
```

</div>

* `__add__`: combine all three fields
* `__repr__`: points and % cooperative
* `__lt__`: points; break ties by cooperation
* `__eq__`: you decide what "equal" means
* Extra: `__radd__`, so plain `sum(scores)` works

</div>

<!-- notes -->
Only if there's time, after the bots are working and before the class tournament. Students work in their own copy of 07_tournament/.
Two files change: score.py (three fields, four methods) and about five lines of play_match in tournament.py (each round records Score(points, 1, c) for each bot, where c is 1 if that bot cooperated, else 0).
__repr__: guard against 0 rounds before dividing.
__lt__ tie-break: comparing tuples does it in one line, (self.points, self.rate) < (other.points, other.rate). Python compares tuples left to right.
__eq__ is a real design question: same points only, or all three fields? There's no single right answer; let them argue. (If they pick all three, sorting still only needs __lt__.)
__radd__: sum() starts from 0, and 0 + Score fails (the sum() trap from 06_special_methods.ipynb). __radd__ is called for 0 + score when int doesn't know how; returning self when other == 0 makes sum(scores) work with no start value.
The payoff: with cooperation rates on the leaderboard, the class can SEE nice bots near the top before the Axelrod slide confirms it. The sample numbers on the slide are illustrative.
