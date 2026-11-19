# Wrapping a Function

<div class="code-sm">

```python
def greet(name):
    return f"Hello, {name}"

def shout(func):
    def wrapper(name):
        return func(name).upper() + "!"
    return wrapper                  # a new function that calls the old one

greet = shout(greet)
greet("Ada")                        # 'HELLO, ADA!'
```

</div>

<span class="muted">A function is an object: store it, pass it, return it.</span>

<!-- notes -->
Notebook: 05_decorators.ipynb, sections 1 and 2.
Three facts, all things they've half-seen. A function is an object: say = greet (no parentheses) stores the function itself. You can pass one to a function: key= in sorted. And you can return one from a function.
shout takes a function and returns a new function, wrapper, that calls the old one and changes its result. wrapper is defined inside shout and remembers func after shout returns.
greet = shout(greet) replaces greet with the wrapped version. Same name, extra behavior, and greet's own code never changed. That's a decorator: a function that takes a function and returns a better one.
Next slide: the syntax that makes this one line.
