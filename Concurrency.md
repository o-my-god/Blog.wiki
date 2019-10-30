
#  _Concurrency_

并发性是系统的一个属性，它表示可以同时执行多个活动。一个程序有几个独立的活动，每

个活动都以自己的速度执行。此外，这些活动可能在它们之间执行某种交互。活动的并发执

行可以发生在不同的环境中，比如单核处理器(single-core processors)、

多核处理器(muti-core processors)、多处理器(mutil-processors)

甚至可以作为分布式系统(distributed system)的一部分出现在多台机器上。然而，它们都

面临相同的底层挑战: 提供通过协调(coordination)和同步(synchronization)控制不同执

行流的机制，同时确保一致性。

> 并发是一种将一个程序分解成小片段独立执行的程序设计方法。


# _Actual Parallelism Vs Feel of Parallelism_
IT行业的技术词汇有时非常混乱，并发性和并行性就是其中之一。许多开发人员认为“并发性和

并行性意味着同时执行”，这只正确了一半，他们有一个很大的区别:并发给您一种

并行的感觉(Feel of parallelism)，而并行的名称意味着实际的并行(Actual Parallelism)。

**并发性(Feel of parallelism)** 意味着在同一个cpu core上执行多个任务，cpu core在任务之间切换上

下文并为它们提供服务。你也可以称它为时间分割/重叠时间段(time slicing/overlapping time period)，

因为你的单核只是把一些时间花在一个任务上，然后把一些时间花在另一个任务上。

**并行性(Actual Parallelism)** 意味着您可以在多个核心上并行执行多个任务。


![](https://1.bp.blogspot.com/-TKQSNUbkqNs/W_UCljTAeSI/AAAAAAAAI3Y/FK_seKThNSghF1eNh0wkb7fwTcPyxanyQCLcBGAs/s1600/1.jpg)

# _Why a Feel of Parallelism and Why Not Actual?_

为了实现实际的并行性，我们需要专用的内核、独立的内存等等。

我们需要更多的资源，资源的共享使我们无法正在的并行。

# _Concurrency Is About Design, Parallelism Is About Hardware_

为了获得并发性， 我们需要将应用程序分解成多个相互独立的执行逻辑。这种分解可以有很

多设计和组合方法。当你说你的应用程序支持并发时，那么你的应用程序一定由多个小的独

立的执行单元组合而成。这些独立的单元可以运行在同一个的cpu core上(Concurrency),

或者运行在多个cpu core上(Parallelism)。所以并发关注于设计重点在逻辑组合，

并行关注执行更多是从硬件角度说明。

最后我们看一下google的大神rob pike对这两个术语的解释：

> Concurrency is **dealing** lots of things at once. 

> Parallelism is **doing** lots of things at once.

> Not the same, but related, **One is about structure and one is about execution**.Concurrency 

> provide a way to structure a solution to solve a problem that may(but not necessarily) be parallelizable.

> Concurrency is not parallelism, although it enables parallelism. If you have one processor, your 

> program can still be concurrent but it cannot be parallel. On the other hand, a well-written concurrent 

> program might run efficiently in parallel on a multiprocessor.





一个复杂的问题可以有很多种方式分解为不同的子任务，子任务可以独立执行，任务间相互

协作，这个分解的过程就是并发设计，这些子任务间具有并发性。并发、并行两者不同但相关。

并发设计并不是为了并行，却可以自然而然的转化为可并行。同样拆解任务的过程中也会破坏

并行性。给定要并发执行的两个任务，有几个可能的执行顺序。它们可以按顺序(以任何顺序)执

行，也可以交替执行，甚至可以同时执行。只有同时执行两个不同的任务才能产生真正的并行性。

在调度方面，只有在硬件架构支持并行执行的情况下才能实现并行性，就像多核或多处理器系统那

样。单核计算机也能够并发地执行多个线程，但是它永远不能提供真正的并行性。

# _小结_
* 并发是同一时间应对多件事情的能力，并行是同一时间动手做多件事情的能力。
* 并发重点在组合，并行重点在执行。
* 并发是程序的概念属性，并行是程序的一种运行时状态。
* 并发依赖于程序设计语言与编码方式，并行依赖于运行时环境。
* 并发与并行相关但不同，并发可以自然而然的转换为可并行，同样并发也会破坏并行性。
* 并发各执行体之间是协作的， 并行则不是。

# _参考_
[Concurrency-VS-Parallelism](https://www.codeproject.com/Articles/1267757/Concurrency-VS-Parallelism)

[Concurrency-is-not-Parallelism](http://www.aqee.net/docs/Concurrency-is-not-Parallelism/#slide-9)

[concurrency != parallelism](https://www.cnblogs.com/concurrency/p/3925951.html)

《七周七并发模型》



