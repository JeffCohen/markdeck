# Lambdas

<div class="code-sm">

```python
def by_rating(movie):
    return movie.rating

sorted(movies, key=by_rating)

sorted(movies, key=lambda m: m.rating)                 # the same, in place
sorted(movies, key=lambda m: (-m.rating, m.title))      # best first, then A–Z
max(movies, key=lambda m: m.year)
sorted(words, key=str.lower)                            # or any existing function
```

</div>

<span class="muted"><code>lambda arguments: expression</code> · one expression, no name, no statements</span>

<!-- notes -->
Notebook: 04_lambdas.ipynb.
A lambda is a small unnamed function written as an expression. Its job: to be handed to another function, right where it's needed. key= is the classic: sorted calls the key function on each item and sorts by what it returns.
lambda m: m.rating is exactly def by_rating(m): return m.rating, minus the name and the def.
Tuples as keys sort by the first item, then the second: (-m.rating, m.title) is best-rated first, then alphabetical. min and max take key too.
You don't always need one: key=str.lower passes an existing function.
When not to: one expression only (no statements, no loops, no assignments). Don't name one (square = lambda x: x * x is a worse def). If you'd want to test it or reuse it, use def.
Callback to week 4: map and filter take functions too, often a lambda. A comprehension is usually clearer.
In the Explorer: by_rating and by_year are one-line helpers used once each: lambdas waiting to happen.
