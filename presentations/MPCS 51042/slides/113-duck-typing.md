# Duck Typing

If it looks like a duck, walks like a duck, and talks like a duck, it's a duck.

<div class="code-sm mt-4">

```python
class SavingsAccount:
    def month_end(self): ...         # adds interest

class Subscription:                  # not an account: no shared parent
    def month_end(self): ...         # charges the fee

for thing in [SavingsAccount(1000), Subscription("Netflix", 15)]:
    thing.month_end()                # all it needs: a month_end method
```

</div>



<!-- notes -->
Notebook: 03_duck_typing.ipynb. "If it walks like a duck and quacks like a duck, it's a duck."
Week 8's polymorphism used inheritance: SavingsAccount and CheckingAccount both inherit month_end from Account. Python doesn't need the shared parent. The loop never checks a type: anything with a month_end method fits.
Python's own built-ins work this way. len(x) just calls x.__len__() (week 5's special methods). for, [], and in work on anything with __getitem__ (the notebook's Playlist). print(..., file=f) works with anything that has .write(): the screen, a file, or an io.StringIO.
Week 6 callback: the Breakout Wall had __len__, so len(game.wall) just worked. Week 8 callback: the Explorer's popup only calls detail_lines(): any object with that method would work.
This is why the isinstance chain was a warning sign: in Python, you rarely need to know what something is.
Students' turn: a Countdown class that works with len() and list(), inheriting from nothing.
