# 一、概念
## ReactiveX是Reactive Extensions的缩写，简写为Rx，是LINQ的一个扩展。[社区网站](http://reactivex.io/)
> Rx是一个函数库，让开发者观察序列和LINQ风格查询操作符来编写异步和基于事件的程序，使用Rx，开发者可以用Observables表示异步数据流，用LINQ操作符查询异步数据流， 用Schedulers参数化异步数据流的并发处理，Rx可以这样定义：Rx = Observables + LINQ + Schedulers。Rx是一个使用可观察数据流进行异步编程的编程接口，ReactiveX结合了观察者模式、迭代器模式和函数式编程的精华。

# 二、缘起

## Rx模式

### 使用观察者模式

- 创建：Rx可以方便的创建事件流和数据流
- 组合：Rx使用查询式的操作符组合和变换数据流
- 监听：Rx可以订阅任何可观察的数据流并执行操作

### 简化代码

- 函数式风格：对可观察数据流使用无副作用的输入输出函数，避免了程序里错综复杂的状态
- 简化代码：Rx的操作符通通常可以将复杂的难题简化为很少的几行代码
- 异步错误处理：传统的try/catch没办法处理异步计算，Rx提供了合适的错误处理机制
- 轻松使用并发：Rx的Observables和Schedulers让开发者可以摆脱底层的线程同步和各种并发问题

### 使用Observable的优势

Rx扩展了观察者模式用于支持数据和事件序列，添加了一些操作符，它让你可以声明式的组合这些序列，而无需关注底层的实现：如线程、同步、线程安全、并发数据结构和非阻塞IO。

Observable通过使用最佳的方式访问异步数据序列解决这此问题。

# 三、名词定义

- Reactive 直译为反应性的，有活性的，意译为反应式、响应式
- Iterable 可迭代对象，支持以迭代器的形式遍历，许多语言中都存在这个概念
- Observable 可观察对象，在Rx中定义为更强大的Iterable，在观察者模式中是被观察的对象，一旦数据产生或发生变化，通知观察者或订阅者
- Observer 观察者对象，监听Observable发射的数据并做出响应，Subscriber是它的一个特殊实现
- emit 直译为发射，发布，发出，含义是Observable在数据产生或变化时发送通知给Observer，调用Observer对应的方法
- items 直译为项目，条目，在Rx里是指Observable发射的数据项

# 四、依赖

``` groovy
    //rx
    def retrofitVersion = "2.4.0"
    def gsonVersion = "2.8.6"

    // retrofit2
    implementation "com.squareup.retrofit2:retrofit:$retrofitVersion"
    implementation "com.squareup.retrofit2:retrofit-mock:$retrofitVersion"
    implementation "com.squareup.retrofit2:converter-gson:$retrofitVersion"
    implementation "com.squareup.retrofit2:converter-scalars:$retrofitVersion"
    implementation "com.squareup.retrofit2:converter-gson:$retrofitVersion"
    implementation "com.squareup.retrofit2:adapter-rxjava2:$retrofitVersion"

    // okhttp3
    implementation 'com.facebook.stetho:stetho:1.4.2'
    implementation 'com.facebook.stetho:stetho-okhttp3:1.4.2'
    implementation 'com.squareup.okhttp3:logging-interceptor:3.5.0'

    //gson
    implementation "com.google.code.gson:gson:$gsonVersion"

    // rxjava2
    implementation 'io.reactivex.rxjava2:rxjava:2.1.3'
    implementation 'io.reactivex.rxjava2:rxandroid:2.0.1'
    // rxbinding2
    implementation 'com.jakewharton.rxbinding2:rxbinding:2.1.1'

    // rxlifecycle2
    implementation 'com.trello.rxlifecycle2:rxlifecycle:2.2.1'
    implementation 'com.trello.rxlifecycle2:rxlifecycle-android:2.2.1'
    implementation 'com.trello.rxlifecycle2:rxlifecycle-components:2.2.1'
```

# 五、用法
## 1、基础操作
1. just
2. map
3. compose
4. subscribeOn
5. observerOn
6. subcribe

