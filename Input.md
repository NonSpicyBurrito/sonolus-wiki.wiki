Input
===

Input related topics.


Input Pooling
---

Inputs received from operating system can happen at anytime during a frame and is impossible to be processed immediately. Thus, all inputs are pooled and processed in the next frame.\
When pooling, all events of a single touch will be combined together.

Due to this, when processing inputs it's important to keep in mind a few things:


#### It's possible for a touch to be both started and ended

It's possible that user starts a new touch and releases it within the same frame, if fast enough physically or frame rate drops unexpectedly.


#### Inputs happened in the past

Because they are pooled from last frame.\
When judging user input, it's important to use system timestamp if possible, rather than the current frame time.


#### Use st and t correctly

Touch st is the starting time of the touch reported by system. It will always be an accurate representation of when user started a touch.

Touch t is the time of the touch event reported by system.\
When ended is true, it will always be an accurate representation of when user released a touch.\
Otherwise, touch t is not reliable.\
It's tempting to use touch t to judge when user moves their touch, however the behavior varies between systems. Some system will only report one move event (and thus touch t is not changing), yet touch position continues to change due to inertia or system level processing.


Input Offset
===

There is a unavoidable delay between when user physically touches the screen, and when operating system actually receives it.\
Thus Sonolus offers input offset calibration, and when judging engines should take this offset into account.\
You can obtain input offset from Level Data block.