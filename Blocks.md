Blocks
===

Blocks are memories that can be accessed using **Get** and **Set** function.


Identifier and Size
---

Each block has its own identifier which is used in **Get** and **Set** function to specify which block to access.

Each block has fixed size.

|Identifier|Size|Block|
|---|---|---|
|0|256|Level Memory|
|1|256|Level Data|
|2|1 * length of **level.options**|Level Option|
|3|16|Level Transform|
|4|8|Level Background|
|5|88|Level UI|
|6|6 * length of **level.buckets**|Level Bucket|
|7|12|Level Score|
|8|6|Level Life|
|10|3 * length of **level.entities**|Entity Info Array|
|11|32 * length of **level.entities**|Entity Data Array|
|12|32 * length of **level.entities**|Entity Shared Memory Array|
|20|3|Entity Info|
|21|64|Entity Memory|
|22|32|Entity Data|
|23|3|Entity Input|
|24|32|Entity Shared Memory|
|30|4 * length of **level.archetype**|Archetype Life|
|100|?|Temporary Memory|
|101|?|Temporary Data|


Access
---

Blocks have different read and write access during callbacks.

Access table (R = Read Access, W = Write Access):
|Block|preprocess|spawnOrder|shouldSpawn|initialize|updateSequential|touch|updateParallel|terminate|
|---|---|---|---|---|---|---|---|---|
|Level Memory|RW|RW|R|R|RW|RW|R|R|
|Level Data|RW|RW|R|R|R|R|R|R|
|Level Option|RW|RW|R|R|R|R|R|R|
|Level Transform|RW|RW|R|R|RW|RW|R|R|
|Level Background|RW|RW|R|R|RW|RW|R|R|
|Level UI|RW|RW|R|R|R|R|R|R|
|Level Bucket|RW|RW|R|R|R|R|R|R|
|Level Score|RW|RW|R|R|R|R|R|R|
|Level Life|RW|RW|R|R|R|R|R|R|
|Entity Info Array|R|R|R|R|R|R|R|R|
|Entity Data Array|RW|RW|R|R|R|R|R|R|
|Entity Shared Memory Array|RW|RW|R|R|RW|RW|R|R|
|Entity Info|R|R|R|R|R|R|R|R|
|Entity Memory|RW|RW|RW|RW|RW|RW|RW|RW|
|Entity Data|RW|RW|R|R|R|R|R|R|
|Entity Input|RW|RW|RW|RW|RW|RW|RW|RW|
|Entity Shared Memory|RW|RW|R|R|RW|RW|R|R|
|Archetype Life|RW|RW|R|R|R|R|R|R|
|Temporary Memory||||||RW|||
|Temporary Data||||||R|||

In preparation system:
* Level Transform and Level Background are not yet set up.
* Level Memory, Level Transform, Level Background, and Entity Shared Memory Array while all have RW access, the content will be reset on each level start.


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
|3|?|audio offset|
|4|?|input offset|
|5|?|render scale|
|6|?|anti-aliasing|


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
|0-7|?|background quad coordinates|


Level UI
---

Level UI block contains layout information of gameplay UI elements.

At level start, gameplay UI elements will be configured based on Level UI block values.

|Index|Initial Value|Description|
|---|---|---|
|0-10|0|layout information of menu UI|
|11-21|0|layout information of judgment UI|
|22-32|0|layout information of combo value UI|
|33-43|0|layout information of combo text UI|
|44-54|0|layout information of score bar UI|
|55-65|0|layout information of score value UI|
|66-76|0|layout information of life bar UI|
|77-87|0|layout information of life value UI|

For each UI:

|Index|Initial Value|Description|
|---|---|---|
|UI index + 0|0|anchor x|
|UI index + 1|0|anchor y|
|UI index + 2|0|pivot x|
|UI index + 3|0|pivot y|
|UI index + 4|0|width|
|UI index + 5|0|height|
|UI index + 6|0|rotation|
|UI index + 7|0|alpha|
|UI index + 8|0|horizontal align: -1 = left, 0 = center, 1 = right|
|UI index + 9|0|vertical align: -1 = bottom, 0 = middle, 1 = top|
|UI index + 10|0|background|


Level Bucket
---

Level Bucket block contains information of buckets.

|Index|Initial Value|Description|
|---|---|---|
|0-5|0|information of first bucket|
|6-11|0|information of second bucket|
|...|0|etc|

For each bucket:

|Index|Initial Value|Description|
|---|---|---|
|0|0|minimum Perfect window|
|1|0|maximum Perfect window|
|2|0|minimum Great window|
|3|0|maximum Great window|
|4|0|minimum Good window|
|5|0|maximum Good window|


Level Score
---

Level Score block contains configuration for score system.

