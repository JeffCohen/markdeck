---
part: Week 7
---
# Week 7

* Test first: red, green, refactor
* Wordle, test first

BREAK

* Modeling a domain: three class diagrams
* Test fixtures and web data from TMDB
* Building a movie app, one step at a time
* Lessons from Apollo
* Quiz 6 (on paper)

<!-- notes -->
Theme: tests first, then design first. Hour 1 is test-first mechanics: red, green, refactor on Wordle's Game.guess(), with the design given. After the break, design first: class diagrams from a description, then a lab where the tests are given and the job is the simplest code that passes them.
Hour 1 is week 6's test-first session, which we didn't reach: Red, Green, Refactor, then Wordle live in 01_wordle/. Split the bill, the other test-first exercise, is now Homework 7 (hw/week7/): students practice test-first in tonight's movie lab instead.
After the break: modeling three domains (aviation, chess, a stock ticker) with last week's UML: nouns, verbs, has a, is a. Groups present, then one possible design for each.
Then fixtures: shared test data, here a saved TMDB response, so the movie-client tests run offline. TMDB needs a free API key (decide: students sign up, or share one class key). The lab works offline from the saved JSON either way.
Apollo: designing for failure and testing in simulation, as a close.
Quiz 6, on paper, covers week 6: pytest basics, refactoring, classes and instances, encapsulation, UML. 10 minutes.
If time runs short: the movie lab carries into week 8 as warm-up; Apollo can be five minutes.
