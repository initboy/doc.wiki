``` kotlin
package com.abala.async.base

import java.util.concurrent.*

object ExecutorManager {

    const val TYPE_SINGLE = "single"
    const val TYPE_CPU = "cpu"
    const val TYPE_IO = "io"

    fun executor(type: String): ExecutorService? = when (type) {
        TYPE_SINGLE -> singleExecutor
        TYPE_CPU -> cpuExecutor
        TYPE_IO -> ioExecutor
        else -> null
    }

    fun release() {
        singleExecutor?.shutdown()
        cpuExecutor?.shutdown()
        ioExecutor?.shutdown()
    }

    //单线程池
    private var singleExecutor: ExecutorService? = null
        get() {
            if (field == null) {
                field = Executors.newSingleThreadExecutor()
            }
            return field
        }

    //io密集型任务，如频繁读写磁盘
    private var ioExecutor: ExecutorService? = null
        get() {
            if (field == null) {
                val corePoolSize = 4
                val maximumPoolSize = Runtime.getRuntime().availableProcessors() * 2
                val keepAliveTime = 10000L
                val unit: TimeUnit = TimeUnit.MILLISECONDS
                val workQueue: BlockingQueue<Runnable> = ArrayBlockingQueue(20)
                field = ThreadPoolExecutor(
                    corePoolSize,
                    maximumPoolSize,
                    keepAliveTime,
                    unit,
                    workQueue
                )
            }
            return field
        }

    //cpu密集型任务，如频繁的cpu计算
    private var cpuExecutor: ExecutorService? = null
        get() {
            if (field == null) {
                val corePoolSize = 2
                val maximumPoolSize = Runtime.getRuntime().availableProcessors() + 1
                val keepAliveTime = 10000L
                val unit: TimeUnit = TimeUnit.MILLISECONDS
                val workQueue: BlockingQueue<Runnable> = ArrayBlockingQueue(20)
                field = ThreadPoolExecutor(
                    corePoolSize,
                    maximumPoolSize,
                    keepAliveTime,
                    unit,
                    workQueue
                )
            }
            return field
        }
}
```