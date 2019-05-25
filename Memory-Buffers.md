[Home](./)
<hr>

A memory (or replay) buffer is something that allows experience replay. This buffer is able to save experiences in the form of memory, which would then be able to be used for replay. This allows different algorithms to learn form earlier experiences rather than just the single experience that is offered at the moment. 

Memory buffers available:

|  Name | API | Tutorial | Description | 
|-------|-----|----------|-------------|
| [SimpleReplayBuffer](https://github.com/sankhaMukherjee/RLalgos/blob/d387efcc7d5034bf28fe61d159bb62b0ee1d9037/src/lib/utils/ReplayBuffer.py#L5) | [API](https://sankhamukherjee.github.io/RLalgos/lib.utils.html#lib.utils.ReplayBuffer.SimpleReplayBuffer) | [Tutorial](https://github.com/sankhaMukherjee/RLalgos/blob/master/notebooks/Memory_Buffers.ipynb) | A very simple memory buffer for basic RL use. |
