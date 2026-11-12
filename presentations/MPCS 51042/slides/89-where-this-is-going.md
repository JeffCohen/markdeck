# The Target

<img src="images/tmdb-tui.png" class="fill-below" style="object-fit:contain" alt="A terminal app with four panes: Now Playing, Popular, and Top Rated lists of movies, and a Search pane showing results for Arrival, each a table of title, year, and rating." />

<!-- notes -->
Start the movie section here, with the finished app: this is what we're building. Four panes: Now Playing, Popular, Top Rated, and Search, each a table of movies from themoviedb.org.
We'll build it in steps, tonight and next week:
1. The layout: four empty panes (live, next-but-one slide).
2. Plan the Search pane: a class diagram, before any code.
3. The Search pane's logic: Movie and parse_results(), with the tests given.
4. If there's time: wire search into the layout, so typing a title fills the table.
The other three panes come in week 8.
Optional live demo of the finished app: cd ~/mpcs/2026/lectures/instructor/week7/tmdb_tui, export TMDB_API_KEY=..., uv run app.py. This slide is enough on its own.
