# Decorating the Explorer

<div class="code-sm">

```python
tmdb.fetch = timed(tmdb.fetch)          # watch every API call

@cache                                  # from functools: remember results
def details(kind, tmdb_id):
    return tmdb.fetch(f"{kind}/{tmdb_id}", {"append_to_response": "credits"})
```

</div>

```console
fetch('movie/329865', {...}): 0.214s      ← open Arrival
fetch('movie/329865', {...}): 0.198s      ← open it again: fetched again!
                                          ← with @cache: no second fetch
```

<span class="muted">Why not <code>@cache</code> on <code>fetch</code> itself? Its <code>params</code> is a dict, and a dict can't be a cache key.</span>

<!-- notes -->
The icing on the lab. Notebook: 05_decorators.ipynb, section 7 (it runs offline; with TMDB_API_KEY you see real network times like the slide's).
Step 1: wrap tmdb.fetch with @timed (assigning tmdb.fetch = timed(tmdb.fetch) is the same as @timed on its def). Open Arrival's details twice: two fetches. The app asks TMDB every time you open a popup.
Step 2: a details(kind, tmdb_id) function with @functools.cache. Now the second open comes from memory: details.cache_info() shows a hit.
Why not cache fetch directly? cache stores results in a dictionary keyed by the arguments. fetch's params argument is a dict, and dicts can't be dictionary keys: they're mutable, so they're unhashable (TypeError: unhashable type: 'dict'). details takes plain, hashable values. Worth trying live to see the error.
In the refactored Explorer (instructor folder), DetailScreen calls details(), and catalog.py has both decorators.
Callback: decorators change what a function does from the outside, without touching its code. Same spirit as refactoring: add behavior in one place.
