# Warning Signs

| Warning sign | Remedy |
|---|---|
| Code repetition | DRY principle: Don't Repeat Yourself |
| Checking for type | Polymorphism |
| Literal strings or numbers, again and again | Constants |
| One piece doing multiple jobs | Single Responsibility |

<span class="muted">The industry calls these *code smells*. They're not bugs: the code works. They're where the next change will hurt.</span>

<!-- notes -->
Right after the Explorer demo, right before the lab: what to look for in its code. Every remedy is something from the last hour.
A warning sign isn't a bug: the code works. It's a sign the design will make the next change harder than it needs to be. (The industry term is "code smell"; you'll see it in books and code reviews.) Each one has a well-known remedy.
Code repetition -> DRY: Don't Repeat Yourself (from The Pragmatic Programmer). Two blocks that differ in a word or two: the real idea is the part they share, and the differences become parameters, a base class, or a loop. Fix a bug in one copy and the other keeps it.
Checking for type -> polymorphism: if isinstance(x, Movie) ... elif ..., or if kind == "movie". Every new type means finding and editing every one of these. Let each object answer for itself instead: the Overriding and Polymorphism slide.
Literal values -> constants: "Title", "Year", "Rating" typed five times, or a fee of 25 buried in a method. Give it a name, defined once: a module-level constant (by convention in UPPER_CASE, like MAX_GUESSES in Wordle) or a class attribute (the Class Attributes slide). Change it in one place.
Multiple jobs -> Single Responsibility: one function or class that fetches data, parses it, AND formats it for the screen. Each piece should have one reason to change. Week 6's "one job each" trait, and week 7's Wordle split: Game has the rules, wordle.py has the screen.
Callbacks: week 6's six values passed everywhere in Breakout (repetition that wanted an object); the lab question "how many places did you change?"
Now the lab: the app they just saw is full of these. Find them, and fix them without changing what the app does.
