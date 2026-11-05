# Wordle, Test First

<div class="cols">

<div class="code-sm">

```console
$ uv run 04_wordle/wordle.py
Guess 1: F U Z Z Y   ⬛⬛⬛⬛⬛
Guess 2: C R A N E   🟩🟩🟩⬛🟩
Guess 3: T R A C E   🟨🟩🟩🟨🟩
Guess 4: C R A T E   🟩🟩🟩🟩🟩
You got it in 4!
```

</div>

<!-- col -->

* 🟩 right letter, right spot
* 🟨 in the word, wrong spot
* ⬛ not in the word

<span class="highlight">The tricky one:</span>

<div class="code-sm">

```text
answer  A B I D E
guess   S P E E D
        ⬛⬛🟨⬛🟨
```

</div>

<span class="muted">Only one E is yellow: ABIDE has one E.</span>

</div>

<!-- notes -->
Live-code in 04_wordle/; students code along. The play() and show() functions at the bottom of wordle.py are given: all the input() and print() lives at the edge, so the logic above it is testable. Finished version: ~/mpcs/2026/lectures/instructor/week6/wordle/ (tests numbered in the order to write them).
Order that works live (each one red, then green, then refactor):
1. score("FUZZY", "CRANE") is all gray. Green: return ["gray"] * 5. Yes, really.
2. score("CRANE", "CRATE") has greens. Green: compare position by position.
3. score("TRACE", "CRATE") has yellows. Green: if the letter is in answer, yellow.
4. The surprise: score("SPEED", "ABIDE"). With "if g in answer", BOTH E's come out yellow. Ask the class to predict before running. The fix: count each answer letter once (a list of unmatched answer letters, used up as they're matched). Then EERIE vs THERE pins down that greens claim letters first.
5. Then the game: next slide.
Don't show the tricky example until test 4 is red, if you want the surprise to land. (It's on this slide for students reviewing later.)
