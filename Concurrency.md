
# Concurrency

并发性是系统的一种属性，表示可以同时执行多个活动。一个程序可以拥有多个独立的活动，每个活动都以自己的速度执行，并且活动之间可以存在某种交互。活动的执行可以发生在不同的环境中，如：单核处理器(single-core processors)、多核处理器(muti-core processors)、多处理器(mutil-processors)甚至在分布式系统(distributed system)的多台设备上。

**并发是一种将程序分解成小片段独立执行的程序设计方法。**

### Concurrency vs Parallelism

并发与并行两个术语有时非常让人困惑。在一些文献里他们都意味着同时执行。我们先来看下google的大神rob pike对这两个术语的解释：

> Concurrency is **dealing** lots of things at once. 

> Parallelism is **doing** lots of things at once.

> Not the same, but related, One is about structure and one is about execution.Concurrency provide a way to structure a solution to solve a problem that may(but not necessarily) be parallelizable. Concurrency is not parallelism, although it enables parallelism. If you have one processor, your program can still be concurrent but it cannot be parallel. On the other hand, a well-written concurrent program might run run efficiently in parallel on a multiprocessor.

1、并发是一种问题分解和组织方法，重点是组合。他意味着将程序分解为多个任务，通过任务上下文切换交替执行。你可以称它为时间分片(time slicing)/时间重叠(overlapping time period)。

2、并行是一种执行方式，重点是执行。他意味着在不同的cpu core上同时执行不同任务，任务间不需要协作，任务的结果可能相关。

![](https://1.bp.blogspot.com/-TKQSNUbkqNs/W_UCljTAeSI/AAAAAAAAI3Y/FK_seKThNSghF1eNh0wkb7fwTcPyxanyQCLcBGAs/s1600/1.jpg)

一个复杂的问题可以有很多种方式分解为不同的子任务，子任务可以独立执行，任务间相互协作，这个分解的过程就是并发设计，这些子任务间具有并发性。并发、并行两者不同但相关。并发设计并不是为了并行，却可以自然而然的转化为可并行。同样拆解任务的过程中也会破坏并行性。给定要并发执行的两个任务，有几个可能的执行顺序。它们可以按顺序(以任何顺序)执行，也可以交替执行，甚至可以同时执行。只有同时执行两个不同的任务才能产生真正的并行性。在调度方面，只有在硬件架构支持并行执行的情况下才能实现并行性，就像多核或多处理器系统那样。单核计算机也能够并发地执行多个线程，但是它永远不能提供真正的并行性。

### 小结：
* 并发是同时处理一些事情，并行是同时执行一些事情。
* 并发重点在组合，并行重点在执行。
* 并发是程序的概念属性，并行是程序的一种运行时状态。
* 并发依赖于程序设计语言与编码方式，并行依赖于运行时环境。
* 并发与并行相关但不同，并发可以自然而然的转换为可并行，同样并发也会破坏并行性。
* 并发各执行体之间是协作的， 并行则不是。

### 参考：
[Concurrency-VS-Parallelism](https://www.codeproject.com/Articles/1267757/Concurrency-VS-Parallelism)

[Concurrency-is-not-Parallelism](http://www.aqee.net/docs/Concurrency-is-not-Parallelism/#slide-9)

[concurrency != parallelism](https://www.cnblogs.com/concurrency/p/3925951.html)



