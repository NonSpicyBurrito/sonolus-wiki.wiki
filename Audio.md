Audio
===

Audio related topics.


Minimum Time Distance
---

When two identical sound clip is played very close to each other in time (such as two notes that are meant to be tapped at the same time), their sound waves constructively interfere and produce a noisy and loud result.\
It is recommended to have a reasonable minimum time distance for each clip when using **Play** function.


Play vs PlayScheduled
---

**Play** function is used for playing effect clips in low latency mode.\
It will play as soon as possible with lowest latency, with no guaranteed in delay consistency.\
It is commonly used for playing a reactionary effect clip (such as tap SFX)

**PlayScheduled** function is used for scheduling and playing effect clips in a precise time in future.\
It will play precisely at the time specified with guaranteed matching timeline as BGM.\
It is commonly used for playing an effect clip at a known future time (such as in auto play mode)

Schedule at least 0.5 seconds in advance to ensure Sonolus has enough time to prepare and schedule it.\
**PlayScheduled** function automatically account for audio offset and level offset, to always sync up with BGM timeline.\
To circumvent this behavior, you can obtain both offsets from their respective blocks and shift time argument accordingly.