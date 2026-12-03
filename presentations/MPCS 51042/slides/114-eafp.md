# Ask Forgiveness

<div class="cols">

<div class="code-sm">

```python
# Look before you leap
if "kiwi" in prices:
    print(prices["kiwi"])
else:
    print("no kiwi")
```

</div>

<!-- col -->

<div class="code-sm">

```python
# Easier to ask forgiveness
try:
    print(prices["kiwi"])
except KeyError:
    print("no kiwi")
```

</div>

</div>

<!-- notes -->
Notebook: 03_duck_typing.ipynb, section 4.
Two styles for "this might not work". LBYL, look before you leap: check first (if key in dict, if hasattr(obj, "month_end"), if os.path.exists(path)). EAFP, easier to ask forgiveness than permission: just do it, and handle the exception.
Python leans EAFP: it goes with duck typing (try the method, handle the failure, instead of checking the type), it's often shorter, and it can't go stale: with files, the file can disappear between your exists() check and your open().
LBYL is fine when the check is cheap and the failure is common and normal (the dictionary case is honestly a toss-up; dict.get("kiwi") is a third option).
Week 4 callback: exceptions jump back to the nearest try. Next slide: making your own.
