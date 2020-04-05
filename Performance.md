Performance
===

Performance related topics.


Reduce Code in Non-Parallel Callbacks
---

With modern mobile CPU having more than one core, putting heavy duty code in parallel callbacks will allow them to be executed at the same time by multiple CPU cores.

Most commonly, reduce **updateSequential** code to only that needs to write to shared memory blocks (such as Level Memory), and rest of the code (such as rendering, minimum 12 nodes for one **Draw** call) should be done in **updateParallel** for best performance.


Reduce Node Count
---

Sonolus has a sizable overhead when executing a node, even if it's a value note.\
Thus the best practice is to reduce node count as much as you can when writing scripts.