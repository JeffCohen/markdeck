# Overriding and Polymorphism

<div class="code-sm">

```python
class CheckingAccount(Account):
    def withdraw(self, amount):                 # overrides Account.withdraw
        if amount > self._balance + 100:
            raise ValueError("over the overdraft limit")
        self._balance -= amount

    def month_end(self):                        # overrides Account.month_end
        if self._balance < 0:
            self._balance -= 25                 # overdraft fee
```

</div>

<div class="cols">

<div class="code-sm">

```python
for a in accounts:
    a.month_end()
```

</div>

<span class="accent">One call. Each object does its own thing.</span>

<!-- col -->

<div class="code-sm">

```python
# warning sign
if isinstance(a, SavingsAccount):
    ...
elif isinstance(a, CheckingAccount):
    ...
```

</div>

</div>

<!-- notes -->
Notebook: 01_inheritance.ipynb, sections 2 and 3.
Overriding: both methods in CheckingAccount replace inherited ones. A subclass defines a method with the same name as one it inherited, and its version wins (lookup finds the child's first). CheckingAccount.withdraw allows an overdraft; month_end charges a fee below zero.
Polymorphism (Greek: many shapes): the same call, account.month_end(), does different things depending on the object. The loop doesn't know or care what kinds of accounts it has. Add a new kind (the notebook's StudentAccount exercise) and the loop doesn't change.
The bottom right is the warning sign: the program checking types and deciding for the object. It works, but every new kind means finding and editing every one of these. When you see isinstance (or type(x) ==) choosing behavior, ask: could the object decide instead?
(isinstance isn't always wrong: checking an argument at the edge of a program is fine. It's choosing BEHAVIOR by type that's the warning sign.)
Your turn in the notebook: StudentAccount, a checking account with a $50 overdraft and no fee, without copying any code.