``` kotlin
package com.abala.rx

import android.app.ProgressDialog
import android.graphics.*
import android.os.Bundle
import android.util.Log
import android.widget.ImageView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import io.reactivex.Observable
import io.reactivex.ObservableTransformer
import io.reactivex.Observer
import io.reactivex.android.schedulers.AndroidSchedulers
import io.reactivex.disposables.Disposable
import io.reactivex.schedulers.Schedulers
import java.net.HttpURLConnection
import java.net.URL

class ImageActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_image)
        loadImage()
    }

    override fun onDestroy() {
        super.onDestroy()
        ensureDisposed()
    }

    private val imageUrl = "http://pic1.win4000.com/wallpaper/c/53cdd1f7c1f21.jpg"

    private var mDisposable: Disposable? = null

    private fun loadImage() {
        Observable //起点
            .just(imageUrl) //Step 2
            .map { url -> getRemoteImage(url) }//业务1
            .map { bitmap: Bitmap? -> watermark(bitmap) }//业务2
            //.map {} 业务3...
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
            //.compose(transformer())
            .subscribe(object : Observer<Bitmap?> {
                override fun onSubscribe(d: Disposable) {//Step 1
                    //Disposable 需要缓存 在onDestroy 方法中确保释放
                    mDisposable = d
                    showLoadingView()
                }

                override fun onNext(image: Bitmap) {//Step 3
                    updateImage(image)
                }

                override fun onError(e: Throwable) {//Step 3
                    Log.i(TAG, "onError $e")
                    dismissLoadingView()
                    Toast.makeText(applicationContext, e.message, Toast.LENGTH_LONG).show()
                }

                override fun onComplete() {//Step 4
                    dismissLoadingView()
                }
            })
    }

    private var loadingView: ProgressDialog? = null
    private fun showLoadingView() {
        loadingView = ProgressDialog(this)
        loadingView?.setMessage("Image loading ...")
        loadingView?.show()
    }

    private fun dismissLoadingView() {
        loadingView?.dismiss()
        loadingView = null
    }

    private fun ensureDisposed() {
        if (mDisposable?.isDisposed == false && isFinishing) {
            mDisposable?.dispose()
        }
    }

    private fun getRemoteImage(url: String): Bitmap? {
        val conn = URL(url).openConnection() as HttpURLConnection
        conn.connectTimeout = 5000
        if (conn.responseCode == HttpURLConnection.HTTP_OK) {
            return BitmapFactory.decodeStream(conn.inputStream)
        }
        return null
    }

    private fun watermark(bitmap: Bitmap?): Bitmap? {
        val config = bitmap?.config ?: Bitmap.Config.ARGB_8888
        val bmp = bitmap?.copy(config, true) ?: return null
        val canvas = Canvas(bmp)
        val mark = "RxJava WaterMark"
        val startX = 88F
        val startY = 88F
        val paint = Paint()
        paint.textSize = 88F
        paint.color = Color.RED
        paint.isDither = true //获取更清晰的图像采样
        paint.isFilterBitmap = true //过滤一些
        canvas.drawText(mark, startX, startY, paint)
        return bmp
    }

    private fun updateImage(image: Bitmap?) {
        findViewById<ImageView>(R.id.image).setImageBitmap(image)
    }

    //使用compose()操作符 封装一些业务 使其更紧凑
    fun <U> transformer(): ObservableTransformer<U, U> {
        return ObservableTransformer<U, U> { upstream ->
            upstream.subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
            //.map {} 做其它业务
        }
    }

}
```

## 2、进阶操作 flatMap throttleFirst create

