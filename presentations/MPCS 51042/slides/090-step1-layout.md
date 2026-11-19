# Step 1: The Layout

<div class="code-sm">

```python
PANES = ["Now Playing", "Popular", "Top Rated", "Search"]

class MovieApp(App):
    CSS = """
    Screen { layout: grid; grid-size: 2 2; }
    .pane { border: round $primary; }
    """

    def compose(self) -> ComposeResult:
        yield Header()
        for title in PANES:
            pane = Vertical(Static("coming soon"), classes="pane")
            pane.border_title = title
            yield pane
        yield Footer()
```

</div>

<span class="muted">In <code>02_movie_client/app.py</code>. Run it: <code>uv run 02_movie_client/app.py</code></span>

<!-- notes -->
Live, students code along in 02_movie_client/app.py (the starter has the imports). Finished version: ~/mpcs/2026/lectures/instructor/week7/movie_client/app_layout.py.
Build it up, running after each step so they see it change:
1. class MovieApp(App) with compose() yielding just Header() and Footer(), plus MovieApp().run() at the bottom. It runs: an empty app with a title bar.
2. The loop: four Vertical panes, each with Static("coming soon") inside. They stack top to bottom.
3. The CSS: layout: grid; grid-size: 2 2. Now it's a 2×2 grid.
4. border_title and the .pane border. Now it looks like the target, just empty.
Talking points: MovieApp IS AN App: Textual's App does all the work of running a terminal app, and we only write the parts that are different (inheritance, week 8). compose() is a generator (week 4's yield): Textual asks it for the widgets one at a time. The CSS is a tiny language of its own, like the web's. q quits (add BINDINGS = [("q", "quit", "Quit")] if you want the footer to show it).
