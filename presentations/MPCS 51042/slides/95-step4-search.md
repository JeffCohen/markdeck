# Step 4: Wire Up Search

<div class="code-sm">

```python
from movie import search

    def on_input_submitted(self, event):
        table = self.query_one(DataTable)
        table.clear()
        for movie in search(event.value):
            table.add_row(movie.title, str(movie.year or "—"),
                          f"★ {movie.rating:.1f}")
```

</div>

<span class="muted">If there's time. The other three panes: week 8.</span>

<!-- notes -->
Only if time is left. Live-code it from app_layout.py; the finished version is ~/mpcs/2026/lectures/instructor/week7/movie_client/app_search.py (it has tests: test_app_steps.py).
The changes: the Search pane gets an Input and a DataTable instead of the Static; on_mount() adds the table's columns; on_input_submitted() runs when you press Enter in the Input. Textual finds the method by its name.
The point to make: search() and Movie are the lab's code, unchanged. The screen just asks them for movies, and the network stays at the edge: app.py never touches requests.
Offline: app_search.py's find() uses the saved "Arrival" results when no TMDB_API_KEY is set, so the demo works without a key or a network. With a key: export TMDB_API_KEY=... first.
On a slow network the screen freezes for a moment while search() waits. The finished app (tmdb_tui/) runs it in a background thread: one more thing for week 8.