``` kotlin

package com.abala.rx

import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.util.Log
import android.view.View
import android.widget.Button
import com.abala.rx.api.NetApi
import com.abala.rx.bean.ProjectList
import com.abala.rx.bean.ProjectTree
import com.abala.rx.bean.Tree
import com.abala.rx.net.NetUtil
import com.abala.rx.op.ObservableClick
import com.jakewharton.rxbinding2.view.RxView
import io.reactivex.Observable
import io.reactivex.ObservableTransformer
import io.reactivex.Observer
import io.reactivex.android.schedulers.AndroidSchedulers
import io.reactivex.disposables.Disposable
import io.reactivex.schedulers.Schedulers
import java.util.concurrent.TimeUnit

const val TAG = "RxActivity"

class RxActivity : AppCompatActivity() {
    lateinit var api: NetApi
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_rx)
        api = NetUtil.buildRetrofit().create(NetApi::class.java)
        val b = findViewById<Button>(R.id.op_custom)
        onClickOpCustom(b)
    }

    private val observerTree = object : Observer<ProjectTree> {
        override fun onSubscribe(d: Disposable) {//Step 1
            Log.i(TAG, "onSubscribe $d")
        }

        override fun onNext(t: ProjectTree) {//Step 3 normal
            Log.i(TAG, "onNext $t")
        }

        override fun onError(e: Throwable) {//Step 3 abnormal
            Log.i(TAG, "onError $e")
        }

        override fun onComplete() {//Step 4
            Log.i(TAG, "onComplete")
        }
    }

    fun onClickTree(v: View) {
        api.getProjectTree()//Step 2
            .subscribeOn(Schedulers.io())//给上一步分配异步线程
            .observeOn(AndroidSchedulers.mainThread())//给下一步分配AndroidUI主线程
            .subscribe(observerTree)
    }

    fun onClickList(v: View) {
        val disposable = api.getProjectList(1, 294)
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribe {//实现 Consumer 实现 accept w
                Log.i(TAG, "accept $it")
            }
    }

    //使用compose()操作符 封装一些业务 使其更紧凑
    fun <U> transformer(): ObservableTransformer<U, U> {
        return ObservableTransformer<U, U> { upstream ->
            upstream.subscribeOn(Schedulers.io())
                .observeOn(AndroidSchedulers.mainThread())
            //.map {} 做其它业务
        }
    }
    //多接口依赖调用，代码层层嵌套
    fun onClickShake(v: View) {
        Log.i(TAG, "v  $v")
        val d = RxView.clicks(v)
            .throttleLast(2, TimeUnit.SECONDS)
            .subscribe {
                api.getProjectTree()
                    .compose(transformer())
                    .subscribe { projectTree: ProjectTree? ->
                        projectTree?.data?.forEach { tree: Tree ->
                            api.getProjectList(1, tree.id)
                                .compose(transformer())
                                .subscribe { projectList: ProjectList? ->
                                    Log.i(TAG, "onClickShake accept $projectList")
                                }
                        }
                    }
            }
    }

    //flatMap 操作的使用 ，规避代码层层嵌套
    fun onClickFlatMap(v: View) {
        Log.i(TAG, "onClickFlatMap v $v")
        val disposable = RxView.clicks(v)
            .throttleFirst(1, TimeUnit.SECONDS)
            .observeOn(Schedulers.io())//给下面切换异步线程
            .flatMap { api.getProjectTree() }//拿到主要数据
            .flatMap { Observable.fromIterable(it.data) }//遍历列表，每遍历一次，下面的代码会执行一遍
            .flatMap { api.getProjectList(1, it.id) }//拿到一个列表中的信息
            .observeOn(AndroidSchedulers.mainThread())//给下面切换UI线程
            .subscribe {
                Log.i(TAG, "onClickFlatMap accept $it")
            }
    }

    fun onClickImage(v: View) {
        startActivity(Intent(this, ImageActivity::class.java))
    }

    //背压 ObservableEmitter 发射的任务太多，后续无法及时处理导致的内存增长
    //原始的create操作符
    fun origin() {
        val disposable = Observable
            .create<String> {
                it.onNext("from create source")
                it.onError(Throwable("error"))
            }
            .map { 111 }
            .subscribe{

            }
    }

    //自定义操作符的使用
    private fun onClickOpCustom(v: View) {
        Log.i(TAG, "onClickOpCustom $v")
        val d = ObservableClick.click(v)
            .throttleFirst(1, TimeUnit.SECONDS)//1秒之内的点击操作只向下发送一次
            .map { 123 }
            .subscribe(object : Observer<Any> {
                override fun onSubscribe(d: Disposable) {
                    Log.i(TAG, "onSubscribe")
                }

                override fun onNext(t: Any) {
                    Log.i(TAG, "onNext $t")
                }

                override fun onError(e: Throwable) {
                    Log.i(TAG, "onError")
                }

                override fun onComplete() {
                    Log.i(TAG, "onComplete")
                }

            })
    }

}
```

## 3、自定义操作符
``` kotlin
package com.abala.rx.op

import android.os.Looper
import android.util.Log
import android.view.View
import io.reactivex.Observable
import io.reactivex.Observer
import io.reactivex.android.schedulers.AndroidSchedulers
import io.reactivex.disposables.Disposable
import java.util.concurrent.atomic.AtomicBoolean

//实现控件防暴击的自定义Rx操作符，使用方法方法click(v: View)
class ObservableClick(private var v: View) : Observable<Any>() {
    companion object {
        const val TAG = "ObservableClick"

        @JvmStatic
        fun click(v: View): Observable<Any> = ObservableClick(v)
    }

    //继续向下流转的对象，没有特殊指明用Any
    private val e = Any()

    //订阅设置点击事件监听
    override fun subscribeActual(observer: Observer<Any>?) {
        val wrapper = OnClickListenerWrapper(v, observer)
        observer?.onSubscribe(wrapper)
        v.setOnClickListener(wrapper)
        Log.i(TAG, "<<< subscribeActual")
    }

    //点击事件包装类
    inner class OnClickListenerWrapper(
        private var v: View,
        private var observer: Observer<Any>?
    ) :
        View.OnClickListener, Disposable {
        //记录是否处理
        private val isDisposable = AtomicBoolean()
        override fun onClick(v: View?) {
            Log.i(TAG, "<<< onClick $isDisposed")
            //事件向下流转
            if (!isDisposed) {
                observer?.onNext(e)
            }
        }

        //dispose 后 点击监听事件置空
        override fun dispose() {
            Log.i(TAG, "<<< dispose ")
            if (isDisposable.compareAndSet(false, true)) {
                if (Looper.myLooper() == Looper.getMainLooper()) {
                    v.setOnClickListener(null)
                } else {
                    AndroidSchedulers.mainThread().scheduleDirect {
                        v.setOnClickListener(null)
                    }
                }
            }
        }

        override fun isDisposed(): Boolean = isDisposable.get()
    }
}
```

