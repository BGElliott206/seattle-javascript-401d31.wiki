
# Asyncronous Programming

In syncronous programming, a function is called and only after it is completed, can it move on to the next task.  This is not always the most efficient.  

In the following diagram, the thick lines represent time the program spends
running normally, and the thin lines represent time spent waiting for the network. In the synchronous model, the time taken by the network is part of the timeline for a given thread of control. In the asynchronous model, starting a network action conceptually causes a split in the timeline. The program that initiated the action continues running, and the action happens alongside it, notifying the program when it is finished.

![Asycrounous vs. Syncronous](https://eloquentjavascript.net/img/control-io.svg)