|Index|Initial Value|Description|
|---|---|---|
|0|0|Perfect score multiplier|
|1|0|Great score multiplier|
|2|0|Good score multiplier|
|3|0|consecutive Perfect score multiplier|
|4|0|consecutive Perfect score step|
|5|0|consecutive Perfect score cap|
|6|0|consecutive Great score multiplier|
|7|0|consecutive Great score step|
|8|0|consecutive Great score cap|
|9|0|consecutive Good score multiplier|
|10|0|consecutive Good score step|
|11|0|consecutive Good score cap|


Level Life
---

Level Life block contains configuration for life system.

|Index|Initial Value|Description|
|---|---|---|
|0|0|consecutive Perfect life increment|
|1|0|consecutive Perfect life step|
|2|0|consecutive Great life increment|
|3|0|consecutive Great life step|
|4|0|consecutive Good life increment|
|5|0|consecutive Good life step|


Entity Info Array
---

Entity Info Array block contains state information of entities.

See Entity Info block below for layout within each entity.

|Index|Initial Value|Description|
|---|---|---|
|0-2|?|state information of first entity|
|3-5|?|state information of second entity|
|...|?|etc|


Entity Data Array
---

Entity Data Array block contains data of entities.

See Entity Data block below for layout within each entity.

|Index|Initial Value|Description|
|---|---|---|
|0-31|?|data of first entity|
|32-63|?|data of second entity|
|...|?|etc|


Entity Shared Memory Array
---

Entity Shared Memory Array block contains shared memory of entities.

See Entity Shared memory block below for layout within each entity.

|Index|Initial Value|Description|
|---|---|---|
|0-31|?|shared memory of first entity|
|32-63|?|shared memory of second entity|
|...|?|etc|


Entity Info
---

Entity Info block contains state information of the entity.

Entity Info block is the same as accessing Entity Info Array block at [entity index * 3]

|Index|Initial Value|Description|
|---|---|---|
|0|?|index of the entity in **level.entities**|
|1|?|archetype of the entity|
|2|0|state of the entity: 0 = Waiting, 1 = Spawned, 2 = Despawned|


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

Entity Data block is the same as accessing Entity Data Array block at [entity index * 32]

|Index|Initial Value|Description|
|---|---|---|
|0-31|see above|generic data|


Entity Input
---

Entity Input block is used to give parameters to Input system.

When an entity is despawned, value of index 0 will be taken as the final judgment of the entity and be processed by Scoring system.\
Value of index 1 and 2 will be processed by Charting system and included in final judgment charts.

|Index|Initial Value|Description|
|---|---|---|
|0|0|judgment of the entity: 0 = Miss, 1 = Perfect, 2 = Great, 3 = Good|
|1|0|assigned bucket of the entity: 0 = none, 1 = first bucket, etc|
|2|0|bucket value of the entity|


Entity Shared Memory
---

Entity Shared Memory block is used as generic memory storage.

In the case of entity spawned by **Spawn** function, it does not have any shared memory and cannot access this block.

Entity Shared Memory block is the same as accessing Entity Shared Memory Array block at [entity index * 32]

|Index|Initial Value|Description|
|---|---|---|
|0-31|0|generic memory|


Archetype Life
---

Archetype Life block contains configuration of each archetype for life system.

|Index|Initial Value|Description|
|---|---|---|
|0-3|0|configuration of first archetype|
|4-7|0|configuration of second archetype|
|...|0|etc|

For each archetype:

|Index|Initial Value|Description|
|---|---|---|
|0|0|Perfect life increment|
|1|0|Great life increment|
|2|0|Good life increment|
|3|0|Miss life increment|


Temporary Memory
---

Temporary Memory block is used to provide temporary operational memory during callbacks.

During **touch**:
|Index|Initial Value|Description|
|---|---|---|
|0-15|0|generic memory|


Temporary Data
---

Temporary Data block is used to provide extra information during callbacks.

During **touch**:
|Index|Initial Value|Description|
|---|---|---|
|0|?|touch identifier|
|1|?|touch started: 1 = Yes, 0 = No|
|2|?|touch ended: 1 = Yes, 0 = No|
|3|?|touch t: time of touch event reported by operating system|
|4|?|touch st: start time of touch reported by operating system|
|5|?|touch x: x of touch's current position|
|6|?|touch y: y of touch's current position|
|7|?|touch sx: x of touch's starting position|
|8|?|touch sy: y of touch's starting position|
|9|?|touch dx: delta x of touch's position since last frame|
|10|?|touch dy: delta y of touch's position since last frame|
|11|?|touch vx: x of touch's velocity|
|12|?|touch vy: y of touch's velocity|
|13|?|touch vr: r of touch's velocity|
|14|?|touch vw: w of touch's velocity|