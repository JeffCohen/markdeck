# The Mutable Default

<div class="cols">

<div class="code-sm">

```python
def start_list(first, items=[]):
    items.append(first)
    return items

groceries = start_list("eggs")
chores = start_list("laundry")

print(chores)
print(groceries)
```

</div>

<!-- col -->

<div class="code-sm">

```python
def start_list(first, items=None):
    if items is None:
        items = []
    items.append(first)
    return items
```

</div>

</div>

<span class="muted">A default is evaluated <b>once</b>, when the <code>def</code> runs.</span>

<!-- notes -->
Notebook: 02_mutable_defaults.ipynb. Predict first: what are chores and groceries? Nearly everyone says ['laundry'] and ['eggs'].
Answer: both are ['eggs', 'laundry']. Nobody wants eggs on the chore list, and groceries changed too: groceries is chores is True. One list, two names (week 2).
Left: the default [] is created once, when the def statement runs, and saved on the function: start_list.__defaults__ is ([],) before any call, and (['eggs', 'laundry'],) after these two. Each call's items is a fresh local name, but it points at that one saved list, so append changes the saved list.
With an immutable default (0, "", None, a tuple) that's harmless, since nothing can change it. With a list or dict, every call shares and changes the one object.
Right: the fix. None as a placeholder, and make the new list inside the function, which runs every call. "if items is None", not "if not items": an empty list passed in on purpose should still be used.
Same bug in a class: def __init__(self, name, members=[]) makes every Team share one members list (week 8's mutable class attribute, by a different door).
A favorite of interviewers and linters: most linters flag a mutable default.
Students' turn: fix log(message, history=[]).
