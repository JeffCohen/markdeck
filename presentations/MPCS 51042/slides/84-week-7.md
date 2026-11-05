---
part: Week 7
---
# Week 7

* Test-driven development, applied
* Test fixtures
* Web data from themoviedb.org (TMDB)
* Lab: a test-driven movie client
* Lessons from Apollo
* Quiz 6

<!-- notes -->
Week 6 covered pytest basics (a safety net for refactoring Breakout) AND, if time allowed, the red-green-refactor cycle with Wordle and split the bill. This week applies it: fixtures, and a test-driven client for a real web API. If week 6 ran out of time before the TDD session, do it here first (04_wordle/ and 05_split_bill/ are in the week 6 folder).
TMDB reuses week 5's requests and uv project. Lab idea: test-drive a Movie class built from TMDB's JSON (title, year, rating, a nicely formatted __repr__/__str__), using a saved JSON response as a fixture so the tests don't hit the network.
TMDB needs a free API key (account signup at themoviedb.org). Decide before class: students sign up, or share one class key. A keyless fallback is TVmaze (TV shows), but its rate limit (20 calls / 10 s per IP) is tight for a whole class at once.
Apollo: work incrementally, modular encapsulation, systems thinking, simulation testing: fits TDD.
Quiz 6 covers week 6: the design of code, what OO is, pytest basics, refactoring, imperative vs. OO.
