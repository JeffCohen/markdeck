# Your Turn: Split the Bill

<div class="code-sm">

```console
$ uv run 05_split_bill/split_bill.py
Bill total: $100
How many people? 3
Tip percent: 18
Person 1: $39.34
Person 2: $39.33
Person 3: $39.33
```

</div>

Test first, one step at a time: even split · tip · pennies · bad input

<span class="muted">The steps are in <code>05_split_bill/test_split_bill.py</code>. Step 1 starts red.</span>

<!-- notes -->
Practice, if there's time: about 20 minutes, pairs or solo. main() (the keyboard and screen) is given; they test-drive split().
The steps, each with a test to write first: 1. an even split; 2. a tip added before splitting; 3. pennies: split(100, 3) must be [33.34, 33.33, 33.33] and add up to exactly 100.00; 4. pennies plus tip; 5. ValueError for zero people or a negative total.
Step 3 is the interesting one: it's where "divide and round" stops working. The fix: work in whole cents (round(total * 100)), divmod to get the share and the leftover cents, and hand the extra cents to the first people. Callback to week 2: 0.1 + 0.2 != 0.3, so money in floats needs care.
Done early: a Bill class with add(item, price) and split(people, tip). Ask: which parts stay plain functions? (split does: no memory. The list of items is memory, so it goes in the object.)
Solution: ~/mpcs/2026/lectures/instructor/week6/split_bill/.
