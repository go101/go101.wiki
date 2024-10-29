
Many people like blaming Go channels, but [what they described shows they are inexperienced in using Go channels or made unrealistic expectations](https://news.ycombinator.com/item?id=27810459).
They want to use channels to solve any problems, which is absolutely a mistake.
The channel feature in Go is just a bonus feature, it is a good supplementary to the traditional concurrency synchronization techniques.
It solves the synchronization problems in some use cases gracefully and intuitively.

It is ridiculous that some Go haters blame Go for channels are incapable of solving some problems or their incapability of using Go channels.
Channels and mutexes do have some overlapping use cases.
But it is a mistake to use channels for the use cases they are incapable of handling.
Don't overuse channels just because it is fun.

To make good use of channels, you should
1. learn how to use them.
   * https://go101.org/article/channel.html
   * https://go101.org/article/channel-use-cases.html
   * https://go101.org/article/channel-closing.html
1. know when not to use them.
   * https://go101.org/article/concurrent-synchronization-more.html
   * https://go101.org/article/concurrent-atomic-operation.html

If you don't want to understand channels in deep, then just remember two principles:
1. never close a channel which is probably closed already.
1. never close a channel of the close operation might happen at the same time with another close or write operation on the same channel.

And if you find you couldn't use channels to solve a problem, just seek for other solutions.
Hating channels for they are incapable of handling all problems is immaturity.