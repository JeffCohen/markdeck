# Custom Exceptions

<div class="code-sm">

```python
class BankError(Exception):
    """Anything that goes wrong in the bank."""

class InsufficientFundsError(BankError):
    def __init__(self, balance, amount):
        super().__init__(f"balance is {balance}, tried {amount}")
        self.balance, self.amount = balance, amount

class AccountFrozenError(BankError):
    pass

try:
    account.withdraw(80)
except InsufficientFundsError as e:  # specific first
    print("short by", e.amount - e.balance)
except BankError:                    # catches every kind of BankError
    print("something else went wrong")
```

</div>

<!-- notes -->
Notebook: 04_custom_exceptions.ipynb.
Week 4's raise ValueError("insufficient funds") works, but ValueError is raised for lots of things (int("abc") too). To tell them apart, code ends up checking the message string: fragile.
An exception is just a class. Make your own by inheriting from Exception (or something more specific). Week 8's inheritance and super(), in a new place: InsufficientFundsError calls super().__init__ with the message, then stores extra data the handler can use (e.amount, e.balance).
except uses the isinstance rule: InsufficientFundsError IS A BankError, so except BankError catches every kind. A family under one base class lets callers catch broadly or narrowly.
Order matters: the first matching except wins, so specific ones go first. Put except BankError first and the InsufficientFundsError clause never runs (the notebook demonstrates).
Python's own exceptions are a family too: KeyError and IndexError are both LookupError (KeyError.__mro__). And never write a bare except: it even catches Ctrl-C.
Naming: Exception is the mechanism (what raise and except work with); Error is PEP 8's suffix for exceptions that mean something went wrong. Not every exception is an error: StopIteration ends every for loop, KeyboardInterrupt is Ctrl-C, SystemExit is sys.exit().
