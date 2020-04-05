Update Cycle
===

Time period between one frame and the next is one update cycle.\
In each cycle, systems are executed in order, and through callback functions complex behaviors can be programmed.


Spawning System
---

Spawning system handles spawning of new entities.\
Spawning system has two sub systems: one for spawning entities in level data, and another for spawning entities by Spawn function call.


### Entities in Level Data

At the start of level, spawn index will be initialized to 0.

System will call **shouldSpawn** of the entity pointed by spawn index to test whether this entity should spawn or not. The entity passes if its **shouldSpawn** returns a truthy value or does not exist.\
If the entity passes spawn check, it will be spawned, and spawn index will be increased by 1.\
System then repeats the process until an entity fails spawn check, or it reaches end of the entities list.


### Entities by Spawn Function Call

System will simply spawn all entities in the spawn queue of Spawn function call in order.


Initialization System
---

Initialization system handles initialization of newly spawned entities.

System loops through all entities that are spawned in this frame, in parallel.\
For each entity, **initialize** will be called.


Sequential Update System
---

Sequential update system handles updating alive entities sequentially.

System loops through all alive entities, sequentially, in spawn order.\
For each entity, **updateSequential** is called.\
If **updateSequential** returns a truthy value, the entity is put into despawn queue.


Input System
---

Input system handles processing incoming user inputs for alive entities.

System first processes activations.\
System loops through all alive entities with *Waiting* input state, sequentially, in spawn order.\
For each entity, system loops through all of its activation methods, sequentially, in spawn order.\
For each activation method, system tests the corresponding "can" method (eg. **canActivateTap** for **tap** activation). The method passes if its "can" method returns a truthy value or does not exist.\
If the method passes, its activate condition is tested. If passes, the entity's input state is changed to *Activated* and **activate** is called.

System processes terminations similar to above.

Lastly, system loops through all alive entities, in parallel.\
Fr each entity, **touch** is called.


Parallel Update System
---

Parallel update system handles updating alive entities in parallel.

System loops through all alive entities, in parallel.\
For each entity, **updateParallel** is called.\
If **updateParallel** returns a truthy value, the entity is put into despawn queue.


Despawning System
---

Despawning system handles despawning of entities.


Render and Audio Systems
---

Render and audio systems handles all of **Draw** and **Play** function call during the cycle.