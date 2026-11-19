# Web Data: TMDB

<div class="code-sm">

```python
response = requests.get(
    "https://api.themoviedb.org/3/search/movie",
    params={"query": "Arrival", "api_key": API_KEY},
)
response.json()["results"][0]
```

```json
{
  "id": 329865,
  "title": "Arrival",
  "release_date": "2016-11-10",
  "vote_average": 7.638,
  "overview": "Taking place after alien crafts land around the world, ..."
}
```

</div>

<span class="muted">Trimmed: the real response has more fields, and a list of results.</span>

<!-- notes -->
themoviedb.org: a free, community-built movie database with a JSON API. Same requests and params as week 5's weather and earthquakes.
It needs an API key: sign up at themoviedb.org, then Settings > API. Decide before class whether students get their own or you share one class key. Keep keys out of code you commit: read it from an environment variable (os.environ["TMDB_API_KEY"]).
search/movie returns {"page": 1, "results": [...], ...}; each result looks like the one shown (trimmed). The id is what you'd use for details: /3/movie/329865.
Values like vote_average change over time, which is exactly why the tests use a saved copy (arrival.json), not the live API.
Run it once live to show it works, save the response with json.dump, and from then on the tests use the file.
Fallback if keys are a problem: TVmaze (api.tvmaze.com/search/shows?q=...) needs no key, but its rate limit is tight for a whole class at once. With a saved JSON file, the lab works offline either way.
