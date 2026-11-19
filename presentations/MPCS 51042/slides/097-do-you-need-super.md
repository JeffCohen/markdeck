# Do You Need super()?

<div class="code-sm">

```python
class LoudAccount(Account):             # 1. no __init__ of its own
    def deposit(self, amount):          #    Account.__init__ is inherited
        print("Depositing!")            #    and runs automatically
        super().deposit(amount)

class SavingsAccount(Account):          # 2. its own __init__
    def __init__(self, owner, rate):
        super().__init__(owner)         #    you call the parent's: usually first
        self.rate = rate

class ForgetfulSavings(Account):        # 3. its own __init__, no super()
    def __init__(self, owner, rate):
        self.rate = rate                #    Account.__init__ never runs

ForgetfulSavings("Ada", 0.1).deposit(5) # AttributeError: no attribute '_balance'
```

</div>

<!-- notes -->
Notebook: 01_inheritance.ipynb, right after section 1 (ForgetfulSavings and LoudAccount).
The answer to "do subclasses have to call super()?": only if they write their own __init__.
Case 1: a subclass with no __init__ inherits the parent's, the same way it inherits deposit. LoudAccount("Ada") runs Account.__init__ automatically. It also shows super() isn't just for __init__: LoudAccount.deposit adds a print, then calls super().deposit(amount) to do what Account does. That's how you extend a method instead of replacing it.
Case 2: once a subclass defines __init__, its version replaces the parent's completely. Python never calls the parent's __init__ for you. (Java and C++ do call the parent's constructor automatically; Python doesn't.) So you call super().__init__(...) yourself, passing what the parent needs. Usually first: let the parent set up, then add to it.
Case 3: forget it, and nothing complains when the object is created. The error shows up later, far from the cause: the first method that touches an attribute the parent should have set. That's what makes it a nasty bug.
Callback for the lab: the Explorer's DetailScreen.__init__ calls super().__init__() first. Textual's Screen does a lot of setup in its __init__; skip it and the popup breaks in confusing ways.
