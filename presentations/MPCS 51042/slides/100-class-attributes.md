# Class Attributes

<div class="code-sm">

```python
class Account:
    bank = "First Bank of Python"       # one, shared by every account
    opened = 0

    def __init__(self, owner):
        self.owner = owner              # one per account
        self._balance = 0
        Account.opened += 1

ada, grace = Account("Ada"), Account("Grace")
ada.bank                                # found in the class
Account.opened                          # 2

ada.bank = "Bank of Ada"                # a NEW attribute, on ada only
grace.bank                              # still 'First Bank of Python'
```

</div>

<!-- notes -->
Notebook: 02_class_attributes_and_methods.ipynb.
A class attribute is defined in the class body, outside any method. There's one of it, stored in the class, shared by every object. An instance attribute (self.owner) is one per object.
Lookup is the same rule as methods (week 6): the object first, then its class. That's why ada.bank works even though "bank" isn't in ada.__dict__.
Gotcha 1, on the slide: assigning through an object never changes the class. ada.bank = ... creates a new attribute on ada that hides the class's. That's why the counter says Account.opened += 1. With self.opened += 1, Python reads the class's value, adds one, and stores it on the object: the class's count never moves (the notebook's Oops class).
Gotcha 2, in the notebook: a mutable class attribute (members = [] in the class body) is ONE list shared by every object. Anything each object needs its own copy of goes in __init__.
Good uses: constants (a bank name, a fee, a URL path), and things that really are shared (a counter). In the lab: the Explorer types "Title", "Year", "Rating" five times. Where should that live?
