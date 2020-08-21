Preparation System
===

Preparation system runs once and only once at initial loading of level data, and is responsible for preparing the level for gameplay.

Preparation system is used to:
* Set up or modify immutable data that are to be used throughout gameplay.
* Calculate spawn order of each entity and order entities into spawn queue.
* Nodes are then optimized with known immutable data to improve performance.

Preparation system has three subsystems: preprocessing system, spawn ordering system, and optimization system.


Preprocessing System
---

Preprocessing system handles preprocessing of each entity.

System loops through all entities, sequentially, in callback order.\
For each entity, **preprocess** is called.


Spawn Ordering System
---

Spawn ordering system handles calculating spawn order of each entity, then order entities into spawn queue.

System loops through all entities, sequentially, in callback order.\
For each entity, **spawnOrder** is called and return value is used as spawn order.

System orders all entities into spawn queue based on entities' spawn orders from lowest to highest. If two entities have the same spawn orders, they will preserve the order in ``level.json``.


Optimization System
---

Optimization system handles optimizing nodes based on known immutable data and node logic to improve performance.

In each cycle of optimization loop, all nodes will be examined to determine whether it can be optimized.\
If any of them is optimized, repeat cycle.


#### Examples of nodes that can be optimized


1) Mathematical node functions with all arguments being value nodes

Mathematical node functions have no side effects, and when all arguments are known value nodes then the result can be precomputed.
```
Add(1 2 3)
```
Will be optimized into:
```
6
```


2) Control flow node functions with some arguments being value nodes

Depending on the logic of control flow node functions, some conditional branching can be simplified or trimmed.
```
And(
    1
    2
    DynamicArgument1
    DynamicArgument2
    0
    DynamicArgument3
    DynamicArgument4
)
```
Will be optimized into:
```
And(
    DynamicArgument1
    DynamicArgument2
    0
)
```


3) Memory operation node functions with immutable data access

Access to immutable data can be precomputed.
```
Get(LevelData *GraphicsQuality)
```
Will be optimized into a value node of graphics quality.


#### Optimization system cannot create new nodes

Optimization system can only modify existing nodes, but cannot create new nodes.

For example, the following node cannot be optimized:
```
Add(1 2 DynamicArgument)
```
To optimize it, it would require creating a new value node, which is prohibited.

Instead, write the code as:
```
Add(Add(1 2) DynamicArgument)
```
And it will be optimized into:
```
Add(3 DynamicArgument)
```