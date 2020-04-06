Blocks
===

Blocks are memories nodes can access using **Get** and **Set** function.


Identifier and Size
---

Each block has its own identifier which is used in **Get** and **Set** function to specify which block to access.

Each block has fixed size.

|Identifier|Size|Block|
|---|---|---|
|0|256|Level Memory|
|1|64|Level Data|
|2|1 * length of **level.options**|Level Option|
|3|16|Level Transform|
|4|8|Level Background|
|10|9 * length of **level.entities**|Entity Info Array|
|11|64 * length of **level.entities**|Entity Data Array|
|20|9|Entity Info|
|21|64|Entity Memory|
|22|64|Entity Data|
|23|9|Entity Input|
|100|?|Temporary Data|


Access
---

Blocks have different read and write access during callbacks.

Access table (R = Read Access, W = Write Access):
|Block|shouldSpawn|initialize|updateSequential|can*/activate/terminate|touch|updateParallel|
|---|---|---|---|---|---|---|
|LevelMemory|R|R|RW|RW|R|R|
|LevelData|R|R|R|R|R|R|
|LevelOption|R|R|R|R|R|R|
|LevelTransform|R|R|RW|RW|R|R|
|LevelBackground|R|R|RW|RW|R|R|
|EntityInfoArray|R|R|R|R|R|R|
|EntityDataArray|R|R|R|R|R|R|
|EntityInfo|R|R|R|R|R|R|
|EntityMemory||RW|RW|RW|RW|RW|
|EntityData|R|R|R|R|R|R|
|EntityInput||RW|RW|RW|RW|RW|
|TemporaryData|||||R||


Level Memory
---

Level Memory block is used as generic memory storage.

|Index|Initial Value|Description|
|---|---|---|
|0-255|0|generic memory|


Level Data
---

Level Data block contains level wide information that are updated by Sonolus each frame.

|Index|Initial Value|Description|
|---|---|---|
|0|?|current time, updated each frame|
|1|?|delta time, updated each frame|
|2|?|screen aspect ratio|


Level Option
---

Level Option block contains values of level options.

|Index|Initial Value|Description|
|---|---|---|
|0-?|?|level option value|


Level Transform
---

Level Transform block is a 4x4 transformation matrix that is applied to all **Draw** quads when rendering.

|Index|Initial Value|Description|
|---|---|---|
|0-15|values of 4x4 identity matrix|4x4 transformation matrix|


Level Background
---

Level Background block contains quad coordinates of background.

Block value is initialized so that background fits to screen height while keeping its aspect ratio.

|Index|Initial Value|Description|
|---|---|---|
|0-15|?|background quad coordinates|


Entity Info Array
---

Entity Info Array block contains state information of entities.

See Entity Info block below for layout within each entity.

|Index|Initial Value|Description|
|---|---|---|
|0-8|?|state information of first entity|
|9-17|?|state information of second entity|
|...|?|etc|


Entity Data Array
---

Entity Data Array block contains data of entities.

See Entity Data block below for layout within each entity.

|Index|Initial Value|Description|
|---|---|---|
|0-63|?|data of first entity|
|64-127|?|data of second entity|
|...|?|etc|


Entity Info
---

Entity Info block contains state information of the entity.

Entity Info block is the same as accessing Entity Info Array block at [entity index * 9]

|Index|Initial Value|Description|
|---|---|---|
|0|?|index of the entity in **level.entities**|
|1|?|archetype of the entity|
|2|0|state of the entity: 0 = Waiting, 1 = Spawned, 2 = Despawned|
|3|0|input state of the entity: 0 = Waiting, 1 = Activated, 2 = Terminated|
|4|0|touch identifier of the associated input of the entity|
|5|0|index of the activation method of the entity in **level.archetype.input.activations**|
|6|0|activation time|
|7|0|index of the termination method of the entity in **level.archetype.input.terminations**|
|8|0|termination time|


Entity Memory
---

Entity Memory block is used as generic memory storage.

In the case of entity spawned by **Spawn** function, data provided by function call arguments will be injected at index 0.

|Index|Initial Value|Description|
|---|---|---|
|0-63|0|generic memory|


Entity Data
---

Entity Data block is used as generic data storage.

It is initially set to all 0, then **archetype.data** will be injected, and finally **entity.data** will be injected.\
In the case of entity spawned by **Spawn** function, it does not have any data and cannot access this block.

Entity Info block is the same as accessing Entity Data Array block at [entity index * 64]

|Index|Initial Value|Description|
|---|---|---|
|0-63|see above|generic data|


Entity Input
---

Entity Input block is used to give parameters to Input system.

When an entity is despawned, value of index 0 will be taken as the final judgement of the entity and be processed by Scoring system.

|Index|Initial Value|Description|
|---|---|---|
|0|0|judgement of the entity: 0 = Miss, 1 = Perfect, 2 = Great, 3 = Good|
|1|0|required touch type: 0 = any touch, 1 = unoccupied touch, touch identifier = only that touch|
|2|0|hit area, minimum value of touch x|
|3|0|hit area, maximum value of touch x|
|4|0|hit area, minimum value of touch y|
|5|0|hit area, maximum value of touch y|
|6|0|flick speed, minimum value of touch vr|
|7|0|flick angle, minimum value of touch vw|
|8|0|flick angle, minimum value of touch vw|


Temporary Data
---

Temporary Data block is used to give extra information during callbacks.

During **touch**:
|Index|Initial Value|Description|
|---|---|---|
|0|0|touch identifier|
|1|0|touch occupied: 1 = Yes, 0 = No|
|2|0|touch phase: 1 = Began, 2 = Stationary, 3 = Moved, 4 = Ended|
|3|0|touch x|
|4|0|touch y|
|5|0|touch vr|
|6|0|touch vw|