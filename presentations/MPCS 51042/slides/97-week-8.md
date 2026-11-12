---
part: Week 8
---
# Week 8

* Lab: the Bowling Kata
* Inheritance
* Inheritance vs. composition
* Class vs. instance attributes and methods
* Duck typing: if it has the methods, it fits
* Quiz 7

<!-- notes -->
OO capstone week.
The Function or Object? slide (right after this one) is parked from week 7: in week 7 the Wordle class was given and the tests drove only score(). Use it in the Bowling Kata debrief.
Bowling Kata (Bob Martin): with OO in hand, students are tempted to design Frame and Roll classes up front. TDD (from week 7) drives it down to one small class with a list of rolls. Same lesson as Axelrod's Copycat in week 5: simple wins.
Inheritance, class vs. instance attributes, and duck typing moved here from week 6. Week 6's Breakout classes are ready examples: a Sprite base class for Ball and Paddle; Ball.SIZE vs. self.speed; anything with draw(screen) can be drawn. Duck typing also calls back to week 5's tournament (it never checked a bot's class).
Not carried over from the old plan: abstract base classes, the Python data model / protocols, and last year's streaming-platform lab (lectures/week7, labs/lab7). Pull ABCs back in if there's room.
Small-int cache / interning demo parked: ~/mpcs/2026/lectures/later/small_int_cache.py (pulled from week 2).
Quiz 7 covers week 7: TDD, fixtures, TMDB.
