# Is a, or Has a?

<div class="cols">

<div class="code-sm">

```python
class SavingsAccount(Account):
    ...
```

</div>

<span class="accent">A savings account **is an** account: inherit.</span>

<!-- col -->

<div class="code-sm">

```python
class Bank:
    def __init__(self):
        self.accounts = []

    def month_end(self):
        for a in self.accounts:
            a.month_end()
```

</div>

<span class="accent">A bank **has** accounts: hold them.</span>

<span class="muted">Not <code>class Bank(list)</code>: then a bank IS a list, with <code>sort()</code>, <code>clear()</code>, <code>pop()</code>...</span>

</div>

<!-- notes -->
Week 6's two UML arrows, now in code. Inheritance (is a): the hollow triangle. Aggregation or composition (has a): the hollow diamond.
Say it out loud. "A savings account is an account": true, inherit. "A bank is an account": false. "A bank has accounts": true, so the Bank keeps them in an attribute.
The tempting mistake: class Bank(list). It works, and saves a few lines. But now a bank is a list: bank.sort(), bank.clear(), bank.pop(), bank.reverse() and forty more come along, whether a bank should have them or not. And every one of them is a way to break the bank's rules from outside (encapsulation, week 6).
Rule of thumb: when in doubt, prefer has a. It's easier to change: swap the list for a dict tomorrow and nobody outside notices.
In the lab: the Explorer has four pane classes that are nearly identical. Is a NowPlayingPane a different kind of thing from a PopularPane? Or is it the same kind of pane that has a different source of movies?
Notebook: 01_inheritance.ipynb, section 4.
