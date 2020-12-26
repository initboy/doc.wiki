## 目录

## [933.最近的请求次数][933]

``` kotlin
class RecentCounter() {
    //定义一个节点，存入每次请求的时间
    inner class Node(var e: Int, var next: Node?)
    var head: Node? = null
    fun ping(t: Int): Int {
        var count = 0
        val start = t - 3000
        val e = Node(t, head)
        head = e
        var cursor: Node? = head
        while (cursor != null) {//遍历节点统计符合条件的请求数
            if (cursor.e in start..t) {
                count++
            }
            cursor = cursor.next
        }
        return count
    }
}
```

[933]:https://leetcode-cn.com/problems/number-of-recent-calls/