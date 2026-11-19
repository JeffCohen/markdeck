# The @ Syntax

<div class="code-sm">

```python
import time
from functools import wraps

def timed(func):
    @wraps(func)                            # keep func's name and docstring
    def wrapper(*args, **kwargs):           # any arguments at all
        start = time.perf_counter()
        result = func(*args, **kwargs)
        print(f"{func.__name__}: {time.perf_counter() - start:.3f}s")
        return result
    return wrapper

@timed                                      # = timed(slow_square)
def slow_square(n):
    time.sleep(0.2)
    return n * n
```

</div>

<!-- notes -->
Notebook: 05_decorators.ipynb, sections 3 to 5.
@timed above a def means exactly: define the function, then slow_square = timed(slow_square). Nothing more.
*args, **kwargs: wrapper accepts any arguments and passes them all along, so timed works on any function, whatever it takes.
@wraps(func) copies the name and docstring onto wrapper. Without it, slow_square.__name__ would say "wrapper", and help() would show nothing: confusing in errors. It's a decorator too (one that takes an argument).
Decorators they now know: @classmethod (tonight), @functools.cache (next slide), @pytest.fixture (tests), @wraps.
The notebook's @count_calls exercise is a nice one to do together: count fib's calls (21891 for fib(20)), then stack @cache under it (39).
