## 1、静态加载
> 派生自Fragment类，重写onCreateView方法，在容器activity的布局中以< fragment />的标签指定fragment的全限类名。
``` kotlin
package com.abala.architect.up.fragment

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import com.abala.architect.R

class StaticsFragment : BaseFragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        //设置静态Fragment的布局
        return inflater.inflate(R.layout.fragment_statics, container, false)
    }
}

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <fragment
        android:id="@+id/fragment_statics"
        android:name="com.abala.architect.up.fragment.StaticsFragment"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

> 动态fragment
``` koltin
package com.abala.architect.up.fragment

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.fragment.app.Fragment
import com.abala.architect.R

class StaticsFragment : Fragment() {
    /**
    初次显示
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onInflate
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onAttach
    2021-01-19 20:53:06.205 26785-26785/com.abala.architect I/BaseFragment: onCreate
    2021-01-19 20:53:06.245 26785-26785/com.abala.architect I/BaseFragment: onViewCreated
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onActivityCreated
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onViewStateRestored
    2021-01-19 20:53:06.278 26785-26785/com.abala.architect I/BaseFragment: onStart
    2021-01-19 20:53:06.280 26785-26785/com.abala.architect I/BaseFragment: onResume
    HOME
    2021-01-19 20:55:15.285 26785-26785/com.abala.architect I/BaseFragment: onPause
    2021-01-19 20:55:16.139 26785-26785/com.abala.architect I/BaseFragment: onStop
    2021-01-19 20:55:16.141 26785-26785/com.abala.architect I/BaseFragment: onSaveInstanceState
    再次进入
    2021-01-19 20:55:33.674 26785-26785/com.abala.architect I/BaseFragment: onStart
    2021-01-19 20:55:33.675 26785-26785/com.abala.architect I/BaseFragment: onResume
    BACK
    2021-01-19 20:55:43.518 26785-26785/com.abala.architect I/BaseFragment: onPause
    2021-01-19 20:55:44.324 26785-26785/com.abala.architect I/BaseFragment: onStop
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDestroyView
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDestroy
    2021-01-19 20:55:44.325 26785-26785/com.abala.architect I/BaseFragment: onDetach
     */
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        //设置静态Fragment的布局
        return inflater.inflate(R.layout.fragment_statics, container, false)
    }
}
```
## 2、动态加载

> 通过supportFragmentManager添加，移除，替代，入栈，弹出等操作
``` koltin
package com.abala.architect

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import androidx.fragment.app.commit
import com.abala.architect.up.fragment.DynamicFragment

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        //判空防止activity重建重复添加fragment
        if (savedInstanceState == null) {
            val tag = "Dynamic"
            supportFragmentManager.commit {
                val fragment = DynamicFragment()

                //通过arguments传递数据
                val data = Bundle()
                data.putString("info", "From activity text.")
                fragment.arguments = data

                //隐藏前一个fragment
                //hide(fragment)

                //注意add与replace 有多个fragment时两种不要混合使用，replace会先移除容器中的所有fragment
                add(R.id.fragment_container, fragment, tag)
                //实现BACK键回退上一个Fragment,要添加到回退栈
                addToBackStack(tag)
                //对应addToBackStack的退出方法
                //supportFragmentManager.popBackStack()
                //supportFragmentManager.popBackStack(tag,1)

                //remove前要做判断空值与added
                //if ((fragment != null) && fragment.isAdded) {
                //    remove(fragment)
                //}
            }
            //查找fragment的两种方法
            //supportFragmentManager.findFragmentById(R.id.fragment_statics)
            //supportFragmentManager.findFragmentByTag("")
            //fragment 嵌套 回退问题 使用navigation 管理fragment
        }
    }
}

```
> 动态fragment
``` koltin
package com.abala.architect.up.fragment

import android.content.Intent
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import com.abala.architect.R
import kotlinx.android.synthetic.main.fragment_dynamic.*

