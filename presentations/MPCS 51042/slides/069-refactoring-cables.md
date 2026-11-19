---
label: Refactoring, Without Code
---
<img src="images/cable-before-after.jpg" alt="A server rack before and after its cables were reorganized: every cable still connects the same two ports" class="fill" style="object-fit:contain" />

<!-- notes -->
A real refactor, outside software. Left: a network rack before; right: the same rack after the cables were reorganized. Every cable still connects the same two ports, so the network behaves exactly as before. Nothing a user could notice has changed.
Why do it, then? Try tracing one cable on the left, to replace it or find a fault: hopeless. On the right: seconds. The rearrangement pays off the NEXT time something has to change. Same argument as The Design of Code.
"Spaghetti code" is the name for the left side, in software.
And the safety net: a technician tests every connection before and after the rearrangement, to prove nothing broke. That's what our tests do for Breakout.
Photo: cable-masters.com (saved from their site for class use).