## 4、辅助类Retrofit

``` kotlin
package com.abala.rx.api

import com.abala.rx.bean.ProjectList
import com.abala.rx.bean.ProjectTree
import io.reactivex.Observable
import retrofit2.http.GET
import retrofit2.http.Path
import retrofit2.http.Query

interface NetApi {

    // IO 耗时操作
    @GET("project/tree/json")
    fun getProjectTree(): Observable<ProjectTree>

    // IO 耗时操作
    /**
     * 请求接口 project/list/1/json/?cid=294
     * 两个变量 1 和 294
     * 第一个变量定义{pageIndex} 接口参数 @Path("pageIndex") pageIndex: Int
     * 第二个变量接口参数 @Query("cid") cid: Int
     */
    @GET("project/list/{pageIndex}/json")
    fun getProjectList(
        @Path("pageIndex") pageIndex: Int,
        @Query("cid") cid: Int
    ): Observable<ProjectList>
}

package com.abala.rx.net

import com.facebook.stetho.okhttp3.StethoInterceptor
import com.google.gson.Gson
import okhttp3.OkHttpClient
import retrofit2.Retrofit
import retrofit2.adapter.rxjava2.RxJava2CallAdapterFactory
import retrofit2.converter.gson.GsonConverterFactory
import java.util.concurrent.TimeUnit

object NetUtil {
    
    private const val TIME_OUT_IN_MS = 10000L
    private const val HOST = "https://xxx/"
    var baseUrl = HOST
    fun buildRetrofit(): Retrofit {
        val client = OkHttpClient
            .Builder()
            .addNetworkInterceptor(StethoInterceptor())
            .connectTimeout(TIME_OUT_IN_MS, TimeUnit.MILLISECONDS)
            .readTimeout(TIME_OUT_IN_MS, TimeUnit.MILLISECONDS)
            .writeTimeout(TIME_OUT_IN_MS, TimeUnit.MILLISECONDS)
            .build()//OkHttp客户端配置
        return Retrofit
            .Builder()
            .baseUrl(baseUrl)
            .client(client)//OkHttp客户端
            .addConverterFactory(GsonConverterFactory.create(Gson()))//json解析工具
            .addCallAdapterFactory(RxJava2CallAdapterFactory.create())//RxJava处理工具
            .build()
    }
}

```

## 5、多api连续请求 操作符：doOnNext

``` kotlin
    //多api连续请求，比如注册并登录业务
    fun regAndLogin() {
        val api = NetUtil
            .buildRetrofit()
            .create(LoginApi::class.java)

        api.reg(RegRequest())//请求注册
            .subscribeOn(Schedulers.io())//给上面分配异步线程
            .observeOn(AndroidSchedulers.mainThread())//给下面分配UI线程
            .doOnNext {//更新注册结果的UI
            }
            .observeOn(Schedulers.io())//给下面分配异步线程
            .flatMap {//请求登录
                api.login(LoginRequest())
            }
            .observeOn(AndroidSchedulers.mainThread())//给下面分配UI线程
            .subscribe(object : Observer<LoginResponse> {
                override fun onSubscribe(d: Disposable) {//更新开始注册UI

                }

                override fun onNext(t: LoginResponse) {//更新开始登录UI
                }

                override fun onError(e: Throwable) {
                }

                override fun onComplete() {//结束
                }

            })
    }

package com.abala.rx.api

import io.reactivex.Observable
import retrofit2.http.Body

interface LoginApi {
    fun reg(@Body request: RegRequest): Observable<RegResponse>
    fun login(@Body request: LoginRequest): Observable<LoginResponse>
}

class RegRequest {}
class RegResponse {}
class LoginRequest {}
class LoginResponse {}


```
