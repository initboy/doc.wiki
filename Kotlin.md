* ## 目录
* [1、Kotlin基础](#1Kotlin基础)
* [2、Retrofit网络模型](#2Retrofit网络模型)
* [3、Kotlin实现MVP架构](#3Kotlin实现MVP架构)
* [4、Kotlin之ROOM访问数据库](#4Kotlin之ROOM访问数据库)
* [5、Kotlin之OkHttp请求网络](#5Kotlin之OkHttp请求网络)
* [6、博客](#6博客)

## 1、Kotlin基础
> Kotlin 是一门静态语言，变量的类型在编译期就定了。

``` kotlin
package com.abala.kt

class Study {
    var varValue: String = "var"//可变，可读可写
    val valValue: String = "val"//不可变，可读不可写
    var autoType = "auto"//类型推导
}
```
> 选中Kotlin的类 -> Tools -> Kotlin -> Show Kotlin Bytecode -> Decompile ,可以看到转换后的Java文件。
``` java

package com.abala.kt;

import kotlin.Metadata;
import kotlin.jvm.internal.Intrinsics;
import org.jetbrains.annotations.NotNull;

@Metadata(
   mv = {1, 1, 16},
   bv = {1, 0, 3},
   k = 1,
   d1 = {"\u0000\u0014\n\u0002\u0018\u0002\n\u0002\u0010\u0000\n\u0002\b\u0002\n\u0002\u0010\u000e\n\u0002\b\n\u0018\u00002\u00020\u0001B\u0005¢\u0006\u0002\u0010\u0002R\u001a\u0010\u0003\u001a\u00020\u0004X\u0086\u000e¢\u0006\u000e\n\u0000\u001a\u0004\b\u0005\u0010\u0006\"\u0004\b\u0007\u0010\bR\u0014\u0010\t\u001a\u00020\u0004X\u0086D¢\u0006\b\n\u0000\u001a\u0004\b\n\u0010\u0006R\u001a\u0010\u000b\u001a\u00020\u0004X\u0086\u000e¢\u0006\u000e\n\u0000\u001a\u0004\b\f\u0010\u0006\"\u0004\b\r\u0010\b¨\u0006\u000e"},
   d2 = {"Lcom/abala/kt/Study;", "", "()V", "autoType", "", "getAutoType", "()Ljava/lang/String;", "setAutoType", "(Ljava/lang/String;)V", "valValue", "getValValue", "varValue", "getVarValue", "setVarValue", "app_debug"}
)
public final class Study {
   @NotNull
   private String varValue = "var";
   @NotNull
   private final String valValue = "val";
   @NotNull
   private String autoType = "auto";

   @NotNull
   public final String getVarValue() {
      return this.varValue;
   }

   public final void setVarValue(@NotNull String var1) {
      Intrinsics.checkParameterIsNotNull(var1, "<set-?>");
      this.varValue = var1;
   }

   @NotNull
   public final String getValValue() {
      return this.valValue;
   }

   @NotNull
   public final String getAutoType() {
      return this.autoType;
   }

   public final void setAutoType(@NotNull String var1) {
      Intrinsics.checkParameterIsNotNull(var1, "<set-?>");
      this.autoType = var1;
   }
}

```
> 函数
``` kotlin

    //标准定义函数
    fun add(a: Int, b: Int): Int {
        return a + b
    }

    //自动推导定义函数
    fun auto(a: Int, b: Int) = a + b

    // lambda 表达式函数
    val add: (Int, Int) -> Int = { a, b -> a + b }

    //可变参数
    fun vararg(vararg arg: Int) {
        println(arg.size)
    }
```
> 字符串模板

``` kotlin
fun main() {
    val name = "Abala"
    val age = 18
    //字符串拼接
    println("name = $name , age = $age ")
    //多行文本换行
    val multiLine = """
        第一行，
        第二行，
        第三行
    """.trimIndent()
    println(multiLine)
    val trimMargin = """
        #第1行，
        #第2行
    """.trimMargin("#")
    println(trimMargin)
    //$符号冲突
    println("${'$'}8.88")
}

```

> null检查
``` kotlin
fun main() {
    //类型后加？,声明变量可以为空
    var name: String? = null
    //变量调用时加?.表示判空，后面函数不执行，返回null
    println(name?.length)
    //?:后面执行变量为null执行的逻辑
    val len = name?.length ?: 0
    println(len)
    //变量调用时加!!.表示不判空，后面的函数会执行，变量为null时会报空指针异常，慎用。
    println(name!!.length)
}

//函数返回值加？表示允许返回null值
fun method(name: String): Int? {
    if (name == "Abala") {
        return 1
    } else {
        return null
    }
}
```
> in 区间
``` kotlin
fun main() {
    // 从小到大 .. ,包含首尾元素
    for (i in 1..6) {
        println(i)
    }
    // 从大到小 downTo
    for (i in 6 downTo 1) {
        println(i)
    }
    // in 做包含判断
    val status = 200
    val result = status in 1..1000
    println(result)
    // step 指定步长
    for (i in 1..6 step 2) {
        println(i)
    }
    // until 不包含尾元素
    for (i in 1 until 6) {
        println(i)
    }
}
```

> 比较对象
``` kotlin
fun main() {
    val v1: String? = "Abala"
    val v2: String? = "Abala"
    //==比较对象，相当Java的equals方法
    println(v1 == v2)
    //===比较两个对象的地址
    val v3: Int? = 128
    val v4: Int? = 128
    println(v3 === v4) //false v3 v4 =127 true
}
```
> 数组定义
``` kotlin
fun main() {
    //自动推导数组元素类型
    val array = arrayOf(1, 2, 3)
    println(array.contentToString())
    //定义数组长度，元素类型，元素初始化,v从0自增
    val arr = Array(3) { v: Int -> v + 10 }
    println(arr.contentToString())
}
```

> 判断
``` kotlin
fun main() {
    val v1 = 1
    val v2 = 2
    //条件
    var max = if (v1 > v2) v1 else v2
    //条件判断中{}块中可以加其它逻辑
    max = if (v1 > v2) {
        //TODO
        println("v1 > v2")
        v1
    } else {
        println("v1 < v2")
        v2
    }
    println("max = $max")

    //when 支持多种判断条件
    var condition = 3
    when (condition) {
        1 -> println("condition 1")
        2, 3 -> println("condition 2 or 3")
        in 4..6 -> print("condition 4..6")
        else -> println("other condition")
    }
    //接受when条件返回值，接受每个条件{}最后一行的值，可以自行推导返回类型，如果条件返回类型不同，则为接受为Any，有null则为Any?
    val result = when (condition) {
        1 -> {
            println("condition 1")
            "N1"
        }
        2, 3 -> {
            println("condition 2 or 3")
            "N2"
        }
        in 4..6 -> {
            print("condition 4..6")
            "N3"
        }
        else -> {
            println("other condition")
            null
        }
    }
}
```
> 标签

``` kotlin
package com.abala.kt

class Study {
    var v = "Hello"
    fun show() {
        println(v)
        println(this.v)
        //类名是一个标签
        println(this@Study.v)
    }
}

fun main() {
    //标签名后加@可以锚定内部循环跳出的位置
    R10@ for (x in 1..3) {
        for (y in 1..9) {
            if (x * y > 10) {
                println("x = $x , y = $y")
                break@R10
            }
        }
    }
}
```
> 循环

``` koltin
fun main() {
    val array = arrayOf("a", "b", "c")
    //迭代
    array.forEach {
        println(it)
    }
    //更改元素别名
    array.forEach { v ->
        print(v)
    }
    //打印下标及元素
    for (i in array.indices) {
        println("index = $i , value = ${array[i]}")
    }
}
```

> 类与对象

``` kotlin
//空类
package com.abala.kt

//默认是public
class Empty

//构造函数
package com.abala.kt

//加上open关键字，允许其它类继承
open class Student(name: String)//主构造函数
{
    constructor(id: String, name: String) : this(name)//次构造函数
    constructor() : this("NULL")
}

//继承
package com.abala.kt

//继承父类或实现接口，用：代替，子类的构造参数传到父类，继承的父类必须有构造函数
class VipStudent(name: String) : Student(name) {
    //成员变量必须初始化
    val age: Int = 12

    //不初始化，可以使用 lateinit 懒加载
    lateinit var sex: String
}
```
> 抽象类与接口

``` kotlin

package com.abala.kt

//接口默认是open的
interface IStudent {
    fun onStudy(session: String): Boolean
}

package com.abala.kt

interface IExam {
    fun onExam(): Long
}

package com.abala.kt

//抽象类默认也是open的，接口不需要构造函数
abstract class AbsStudent : IStudent {
    abstract fun getTeacher(): String
}

package com.abala.kt

//已经继承类，实现其它1个或多个接口用,隔开
class CommonStudent : AbsStudent(), IExam {

    override fun getTeacher(): String {
        return "Abala"
    }

    override fun onStudy(session: String): Boolean {
        return true
    }

    override fun onExam(): Long {
        return System.currentTimeMillis()
    }
}
```

> 数据类与单例

``` kotlin

package com.abala.kt

//相当于单例，只实例化一次
// object 没有主构造 也没有次构造
object Singleton {
    fun show() {
        println("Hello,Singleton.")
    }
    //kt写静态函数需要在object类中注解@JvmStatic
    @JvmStatic
    fun staticMethod() {
        println("Java可以调用的静态方法")
    }
}


package com.abala.kt

//转换成Java中实体类，自动生成set get equals toString copy 构造函数
data class Bean(val id: Int, val name: String)

fun main() {
    val bean = Bean(1, "Abala")
    //copy对象的属性，_表示不接收这个属性
    val (_, copyName) = bean.copy()
    println(copyName)
    Singleton.show()
}

```
> 扩展函数
``` kotlin
package com.abala.kt.ext

import java.io.File

fun File.show() {
    println("这是File类的扩展函数")
}

fun main() {
    val file = File("path")
    file.show()
}
```
> kt解构
``` kotlin
package com.abala.kt.ext

//解构属性，使用operator关键字修饰函数，命名为component1,2,3...以次递增
class Robot(val mode: String, val name: String, val createTime: Long) {
    operator fun component1(): String = mode
    operator fun component2(): String = name
    operator fun component3(): Long = createTime
}

fun main() {
    val robot = Robot("EDU", "Abala", System.currentTimeMillis())
    val (mode, name, time) = robot
    println("mode = $mode , name = $name , time = $time")
}
```
> 特殊命名函数

> Kotlin 函数名可以用``进行命名，函数名可以为数字等其它字符，这样命名的函数Java是无法调用的。可以起到对Java隐藏Kotlin函数的作用。

``` kotlin

fun `   `() {
    println("fun name is empty.")
}

fun `123`() {
    println("fun name is number")
}

fun main() {
    `   `()
    `123`()
}

//备注
//Kotlin接受Java代码的方法返回值时要在数据类型后加？,防止空指针异常
var result: String? = File("path").parent
```

> lambda表达式

``` kotlin
//标准写法 修饰 函数名：（形参类型,...） -> 返回值类型 = {形参名,... -> 逻辑代码 最后一行的结果是返回值}
val standard: (Int, Int) -> Int = { a, b ->
    a + b
}

//简写 修饰 函数名 = {形参名:形参类型,...  -> 逻辑代码 最后一行的结果是返回值}
var simple = { a: Int, b: Int ->
    a + b
}

//Unit 表示无返回值，Any?表示返回任意对象
fun main() {
    println(standard(5, 5))
    println(simple(12, 12))

    //重写
    //函数名修饰：val 不可重写，var 可重写；只有var 修饰的函数可以重写，重写的形参不变，闭包执行的是重写后的逻辑
    var rewrite = { a: Int, b: Int -> println("第一次：a = $a , b = $b") }
    rewrite = { a, b -> println("重写 ： a = $a , b = $b") }
    rewrite(2, 5)
}
```

> 高阶函数:形参中带lambda表达式的函数
``` kotlin

fun main() {
    val name = ""
    val pwd = "bb"
    login(name, pwd)
    //lambda表达式在两个参数之间
    middle(1, {
        it * 2
    }, 2)

    //匿名实现扩展函数并得到扩展函数的执行结果
    val x = pwd.ext {
        length
    }
    println(x)
}

//lambda表达式可以定义在形参的任何位置
fun middle(a: Int, b: (Int) -> Int, c: Int) {
    println(a + b(a) + c)
}

fun login(name: String, pwd: String) {
    //1.定义lambda表达式直接传入
    major(name, pwd, lambda)

    //2、也可在调用时匿名实现
    major(name, pwd) { _, _ ->
        false
    }
}

//高阶函数中定义lambda表达式规范  check: (String, String) -> Boolean
fun major(name: String, pwd: String, check: (String, String) -> Boolean) {
    if (check(name, pwd)) {
        doLogin(name, pwd)
    } else {
        println("参数不合法")
    }
}

val lambda: (String, String) -> Boolean = { name, pwd ->
    name.isNotEmpty() and pwd.isNotEmpty()
}

fun doLogin(name: String, pwd: String) {
    //TODO 请求登录
    println("登录开始...")
}

/**
 * 高阶泛型函数
 * 给任意对象新增一个扩展函数，
 * 扩展函数传入一个lambda函数
 * 并返回lambda函数的执行结果，T.()表示匿名函数
 */
inline fun <T, R> T.ext(lambda: T.() -> R): R {
    return lambda()
}
```

> 高阶函数，使用双冒号调用其它函数
``` kotlin
//::可以将函数转换为函数类型对象
fun login(a: String, b: String, lambda: (String, String) -> Boolean) {
    if (lambda(a, b)) {
        println("参数合法，开始登录...")
    } else {
        println("参数非法，重新输入...")
    }
}

fun check(name: String, pwd: String): Boolean {
    return name.isNotEmpty() and pwd.isNotEmpty()
}

fun main() {
    login("x", "y", ::check)
}
```

> Kotlin中的容器读写权限模式，in 只写，out 只读
``` kotlin
package com.abala.kt.rw

import java.lang.IndexOutOfBoundsException

//open 修饰类允许继承
open class Grandfather {
    //open 修饰函数允许重写
    open fun say() {
        println("I'm Grandfather.")
    }
}

open class Father : Grandfather() {
    override fun say() {
        println("I'm Father.")
    }
}

open class Son : Father() {
    override fun say() {
        println("I'm Son.")
    }
}

class Grandson : Son() {
    override fun say() {
        println("I'm Grandson.")
    }
}

//in 表示只能添加E的父类的派生类，只能以Any?接受容器中的元素
class ListIn<in E> {

    fun add(e: E) {

    }

    //这种写法编译不过
    //fun get(index: Int): E {
    //}
}

//out 表示只能以E类型或其父类型获取容器中的元素，不能添加任何类型元素
class ListOut<out E> {
    val list: MutableList<out E> = ArrayList()
    fun get(index: Int): E? {
        if (index >= list.size) {
            throw IndexOutOfBoundsException("index:$index > size:${list.size}")
        }
        return list[index]
    }

    //这种写法编译不过
    //fun add(e: E) {
    //}
}

fun main() {
    useIn()
    useOut()
}

fun useIn() {
    val parent = Father()
    val grandson = Grandson()
    val child = Son()
    //只能添加E的父类的派生类
    val list: MutableList<in Son> = ArrayList<Father>()
    list.add(child)
    list.add(grandson)
    //这种写法编译不过,不能添加E的父类
    //list.add(parent)
    //这种写法编译不过，不能以特定对象类型接受容器中的元素
    //val data: Father = list[0]
    //val data: Child = list[0]
    //val data :Grandson = list[0]
    //只能以Any?接受容器中的元素
    val data: Any? = list[0]
}

fun useOut() {
    val grandfather = Grandfather()
    val parent = Father()
    val child = Son()
    val grandson = Grandson()
    val array = ArrayList<Son>()
    array.add(child)
    array.add(grandson)
    //只能添加子类的父类的子类
    val list: MutableList<out Father> = array
    //这些写法编译不过,不能添加元素
    //list.add(parent)
    //list.add(child)
    //list.add(grandson)
    //list.add(grandfather)
    //list.add(Any())
    //list.add(null)

    //可以用E类型或其父类型来接受容器中的元素
    val father: Father = list[0]
    val data: Grandfather = list[0]//不推荐这种写法
    //实际调用的是子类的逻辑
    father.say()
    data.say()
    //这些写法编译不过，不能以E的子类型接受容器中的元素
    //val data: Child = list[0]
    //val data: Grandson = list[0]
}
```

> 协程的使用方法，协程只是Kotlin的一个扩展包
``` kotlin
package com.abala.kt.coroutines

import android.app.ProgressDialog
import android.os.Bundle
import android.view.View
import androidx.appcompat.app.AppCompatActivity
import com.abala.kt.R
import com.abala.kt.config.Constants
import kotlinx.android.synthetic.main.activity_coroutines.*
import kotlinx.coroutines.*
import okhttp3.OkHttpClient
import okhttp3.Request

class CoroutinesActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_coroutines)
    }

    //非阻塞式协程
    fun unblock(view: View) {
        GlobalScope.launch(Dispatchers.Main) {//切换到Main线程
            println("thread name = ${Thread.currentThread().name}")
            //Main线程
            val loading = ProgressDialog(this@CoroutinesActivity)
            loading.setMessage("开始注册中...")
            loading.show()
            var result = withContext(Dispatchers.IO) {//切换到协程
                println("thread name = ${Thread.currentThread().name}")
                delay(2000)
                "注册成功"
            }
            //Main线程
            println("thread name = ${Thread.currentThread().name}")
            loading.setMessage(result)
            result = withContext(Dispatchers.IO) {//切换到协程
                println("thread name = ${Thread.currentThread().name}")
                delay(2000)
                "登录成功"
            }
            //Main线程
            println("thread name = ${Thread.currentThread().name}")
            loading.setMessage(result)
            result = withContext(Dispatchers.IO) {
                println("thread name = ${Thread.currentThread().name}")
                val request = Request.Builder().url(Constants.BAIDU_URL).get().build()
                OkHttpClient().newCall(request).execute().body()?.string() ?: "请求结果为空"
            }
            response.text = result
            loading.dismiss()
        }
    }

    //阻塞式协程，不是很常用
    fun block(view: View) = runBlocking {//外协程，通过runBlocking切换到协程环境
        launch {//内协程
            println("thread name = ${Thread.currentThread().name}")
            //Main线程
            val loading = ProgressDialog(this@CoroutinesActivity)
            loading.setMessage("开始注册中...")
            loading.show()
            var result = withContext(Dispatchers.IO) {//切换到协程
                println("thread name = ${Thread.currentThread().name}")
                delay(2000)
                "注册成功"
            }
            //Main线程
            println("thread name = ${Thread.currentThread().name}")
            loading.setMessage(result)
            result = withContext(Dispatchers.IO) {//切换到协程
                println("thread name = ${Thread.currentThread().name}")
                delay(2000)
                "登录成功"
            }
            //Main线程
            println("thread name = ${Thread.currentThread().name}")
            loading.setMessage(result)
            result = withContext(Dispatchers.IO) {
                println("thread name = ${Thread.currentThread().name}")
                val request = Request.Builder().url(Constants.BAIDU_URL).get().build()
                OkHttpClient().newCall(request).execute().body()?.string() ?: "请求结果为空"
            }
            response.text = result
            loading.dismiss()
        }
    }


}

```

[回到目录](#目录)

## 2、Retrofit网络模型
> 使用Retrofit,RxJava,OkHttp实现一个简单的网络模型。

> 添加需要的依赖
``` groovy
    //添加
    apply plugin: 'kotlin-kapt'

    //app 目录下的build.gradle dependencies
    implementation 'com.google.android.material:material:1.0.0'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.7'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.2'

    implementation 'com.facebook.stetho:stetho:1.4.2'
    implementation 'com.facebook.stetho:stetho-okhttp3:1.4.2'


    implementation(["com.squareup.okhttp3:logging-interceptor:$okhttp_version",
                    "com.squareup.retrofit2:retrofit:$retrofit2_version",
                    "com.squareup.retrofit2:adapter-rxjava2:$retrofit2_version",
                    "com.squareup.retrofit2:converter-gson:$retrofit2_version"])

    implementation(["io.reactivex.rxjava2:rxandroid:$rxandroid_version",
                    "io.reactivex.rxjava2:rxjava:$rxjava_version"])

    implementation(["com.trello.rxlifecycle2:rxlifecycle-kotlin:$rxlifecycle_version",
                    "com.trello.rxlifecycle2:rxlifecycle-components:$rxlifecycle_version"])

    implementation 'com.github.bumptech.glide:glide:4.11.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.11.0'

    implementation 'androidx.room:room-runtime:2.2.5'
    annotationProcessor 'androidx.room:room-compiler:2.2.5'
    kapt "androidx.room:room-compiler:2.2.5"
    //项目根目录下gradle.properties 添加依赖的版本号
    retrofit2_version=2.3.0
    okhttp_version=3.9.0
    rxjava_version=2.1.3
    rxandroid_version=2.0.1
    rxlifecycle_version=2.2.0
```
> 首先，抽象出与服务端通信的API接口。
``` kotlin
package com.abala.kt.api

import com.abala.kt.entity.LoginResult
import com.abala.kt.entity.LoginResultData
import io.reactivex.Observable
import retrofit2.http.Field
import retrofit2.http.FormUrlEncoded
import retrofit2.http.POST

interface IApi {
    //登录
    @POST("/user/login")
    @FormUrlEncoded
    fun onLogin(
        @Field("username") username: String,
        @Field("password") password: String
    ): Observable<LoginResult<LoginResultData>>//继承RxJava的Observable
}
```

> 建链，实现WebClient来连接服务端。
``` kotlin
package com.abala.kt.net

import com.abala.kt.config.Constants
import com.abala.kt.config.Constants.TIME_OUT
import okhttp3.OkHttpClient
import retrofit2.Retrofit
import retrofit2.adapter.rxjava2.RxJava2CallAdapterFactory
import retrofit2.converter.gson.GsonConverterFactory
import java.util.concurrent.TimeUnit

object WebClient {

    fun <T> createRetrofit(api: Class<T>): T {
        // OKHttpClient请求服务器
        val okHttpClient = OkHttpClient().newBuilder()
            // 添加读取超时时间
            .readTimeout(TIME_OUT, TimeUnit.SECONDS)
            // 添加连接超时时间
            .connectTimeout(TIME_OUT, TimeUnit.SECONDS)
            // 添加写出超时时间
            .writeTimeout(TIME_OUT, TimeUnit.SECONDS)
            .build()
        val retrofit = Retrofit.Builder()
            //根域名
            .baseUrl(Constants.BASE_URL)
            //请求方
            .client(okHttpClient)
            //RxJava处理
            .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
            //Gson 解析
            .addConverterFactory(GsonConverterFactory.create())
            .build()
        return retrofit.create(api)
    }
}
```
> 根据服务端返回的数据结构，实现实体数据类
``` kotlin
package com.abala.kt.entity

//封装返回的JSON数据
class LoginResult<T>(
    val data: T,
    val errorCode: Int,
    val errorMsg: String
)

package com.abala.kt.entity

//封装返回的data数据
data class LoginResultData(
    val admin: Boolean,
    val chapterTops: List<*>,
    val collectIds: List<*>,
    val email: String?,
    val icon: String?,
    val id: String?,
    val nickname: String?,
    val password: String?,
    val publicName: String?,
    val token: String?,
    val type: Int,
    val username: String?
)
```
> 调用API接口实现客户端与服务端的交互。
``` kotlin

package com.abala.kt.net

import android.util.Log
import com.abala.kt.entity.LoginResult
import io.reactivex.Observer
import io.reactivex.disposables.Disposable

abstract class LoginResultObserver<T> : Observer<LoginResult<T>> {
    val TAG = "LoginResultObserver"

    //登录成功
    abstract fun onSuccess(data: T?)

    //登录失败
    abstract fun onFail(msg: String?)

    //起点分发，开始请求的时候
    override fun onSubscribe(disposable: Disposable) {
        //加载中弹框
        Log.i(TAG, "onSubscribe 开始请求...")
    }

    //上一步流转到下一步
    override fun onNext(result: LoginResult<T>) {
        if (result.data == null) {
            onFail(result.errorMsg)
        } else {
            onSuccess(result.data)
        }
    }

    //错误回调
    override fun onError(e: Throwable) {
        //取消弹框
        onFail(e.message)
    }

    //完成结束
    override fun onComplete() {
        //取消弹框
    }

}

//调用登录API
    private fun login(account: String, pwd: String) {
        WebClient.createRetrofit(IApi::class.java)
            //开始请求
            .onLogin(account, pwd)
            //给上一步的耗时操作，分配异步线程
            .subscribeOn(Schedulers.io())
            //给下一步更新UI，分配主线程
            .observeOn(AndroidSchedulers.mainThread())
            //根据观察到的结果对应处理显示
            .subscribe(object : LoginResultObserver<LoginResultData>() {

                override fun onSuccess(data: LoginResultData?) {
                    Log.i(TAG, "onSuccess")
                }

                override fun onFail(msg: String?) {
                    Log.i(TAG, "onFail $msg")

                }
            })
    }
```

[回到目录](#目录)


## 3、Kotlin实现MVP架构


> 接着第2步，定义BASE类IBasePresenter 与 BaseActivity

``` kotlin
package com.abala.kt.base

//定义 P 层的 base类的两个通用的接口
interface IBasePresenter {

    //Activity 或 Fragment 创建时调用
    fun onAttach()

    //Activity 或 Fragment 销毁时调用
    fun onDetach()
}
```

``` kotlin
package com.abala.kt.base

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

//定义 V 层的Activity base类, 定义一些通用的模板方法，要求子类规范实现
abstract class BaseActivity<P> : AppCompatActivity() where P : IBasePresenter {
    abstract var presenter: P
    abstract val layoutId: Int
    abstract fun attachOnClickListener()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(layoutId)
        attachOnClickListener()
        presenter.onAttach()
    }

    override fun onDestroy() {
        super.onDestroy()
        presenter.onDetach()
    }
}
```
> 抽象出MVP层，组合进Contract

``` kotlin
package com.abala.kt.login.mvp

import com.abala.kt.base.IBasePresenter
import com.abala.kt.entity.LoginResultData

interface ILoginContract {
    //抽象 M 层
    interface IModel {

        //定义登录接口
        fun onLogin(name: String, pwd: String, listener: IPresenter.OnResultListener)

        //定义取消登录接口
        fun onCancel()

    }

    //抽象 V 层
    interface IView {
        //定义登录成功回调如何更新界面
        fun onSuccess(data: LoginResultData?)

        //定义登录失败回调如何更新界面
        fun onFail(msg: String?)

    }

    //抽象 P 层
    interface IPresenter : IBasePresenter {

        //定义V层需要与P层交互的登录接口
        fun onLogin(name: String, pwd: String)

        //定义登录结果的回调监听
        interface OnResultListener {
            fun onSuccess(data: LoginResultData?)
            fun onFail(msg: String?)
        }
    }
}
```
> 实现M层

``` kotlin
package com.abala.kt.login.mvp

import android.util.Log
import com.abala.kt.api.IApi
import com.abala.kt.entity.LoginResultData
import com.abala.kt.net.LoginResultObserver
import com.abala.kt.net.WebClient
import io.reactivex.android.schedulers.AndroidSchedulers
import io.reactivex.schedulers.Schedulers

//实现 M 层的逻辑
class LoginModel : ILoginContract.IModel {

    //实现取消登录的逻辑
    override fun onCancel() {
    }

    //实现登录与WEB端的交互逻辑
    override fun onLogin(
        name: String,
        pwd: String,
        listener: ILoginContract.IPresenter.OnResultListener
    ) {
        WebClient.createRetrofit(IApi::class.java)
            //开始请求
            .onLogin(name, pwd)
            //给上一步的耗时操作，分配异步线程
            .subscribeOn(Schedulers.io())
            //给下一步更新UI，分配主线程
            .observeOn(AndroidSchedulers.mainThread())
            //根据观察到的结果对应处理显示
            .subscribe(object : LoginResultObserver<LoginResultData>() {

                override fun onSuccess(data: LoginResultData?) {
                    Log.i(TAG, "onSuccess")
                    listener.onSuccess(data)
                }

                override fun onFail(msg: String?) {
                    Log.i(TAG, "onFail $msg")
                    listener.onFail(msg)
                }
            })
    }
}
```

> 实现V层,对应的Activity 或Fragment

``` kotlin
package com.abala.kt.login

import android.widget.Toast
import com.abala.kt.R
import com.abala.kt.base.BaseActivity
import com.abala.kt.entity.LoginResultData
import com.abala.kt.login.mvp.ILoginContract
import com.abala.kt.login.mvp.LoginPresenter
import kotlinx.android.synthetic.main.activity_login.*

class LoginActivity : BaseActivity<LoginPresenter>(), ILoginContract.IView {
    override val layoutId: Int = R.layout.activity_login
    override var presenter = LoginPresenter(this)

    override fun attachOnClickListener() {
        btn_login.setOnClickListener {
            val name = et_name.text.toString()
            val pwd = et_pwd.text.toString()
            presenter.onLogin(name, pwd)
        }
    }

    override fun onSuccess(data: LoginResultData?) {
        Toast.makeText(this, "SUCCESS", Toast.LENGTH_SHORT).show()
    }

    override fun onFail(msg: String?) {
        Toast.makeText(this, "FAIL $msg", Toast.LENGTH_SHORT).show()
    }
}
```
> 实现P层

``` kotlin
package com.abala.kt.login.mvp

import android.util.Log
import com.abala.kt.entity.LoginResultData

//实现 P 层，联结 M 和 V 层，构造传入 V 层
class LoginPresenter(var loginView: ILoginContract.IView?) : ILoginContract.IPresenter,
    ILoginContract.IPresenter.OnResultListener {
    //成员组合M层
    private val loginModel = LoginModel()

    //调用 M 层的登录接口，可以做一些登录前的逻辑
    override fun onLogin(name: String, pwd: String) {
        //TODO 这里做用户名，密码等合法性校验
        loginModel.onLogin(name, pwd, this)
    }

    //activity created
    override fun onAttach() {
        Log.i("LoginPresenter", ">>> onAttach start")
    }

    //activity destroy
    override fun onDetach() {
        Log.i("LoginPresenter", ">>> onDetach start")
        //释放资源
        loginView = null
        loginModel.onCancel()
    }

    //实现P层的登录成功回调，并将结果回调给 V 层
    override fun onSuccess(data: LoginResultData?) {
        //TODO 做一结返回结果的处理逻辑
        loginView?.onSuccess(data)
    }

    //实现P层的登录失败回调，并将结果回调给 V 层
    override fun onFail(msg: String?) {
        //TODO 做一些失败的逻辑处理
        loginView?.onFail(msg)
    }
}
```
[回到目录](#目录)
## 4、Kotlin之ROOM访问数据库
> 接着第3步，实现收藏文章,首先抽象出MVP接口

``` kotlin
package com.abala.kt.biz.favor

import com.abala.kt.base.IBasePresenter
import com.abala.kt.db.Article

interface IFavorContract {
    //M
    interface IModel {
        //注意，监听放在前面，方法只能放一个可变参数且在最后一个形参位置，否则调用的时候可变参数之后的参数无法识别
        fun insert(listener: IPresenter.OnResultListener, vararg article: Article)
        fun delete(listener: IPresenter.OnResultListener, vararg article: Article)
        fun update(listener: IPresenter.OnResultListener, vararg article: Article)
        fun clear(listener: IPresenter.OnResultListener)
        fun queryAll( listener: IPresenter.OnResultListener)
    }

    //V
    interface IView {
        fun onOperate(result: Boolean)
        fun updateFavorList(data: List<Article>?)
    }

    //P
    interface IPresenter : IBasePresenter {
        fun insert(vararg article: Article)
        fun delete(vararg article: Article)
        fun update(vararg article: Article)
        fun clear()
        fun queryAll()
        interface OnResultListener {
            fun onResult(result: Boolean)
            fun onUpdate(article: List<Article>?)
        }
    }
}
```

> M层，需要新增数据仓库层，与数据库层

> 数据仓库层
``` kotlin
package com.abala.kt.repository

/**
 * 方便后续扩展
 * 本地获取数据标准接口，本地文件读取（如xml，obj等）
 * 只为 RequestManager服务
 */
interface IFileRequest<T> {
    fun onReadEnd(text: T?)
}

package com.abala.kt.repository

import com.abala.kt.db.Article

//抽象数据库请求接口
interface IArticleDBRequest {
    fun insert(vararg article: Article)
    fun delete(vararg article: Article): Int
    fun update(vararg article: Article): Int
    fun clear()
    fun queryAll(): List<Article>?
}

package com.abala.kt.repository

import com.abala.kt.db.Article
import com.abala.kt.db.ArticleDB

//数据仓库管理类
class RepositoryManager : IFileRequest<String>, IArticleDBRequest {
    //组合进DAO
    private val articleDao = ArticleDB.getDataBase().articleDao()

    override fun onReadEnd(text: String?) {

    }

    override fun insert(vararg article: Article) {
        articleDao.insert(*article)
    }

    override fun delete(vararg article: Article): Int {
        return articleDao.delete(*article)
    }

    override fun update(vararg article: Article): Int {
        return articleDao.update(*article)
    }

    override fun clear() {
        articleDao.clear()
    }

    override fun queryAll(): List<Article>? {
        return articleDao.queryAll()
    }
}
```

> ROOM与数据库交互

``` kotlin
package com.abala.kt.db

import androidx.room.ColumnInfo
import androidx.room.Entity
import androidx.room.PrimaryKey
import com.abala.kt.config.Constants

//@Entity注解实体类，可以指定表名，也可不指定，默认类名
@Entity(tableName = Constants.TB_ARTICLE)
data class Article(
    //@PrimaryKey 注解主键，autoGenerate = true，设置自增长
    @ColumnInfo(name = Constants.ARTICLE_ID)
    @PrimaryKey(autoGenerate = true)
    var id: Int? = null,//默认为空，才会自增长
    //@ColumnInfo 注解字段在表中的名称，不指定则默认属性名称
    @ColumnInfo(name = Constants.ARTICLE_TITLE)
    var title: String = "",
    @ColumnInfo(name = Constants.ARTICLE_CREATED_TIME)
    var createdTime: Long = 0
)

package com.abala.kt.db

import androidx.room.*
import com.abala.kt.config.Constants


/**
 * 数据访问对象
 * @Dao @Insert @Update @Delete @Query注解接口，可以通过APT自动生成接口实现类
 */
@Dao
interface ArticleDao {
    //插入
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    fun insert(vararg articles: Article)

    //更新
    @Update
    fun update(vararg articles: Article): Int

    //删除指定
    @Delete
    fun delete(vararg articles: Article): Int

    //清空表
    @Query("DELETE FROM ${Constants.TB_ARTICLE}")
    fun clear()

    //查询全部
    @Query("select * from ${Constants.TB_ARTICLE} order by ${Constants.ARTICLE_CREATED_TIME} DESC")
    fun queryAll(): List<Article>?
}

package com.abala.kt.db

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase
import com.abala.kt.config.Constants

/**
 *@Database 注解数据库，定义一些数据管理函数，
 * entities传入实体类->表，version设置数据库版本
 * 数据库升级管理
 */
@Database(entities = [Article::class], version = Constants.DB_VERSION_1)
abstract class ArticleDB : RoomDatabase() {
    //组合进DAO
    abstract fun articleDao(): ArticleDao

    companion object {
        //单例，线程安全
        private var db: ArticleDB? = null

        //Room.databaseBuilder连接数据库
        fun connectArticleDB(context: Context): ArticleDB {
            if (db == null) {
                synchronized(ArticleDB::class.java) {
                    if (db == null) {
                        db = Room.databaseBuilder(context, ArticleDB::class.java, Constants.DB_NAME)
                            .allowMainThreadQueries()
                            .build()
                    }
                }
            }
            return db!!
        }

        fun getDataBase(): ArticleDB = db!!
    }
}

package com.abala.kt.base

import android.app.Application
import com.abala.kt.db.ArticleDB

//在应用启动时，建立数据库连接
class AbalaApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        ArticleDB.connectArticleDB(applicationContext)
    }
}
```
> 实现M层的类

``` kotlin
package com.abala.kt.biz.favor

import com.abala.kt.db.Article
import com.abala.kt.repository.RepositoryManager

class FavorModel : IFavorContract.IModel {
    //组合仓库管理者，提供数据来源
    private val manager = RepositoryManager()
    override fun insert(
        listener: IFavorContract.IPresenter.OnResultListener,
        vararg article: Article
    ) {
        manager.insert(*article)
        listener.onResult(true)
    }

    override fun delete(
        listener: IFavorContract.IPresenter.OnResultListener,
        vararg article: Article
    ) {
        listener.onResult(manager.delete(*article) > 0)
    }

    override fun update(
        listener: IFavorContract.IPresenter.OnResultListener,
        vararg article: Article
    ) {
        listener.onResult(manager.update(*article) > 0)
    }

    override fun clear(
        listener: IFavorContract.IPresenter.OnResultListener
    ) {
        manager.clear()
        listener.onResult(true)
    }

    override fun queryAll(
        listener: IFavorContract.IPresenter.OnResultListener
    ) {
        listener.onUpdate(manager.queryAll())
    }
}
```
> 实现V层，需要新增适配器，与BaseFragment

``` kotlin
package com.abala.kt.base

import android.content.Context
import android.os.Bundle
import android.view.View
import androidx.appcompat.app.AppCompatActivity
import androidx.fragment.app.Fragment

//定义模板Fragment,子类规范实现
abstract class BaseFragment<P> : Fragment() where P : IBasePresenter {
    abstract var presenter: P
    abstract val layoutId: Int
    abstract fun attachOnClickListener()
    private var mActivity: AppCompatActivity? = null

    override fun onAttach(context: Context) {
        super.onAttach(context)
        mActivity = context as? AppCompatActivity
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        activity?.apply {
            presenter.onAttach(applicationContext)
        }
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        attachOnClickListener()
    }

    override fun onDestroy() {
        super.onDestroy()
        presenter.onDetach()
    }

    protected fun hideActionBar() {
        mActivity?.supportActionBar?.hide()
    }

    protected fun showActionBar() {
        mActivity?.supportActionBar?.show()
    }
}

package com.abala.kt.adapter

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView
import com.abala.kt.R
import com.abala.kt.config.Constants
import com.abala.kt.db.Article
import java.text.SimpleDateFormat
import java.util.*

//自定义一个Adapter用来在RecyclerView展示数据
class FavorAdapter(private var data: List<Article>?) :
    RecyclerView.Adapter<FavorAdapter.FavorHolder>() {

    //内部类用 inner class 修饰，自定义ViewHolder
    inner class FavorHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val title: TextView = itemView.findViewById(R.id.item_favor_title)
        val time: TextView = itemView.findViewById(R.id.item_favor_created_time)
    }

    //布局绑定到ViewHolder
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): FavorHolder {
        val itemView = LayoutInflater
            .from(parent.context)
            .inflate(R.layout.item_favor, null)
        return FavorHolder(itemView)
    }

    override fun getItemCount(): Int = data?.size ?: 0

    //数据绑定ViewHolder
    override fun onBindViewHolder(holder: FavorHolder, position: Int) {
        if (data == null) return
        val item = data!![position]
        val title = "【ID:${item.id}】${item.title}"
        holder.title.text = title
        holder.time.text =
            SimpleDateFormat(
                Constants.FORMAT_TIME,
                Locale.getDefault()
            )
                .format(item.createdTime)
        holder.itemView.setOnClickListener {
            //可以做item点击事件
        }
    }
}

package com.abala.kt.biz.favor

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.Toast
import androidx.recyclerview.widget.LinearLayoutManager
import com.abala.kt.base.BaseFragment
import com.abala.kt.db.Article
import com.abala.kt.R
import com.abala.kt.adapter.FavorAdapter
import kotlinx.android.synthetic.main.fragment_favor.*

class FavorFragment : BaseFragment<IFavorContract.IPresenter>(), IFavorContract.IView {
    override var presenter: IFavorContract.IPresenter = FavorPresenter(this)
    override val layoutId: Int = R.layout.fragment_favor

    override fun attachOnClickListener() {
        add_favor.setOnClickListener {
            presenter.insert(*testArticle())
        }
        clear_favor.setOnClickListener {
            presenter.clear()
        }
    }

    override fun onOperate(result: Boolean) {
        Toast.makeText(activity, "操作结果：$result", Toast.LENGTH_SHORT).show()
        if (result) {
            presenter.queryAll()
        }
    }

    override fun updateFavorList(data: List<Article>?) {
        list_favor.layoutManager = LinearLayoutManager(activity)
        list_favor.adapter = FavorAdapter(data)
    }

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        val root: View? = inflater.inflate(R.layout.fragment_favor, container, false)
        return root ?: super.onCreateView(inflater, container, savedInstanceState)
    }

    //test数据
    private val size = 15
    private val month = 30 * 24 * 60 * 60 * 1000L
    private fun testArticle(): Array<Article> = Array(size) {
        Article(
            title = "自增长标题 $it",
            createdTime = System.currentTimeMillis() + (-2 * month..0).random()
        )
    }
}

package com.abala.kt.biz.favor

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.abala.kt.R

class FavorActivity : AppCompatActivity() {
    private val fragment = FavorFragment()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_favor)
        supportFragmentManager.beginTransaction()
            .add(R.id.fragment_container, fragment)
            .commit()
    }

}

```
> 实现P层
``` kotlin
package com.abala.kt.biz.favor

import android.content.Context
import com.abala.kt.db.Article
import com.abala.kt.db.ArticleDB

//P层构造V层
class FavorPresenter(private var view: IFavorContract.IView?) : IFavorContract.IPresenter,
    IFavorContract.IPresenter.OnResultListener {
    //组合M层
    private val model = FavorModel()
    override fun insert(vararg article: Article) {
        model.insert(this, *article)
    }

    override fun delete(vararg article: Article) {
        model.delete(this, *article)
    }

    override fun update(vararg article: Article) {
        model.update(this, *article)
    }

    override fun clear() {
        model.clear(this)
    }

    override fun queryAll() {
        model.queryAll(this)
    }

    override fun onAttach(context: Context) {
    }

    override fun onDetach() {
        view = null
    }

    override fun onResult(result: Boolean) {
        view?.onOperate(result)
    }

    override fun onUpdate(article: List<Article>?) {
        view?.updateFavorList(article)
    }
}
```

[回到目录](#目录)
## 5、Kotlin之OkHttp请求网络

> 抽象请求网络的接口与实现类

``` kotlin
package com.abala.kt.biz.home

interface IWebApi {
    fun getData(url: String, param: HashMap<String, String>, requestCallback: AbsRequestCallback)
}

package com.abala.kt.biz.home

import okhttp3.MultipartBody
import okhttp3.OkHttpClient
import okhttp3.Request

class HomeRequestApi : IWebApi {
    override fun getData(url: String, param: HashMap<String, String>, requestCallback: AbsRequestCallback) {
        //构建表单
        val builder = MultipartBody.Builder().setType(MultipartBody.FORM)
        //封装参数
        for ((k, v) in param) {
            builder.addFormDataPart(k, v)
        }
        //构建请求
        val request = Request.Builder().url(url).post(builder.build()).build()
        //发送请求
        OkHttpClient().newCall(request).enqueue(requestCallback)
    }
}

```

> OkHttp的回调切回UI线程

``` kotlin
package com.abala.kt.biz.home

import android.os.Handler
import android.os.Looper
import com.abala.kt.ext.e
import okhttp3.Call
import okhttp3.Callback
import okhttp3.Response
import java.io.IOException

//将OK HTTP的回调切换到UI线程
abstract class AbsRequestCallback : Callback {

    override fun onFailure(call: Call, e: IOException) {
        this@AbsRequestCallback.e(msg = e.message, e = e)
        Handler(Looper.getMainLooper(), Handler.Callback {
            onFail(e.message)
            false
        }).sendEmptyMessage(0)
    }

    override fun onResponse(call: Call, response: Response) {
        Handler(Looper.getMainLooper(), Handler.Callback {
            onSuccess(response)
            false
        }).sendEmptyMessage(0)
    }

    abstract fun onFail(msg: String?)

    abstract fun onSuccess(result: Response?)
}
```
> V层的适配器，Fragment,自定义View
``` kotlin
package com.abala.kt.biz.home

import android.content.Context
import android.view.View
import android.view.ViewGroup
import android.widget.BaseAdapter
import android.widget.TextView
import com.abala.kt.R
import com.abala.kt.entity.ResponseData

//Kotlin的Adapter实现
class NewsAdapter(
    private var context: Context,
    private var data: List<ResponseData.NewsList>
) : BaseAdapter() {

    override fun getView(position: Int, convertView: View?, parent: ViewGroup?): View? {
        var view: View? = null
        val holder: NewsHolder
        if (view == null) {
            view = View.inflate(context, R.layout.item_news, null)
            holder = NewsHolder
            holder.title = view.findViewById(R.id.news_title)
            holder.date = view.findViewById(R.id.news_date)
            view.tag = holder
        } else {
            holder = view.tag as NewsHolder
        }
        val item = data[position]
        holder.title.text = item.title
        holder.date.text = item.create_time
        return view
    }

    override fun getItem(position: Int): Any = data[position]

    override fun getItemId(position: Int): Long = position.toLong()

    override fun getCount(): Int = data.size

    object NewsHolder {
        lateinit var title: TextView
        lateinit var date: TextView
    }
}


package com.abala.kt.biz.home

import android.content.Context
import android.util.AttributeSet
import android.widget.ListView

//修复原生ListView在ScrollView中显示不全的BUG
class FixListView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    style: Int = 0
) :
    ListView(context, attrs, style) {

    override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
        //shl(2) << 左移两位  shr(2) >> 右移两位
        super.onMeasure(
            widthMeasureSpec,
            MeasureSpec.makeMeasureSpec(Integer.MAX_VALUE shr (2), MeasureSpec.AT_MOST)
        )
    }
}


package com.abala.kt.biz.home

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import com.abala.kt.R
import com.abala.kt.config.Constants
import com.abala.kt.entity.ResponseData
import com.abala.kt.ext.e
import com.abala.kt.ext.i
import com.abala.kt.ext.toast
import com.bumptech.glide.Glide
import com.google.gson.Gson
import kotlinx.android.synthetic.main.fragment_home.*
import okhttp3.Response
import java.lang.Exception

class HomeFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        this@HomeFragment.i(msg = "home")
        val root: View? = inflater.inflate(R.layout.fragment_home, container, false)
        return root ?: super.onCreateView(inflater, container, savedInstanceState)
    }

    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)
        requestData()
    }

    //请求数据
    private fun requestData() {
        HomeRequestApi().getData(
            Constants.SERVER_URL,
            hashMapOf(Constants.KEY_APP_ID to "1"),
            object : AbsRequestCallback() {
                override fun onFail(msg: String?) {
                    toast(msg)
                }

                override fun onSuccess(result: Response?) {
                    val data: String? = result?.body()?.string()?.toString()
                    this@HomeFragment.i(msg = data)
                    data?.apply {
                        try {
                            //把请求返回的数据转换成对象
                            val homeResult = Gson().fromJson(data, ResponseData::class.java)
                            updateSuccess(homeResult)
                        } catch (e: Exception) {
                            this@HomeFragment.e(msg = "gson error.", e = e)
                        }
                    }
                }
            })
    }

    private fun updateSuccess(data: ResponseData) {
        context?.let {
            //设置新闻列表
            list_news.adapter = NewsAdapter(it, data.data.news_list)

            //加载并设置图片
            Glide.with(iv_ad).load(data.data.ad_list[0].image).into(iv_ad)
            Glide.with(iv_ltd).load(data.data.company_list[0].image).into(iv_ltd)
        }
    }
}

```

> Log，Toast的扩展函数
``` kotlin
fun Fragment.toast(msg: String?) {
    Toast.makeText(activity, msg ?: "null", Toast.LENGTH_LONG).show()
}

inline fun <reified T> T.i(msg: String?): T {
    val tag = T::class.java.simpleName
    Log.i(tag, msg ?: "null")
    return this
}

inline fun <reified T> T.e(msg: String?, e: Throwable? = null): T {
    val tag = T::class.java.simpleName
    Log.e(tag, msg ?: "null", e)
    return this
}
```


[回到目录](#目录)
## 6、博客
* [Kotlin关键字与操作符][1]
* [Koltin使用入门Google官方][2]
* [Kotlin协程详解][3]


[回到目录](#目录)
---
[1]:https://blog.csdn.net/xfhy_/article/details/79153251
[2]:https://developer.android.google.cn/kotlin/add-kotlin
[3]:https://www.jianshu.com/u/a324daa6fa19