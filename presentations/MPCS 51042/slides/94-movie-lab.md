# Step 3: Make the Tests Pass

<div class="code-sm">

```python
movie = Movie.from_json(arrival)
movie.title           # 'Arrival'
movie.year            # 2016
str(movie)            # 'Arrival (2016) ★ 7.6'

search("Arrival")     # [Movie(...), Movie(...), ...]
```

</div>

1. **Unzip** <code>week7_part2.zip</code> into your week7 folder
2. **Make the tests pass,** one at a time, as simply as you can
3. **Hand in:** a photo of your diagram, with your code

<span class="muted">Tests use the saved <code>arrival.json</code>, never the network.</span>

<!-- notes -->
Framing: the Search pane, minus the screen. The diagrams are done (previous slides); now the code.
1. MAKE THE TESTS PASS: all eight tests in test_movie.py are written. Students write only movie.py, one test at a time (uv run pytest 02_movie_client -x stops at the first red), with the simplest code that passes. Don't change the tests. If a pair's diagram has more classes than the tests ask for, that's fine: note it on the diagram. Don't settle who's right tonight; week 8's Bowling Kata comes back to it.
2. HAND IN, at the end of class: take a photo of the diagram, save it in 02_movie_client/ as design.jpg (or .png), zip the 02_movie_client folder as {CNetID}_movie_client.zip, and upload it to the same Google Drive folder as week 5's tournament bots (link in the README).
Pairs, in lectures/week7/02_movie_client/. Solution: ~/mpcs/2026/lectures/instructor/week7/movie_client/. The tests come in this order:
1. Movie.from_json(data): title, then year from release_date ("2016-11-10" becomes 2016), then rating.
2. The edge case: release_date "" (unreleased) or missing altogether means year is None.
3. __str__: 'Arrival (2016) ★ 7.6', and "(unreleased)" when year is None.
4. parse_results(search_arrival) returns a list of Movie, and an empty search gives []. search(query) and fetch_json(query) are given: the network stays in one small function at the edge, like Wordle's game loop in wordle.py, so the tests never need it.
"Simplest" is the point: students who start a TMDBClient class or a SearchResults class before a test asks for one are building things nobody asked for. Point them back at the next red test.
Done early: a @classmethod constructor is already what from_json is; ask why it's a classmethod (it makes a Movie, so it can't need one first). Add __repr__. Sort search results by rating.
