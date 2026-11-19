# Class Methods

<div class="code-sm">

```python
class Account:
    ...
    @classmethod
    def from_line(cls, line):
        owner, amount = line.split(",")
        account = cls(owner)            # cls: the class it was called on
        account.deposit(float(amount))
        return account

Account.from_line("Ada,100")            # Account('Ada', balance=100.00)
SavingsAccount.from_line("Grace,500")   # SavingsAccount('Grace', balance=500.00)
```

</div>

<span class="muted">Called on the class, not an object. Python passes the class in as <code>cls</code>, the way it passes the object in as <code>self</code>.</span>

<!-- notes -->
Notebook: 02_class_attributes_and_methods.ipynb, second half.
@classmethod makes a method you call on the class: Account.from_line(...). Python passes the class in as cls. (The @ is a decorator: the second half of tonight explains what that line actually does.)
The classic use: a second way to build an object, from some other kind of data: a line of a file, a dict, a JSON response.
Why cls(owner) and not Account(owner)? Because then subclasses get it for free: SavingsAccount.from_line makes a SavingsAccount. Hard-code Account and every subclass would get the wrong type back.
Callback: last week's movie code had Movie.from_json(data), declared exactly like this. Now you know what it was.
In the lab: the Explorer has movie_from_json and show_from_json, two functions that differ in two field names. One class method plus two class attributes can replace both.
(@staticmethod also exists: no self, no cls, just a function that lives in the class. You rarely need it.)
Your turn in the notebook: from_dict.
