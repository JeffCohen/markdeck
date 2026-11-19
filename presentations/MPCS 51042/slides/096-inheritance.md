# Inheritance

<div class="code-sm">

```python
class Account:                          # week 5
    def __init__(self, owner):
        self.owner = owner
        self._balance = 0
    def deposit(self, amount): ...
    def withdraw(self, amount): ...
    def month_end(self):
        pass

class SavingsAccount(Account):          # IS AN Account
    def __init__(self, owner, rate):
        super().__init__(owner)         # let Account set itself up
        self.rate = rate                # then add what's new

    def month_end(self):
        self.deposit(round(self._balance * self.rate / 12, 2))
```

</div>

<span class="muted"><code>grace.deposit(100)</code>: not in grace, not in SavingsAccount... found in Account.</span>

<!-- notes -->
Notebook: 01_inheritance.ipynb, sections 1 and 2. Run it as you talk.
class SavingsAccount(Account) means: start with everything Account has, then add or change things. Account is the parent (base class, superclass); SavingsAccount is the child (subclass).
super().__init__(owner) runs the parent's __init__ on this object, so owner and _balance get set up the way Account always does it. Then the child adds its own attribute, rate. Show what happens without it: ForgetfulSavings in the notebook, AttributeError: no attribute '_balance'.
Where does grace.deposit come from? Same lookup as week 6: the object, then its class, then the parent class, up the chain. SavingsAccount.__mro__ prints that chain: SavingsAccount, Account, object. (Every class inherits from object in the end: that's where __repr__ and friends come from by default.)
UML from week 6: a hollow triangle pointing at the parent. "A savings account IS AN account."
isinstance(grace, Account) is True: a SavingsAccount is an Account, everywhere an Account is expected.
