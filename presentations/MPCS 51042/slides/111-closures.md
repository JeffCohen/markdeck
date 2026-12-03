# Closures

<div class="code-sm">

```python
def make_greeting():
    name = "Ada"
    greet = lambda: f"Hi, {name}"
    name = "Grace"
    return greet

g = make_greeting()
print(g())
```

</div>

<!-- notes -->
Notebook: 01_closures.ipynb, section 2. Predict first: 'Hi, Ada' or 'Hi, Grace'? Or an error, since make_greeting has returned?
Callback to week 3's Scope slide: LEGB, where we skipped the E. A function defined inside another function can see the outer function's names: that's the Enclosing level, between Local and Global.
Two surprises. First, name survives: by the time g() runs, make_greeting has returned and its frame is gone, yet greet still has name. A function that carries variables from the scope where it was DEFINED is a closure.
Second, it's Grace, not Ada: greet remembers the variable name, not the value it had when the lambda was made. Making the lambda doesn't run it; name is read when g() is called.
Where it's kept, if anyone asks: g.__closure__[0].cell_contents is 'Grace'.
Week 8 callback: a decorator's wrapper is a closure too. It remembers func from the call to the decorator.