//不要写带参数的构造函数，Activity发生重建时恢复时只会调用无参构造函数
class DynamicFragment : BaseFragment() {
    /**
    首次进入
    2021-01-19 21:17:18.462 29816-29816/com.abala.architect I/BaseFragment: onAttach
    2021-01-19 21:17:18.462 29816-29816/com.abala.architect I/BaseFragment: onCreate
    2021-01-19 21:17:18.465 29985-29985/com.abala.architect I/BaseFragment: onCreateView
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onViewCreated
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onActivityCreated
    2021-01-19 21:17:18.465 29816-29816/com.abala.architect I/BaseFragment: onViewStateRestored
    2021-01-19 21:17:18.466 29816-29816/com.abala.architect I/BaseFragment: onStart
    2021-01-19 21:17:18.469 29816-29816/com.abala.architect I/BaseFragment: onResume
    HOME
    2021-01-19 21:17:26.494 29816-29816/com.abala.architect I/BaseFragment: onPause
    2021-01-19 21:17:27.260 29816-29816/com.abala.architect I/BaseFragment: onStop
    2021-01-19 21:17:27.263 29816-29816/com.abala.architect I/BaseFragment: onSaveInstanceState
    再次进入
    2021-01-19 21:17:31.916 29816-29816/com.abala.architect I/BaseFragment: onStart
    2021-01-19 21:17:31.921 29816-29816/com.abala.architect I/BaseFragment: onResume
    BACK
    2021-01-19 21:17:35.852 29816-29816/com.abala.architect I/BaseFragment: onPause
    2021-01-19 21:17:36.598 29816-29816/com.abala.architect I/BaseFragment: onStop
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDestroyView
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDestroy
    2021-01-19 21:17:36.603 29816-29816/com.abala.architect I/BaseFragment: onDetach
     *
     */
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        super.onCreateView(inflater, container, savedInstanceState)
        val v: View? = inflater.inflate(R.layout.fragment_dynamic, container, false)
        return v ?: super.onCreateView(inflater, container, savedInstanceState)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        //arguments授受来自activity的数据
        info.text = arguments?.getString("info")
        info.setOnClickListener {
            startActivity(Intent(activity, ContainerActivity::class.java))
        }
    }
}
```
## 3、activity重建时用来缓存数据

> 设置retainInstance 为true,使fragment非中断保存，fragment会跳过onDestroy直接进行onDetach（界面消失、对象还在），而fragment重建时，也会跳过onCreate，而onAttach和onActivityCreated还是会被调用。需要注意的是，要使用这种操作的fragment不能加入backStack后退栈中。并且，被保存的fragment实例不会保持太久，若长时间没有容器承载它，也会被系统回收掉的。

``` koltin
package com.abala.architect.up.fragment

import android.graphics.Bitmap
import android.os.Bundle
//StoreFragment作为activity发生重建后保存数据
class StoreFragment : BaseFragment() {
    //需要保存的数据
    var cacheImage: Bitmap? = null
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        //设置非中断保存
        retainInstance = true
    }
}
```

> 使用Fragment常见问题

> * 1、问题：getActivity()报空指针错误。
原因：如在执行异步任务通过handler发送消息回fragment时执行代码，已进入其它界面。
方案：在onAttach方法保存Activity，注意activity的释放，防止内存泄漏。

> * 2、问题：Can not perform this action after onSaveInstanceState错误。
原因：FragmentTransaction.commit()在onSaveInstanceState(outState: Bundle)后执行报错。
方案：避免在子线程执行commit操作，不要在onSaveInstanceState之后调用commit。

> * 3、问题：Fragment重叠。
原因：activity发生重建时，会重走onCreate方法。如果使用add方法，系统的恢复机制也会使用add方法，fragment会add两次。
方案：在add之前判断SaveInstanceState为空时add,或者使用replace代替add方法，开发者选项，不保留活动，可以模拟界面重建。