
# Concurrency

并发性是系统的一种属性，表示可以同时执行多个活动。一个程序可以拥有多个独立的活动，每个活动都以自己的速度执行，并且活动之间可以存在某种交互。活动的执行可以发生在不同的环境中，如：单核处理器(single-core processors)、多核处理器(muti-core processors)、多处理器(mutil-processors)甚至在分布式系统(distributed system)的多台设备上。

**并发是一种将程序分解成小片段独立执行的程序设计方法**

# Concurrency vs Parallelism

并发与并行两个术语有时非常让人困惑。在一些文献里他们都意味着同时执行。我们先来看下google的大神rob pike对这两个术语的解释：

> Concurrency is **dealing** lots of things at once. 同时处理

> Parallelism is **doing** lots of things at once. 同时执行

> Not the same, but related, One is about structure and one is about execution.Concurrency provide a way to structure a solution to solve a problem that may(but not necessarily) be parallelizable. Concurrency is not parallelism, although it enables parallelism. If you have one processor, your program can still be concurrent but it cannot be parallel. On the other hand, a well-written concurrent program might run run efficiently in parallel on a multiprocessor.

1、并发是一种问题分解和组织方法，重点是组合。他意味着将程序分解为多个任务，通过任务上下文切换交替执行。你可以称它为时间分片(time slicing)/时间重叠(overlapping time period)。

2、并行是一种执行方式，重点是执行。他意味着在不同的cpu core上同时执行不同任务，任务间不需要协作，任务的结果可能相关。

一个复杂的问题可以有很多种方式分解为不同的子任务，子任务可以独立执行，任务间相互协作，这个分解的过程就是并发设计，这些子任务间具有并发性。并发、并行两者不同但相关。并发设计并不是为了并行，却可以自然而然的转化为可并行。同样拆解任务的过程中也会破坏并行性。并发更关注软件设计，并行更关注硬件。在单核cpu的机器上是永远无法做到并行的。





