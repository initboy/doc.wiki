# 一、简介
> Serializable是一个接口，用来标识当前类可以被 ObjectOutputStream 序列化，以及被 ObjectInputStream 反序列化。  
> 类序列化时，未实现 Serializable 的属性无法被序列化；  
> 反序列化时，类的非可序列化的属性将会调用无参构造函数重新创建，如属性的无参构造函数无法访问，运行时会报错。  
> 一个实现Serializable的类，它的子类也可序列化。
# 二、serialVersionUID
1. serialVersionUID 表示类的版本。如果你修改了此类, 要修改此值。否则以前用老版本的类序列化的类恢复时会报错: InvalidClassException。
2. **serialVersionUID 不设置的风险**
> 不显式定义该属性，这个属性值将由JVM根据类的相关信息计算，而修改后的类的计算结果与修改前的类的计算结果往往不同，从而造成对象的反序列化因为类版本不兼容而失败。  
> 不利于程序在不同的JVM之间的移植。因为不同的编译器实现该属性值的计算策略可能不同，从而造成虽然类没有改变，但是因为JVM不同，出现因类版本不兼容而无法正确反序列化的现象出现。   
> 因此 JVM 规范强烈 建议我们手动声明一个版本号，这个数字可以是随机的，只要固定不变就可以。同时最好是 private 和 final 的，尽量保证不变。

# 三、用法

``` kotlin
package com.abala.common

import java.io.*
import java.lang.Exception

data class Parent(
    var name: String? = "abala",
    var age: Int = 18
) : Serializable {
    companion object {
        private const val serialVersionUID = 1L
    }
}

/**
 * Convert the object that implements the Serializable interface to a byte array.
 */
@Throws(Exception::class)
fun <T : Serializable> T.serialize(): ByteArray {
    val out = ByteArrayOutputStream()
    val oos = ObjectOutputStream(out)
    oos.writeObject(this)
    return out.toByteArray()
}

/**
 * Deserialize the byte array into an object
 */
@Throws(Exception::class)
fun <T : Serializable> ByteArray.deserialize(): T? {
    val ois = ObjectInputStream(ByteArrayInputStream(this))
    return ois.readObject() as? T
}

/**
 * Save a serializable object to a file
 */
@Synchronized
fun <T : Serializable> T.saveTo(path: String): Boolean {
    if (path.isEmpty()) {
        return false
    }
    var oos: ObjectOutputStream? = null
    try {
        oos = ObjectOutputStream(FileOutputStream(path))
        oos.writeObject(this)
        return true
    } catch (e: IOException) {
        e.printStackTrace()
    } finally {
        oos?.close()
    }
    return false
}

/**
 * Read a serialized object from the file
 */
@Synchronized
fun <T : Serializable> String.readObject(): T? {
    if (this.isEmpty()) {
        return null
    }
    var ois: ObjectInputStream? = null
    try {
        ois = ObjectInputStream(FileInputStream(this))
        return ois.readObject() as? T
    } catch (e: IOException) {
        e.printStackTrace()
    } catch (e: ClassNotFoundException) {
        e.printStackTrace()
    } finally {
        ois?.close()
    }
    return null
}

fun main() {
    val writeParent = Parent()
    val data = writeParent.serialize()
    println(writeParent)
    val readParent = data.deserialize<Parent>()
    println(readParent)
}
```
