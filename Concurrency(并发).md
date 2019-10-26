
# Concurrency

并发性是系统的一种属性，表示可以同时执行多个活动。一个程序可以拥有多个独立的活动，每个活动都以自己的速度执行，并且活动之间可以存在某种交互。活动的执行可以发生在不同的环境中，如：单核处理器(single-core processors)、多核处理器(muti-core processors)、多处理器(mutil-processors)甚至在分布式系统(distributed system)的多台设备上。
并发是一种将程序分解成小片段独立执行的程序设计方法。

# Concurrency vs Parallelism

并发与并行两个术语有时非常让人困惑。在一些文献里他们都意味着同时执行。我们先来看下google的大神rob pike对这两个术语的解释：
`Concurrency is dealing lots of things at once.`
`Parallelism is doing lots of things at once.`
`Not the same, but related, One is about structure and one is about execution.Concurrency provide a way to structure a solution to solve a problem that may(but not necessarily) be parallelizable. Concurrency is not parallelism, although it enables parallelism. If you have one processor, your program can still be concurrent but it cannot be parallel. On the other hand, a well-written concurrent program might run run efficiently in parallel on a multiprocessor.`



