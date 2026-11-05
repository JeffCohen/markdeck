---
part: Week 6
---
# Week 6

* Tests as a safety net: `pytest` basics
* The design of code
* Refactoring Breakout: one long loop to small functions

BREAK

* What is object-oriented programming?
* Redesigning Breakout with classes
* Imperative vs. OO: comparing the designs
* Lab: add a feature to both designs
* TDD: Red, Green, Refactor
* Quiz 5

<!-- notes -->
Theme for the rest of the course: the design of code. Good design = code that's easy to change: small pieces, honest names, one job each, testable.
Breakout (03_breakout.py from week 5) carries the evening: the same game in three designs, with the behavior never changing.
Tests tonight are a safety net only: pin down what the code does now, then refactor and prove nothing changed. Writing tests FIRST (red, green, refactor) is TDD: the second session tonight.
Refactor 1: each numbered comment in main() becomes a function. The punchline: they all need the same six values passed in and out (paddle, ball, speed, bricks, lives, score). That shared state is the smell that motivates classes.
Refactor 2: Ball, Paddle, Wall, Game. Each owns its state and the code that changes it.
Lab: add one feature (two-hit bricks, speed-up every 10 bricks, or a second ball) to BOTH versions, then compare which was easier and why.
Second session (if the first hour runs short): test-driven development. Red, green, refactor; then Wordle live (a score() function, then a Wordle class, because the game needs memory); then split the bill as practice. Starters: 04_wordle/, 05_split_bill/.
Moved to week 8: inheritance, class vs. instance attributes, duck typing.
Quiz 5 covers week 5: uv, requests, classes and objects, special methods.
