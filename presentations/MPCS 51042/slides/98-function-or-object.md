# Function or Object?

<div class="cols">

### No memory: a function

<div class="code-sm">

```python
score("CRANE", "CRATE")
# ['green', 'green', 'green',
#  'gray', 'green']
```

</div>

<span class="muted">Same inputs, same answer, every time.</span>

<!-- col -->

### Memory: an object

<div class="code-sm">

```python
game = Wordle("CRATE")
game.guess("CRANE")
game.guesses_left()      # 5
game.won()               # False
game.guess("CRATE")
game.won()               # True
game.guess("SLATE")      # ValueError
```

</div>

<span class="muted">Each call depends on the calls before it.</span>

</div>

<!-- notes -->
PARKED HERE FROM WEEK 7 for the Bowling Kata debrief: in week 7 the Wordle class was given, and the tests only drove score(). Show this after the kata, as the callback: in both Wordle and bowling, the tests decided how many classes we needed. Move it wherever the debrief lands.
TDD pushes the design, not just the correctness. Look at what the tests needed.
score() only needs its two arguments. Nothing to remember between calls: a plain function is the honest design. Wrapping it in a class adds nothing.
The game tests are different: guesses_left() depends on how many guesses came before; won() depends on whether one of them was right; a guess after winning must fail. That's memory between calls. In the functions style, that memory has to be passed around (the six-values smell from Breakout). As an object, it lives in self: self.answer, self.guesses.
Wordle.guess() calls score() inside. Function and object, side by side, each doing what it's suited for. That's the same conclusion as last week's Breakout refactor, reached from the tests this time.
Live: write the game tests (6 guesses to start; a guess uses one up; guessing the answer wins; six misses end it; pytest.raises(ValueError) after the game is over; 5 letters only), then let them drive out the class. Then: uv run 01_wordle/wordle.py, and play a round on the projector.
pytest.raises(ValueError) as a with block: the test passes only if the code inside raises that exception. Errors are behavior too (week 4).
