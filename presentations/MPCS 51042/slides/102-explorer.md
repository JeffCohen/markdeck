# TMDB Explorer

<img src="images/explorer-detail_movie.png" class="fill-below" style="object-fit:contain" alt="The TMDB Explorer: four panes of movie and TV lists, a search pane with results for Arrival, and a details popup for Arrival (2016) showing its director, runtime, cast, and overview." />

<!-- notes -->
Demo it live: uv run 03_explorer/app.py from the week8 folder. Tab moves between panes; arrow keys pick a title; Enter opens the details popup; Escape closes it. Search for "arrival", then "the office": movies and TV in one table.
Four lists from themoviedb.org: Now Playing, Popular Movies, Top Rated, Popular TV. Search finds both movies and TV. The popup shows director and runtime for a movie, creator and seasons for a show.
It works offline: without TMDB_API_KEY it answers from saved responses (03_explorer/saved/). With the key from the Canvas announcement (export TMDB_API_KEY=...), everything is live.
Then open app.py and models.py on the projector and scroll, without comment yet. Ask: if you had to add a fifth list, how many places would you touch? A third kind of title, documentaries? That's the lab.
(Instructor: the answer key is ~/mpcs/2026/lectures/instructor/week8/WARNING_SIGNS.md; a refactored version is explorer_refactored/ there.)
