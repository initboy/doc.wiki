# 一、缘起
## 解决Fragment的跳转问题，ViewPager套用的Fragment不太适用。[官网地址](https://developer.android.google.cn/jetpack/androidx/releases/navigation?hl=zh_cn)

# 二、用法

## 1. dependencies

``` groovy

    def nav_version = "2.3.5"

    // Kotlin
    implementation "androidx.navigation:navigation-fragment-ktx:$nav_version"
    implementation "androidx.navigation:navigation-ui-ktx:$nav_version"

    // Feature module Support
    implementation "androidx.navigation:navigation-dynamic-features-fragment:$nav_version"

    //material
    implementation 'com.google.android.material:material:1.2.1'
```
## 2. 准备各个fragment

``` groovy

    //kotlinx.android.synthetic不再是一个推荐的做法。使用viewBinding或者dataBinding 替代
    dataBinding {
        enabled true
    }
```

``` kotlin

package com.abala.nav.fragment

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.annotation.LayoutRes
import androidx.databinding.DataBindingUtil
import androidx.databinding.ViewDataBinding
import androidx.fragment.app.Fragment

abstract class BaseFragment<V : ViewDataBinding> : Fragment() {

    var binding: V? = null

    abstract val layoutId: Int
    abstract fun onViewCreated()

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        binding = DataBindingUtil.inflate(inflater, layoutId, container, false)
        return binding?.root ?: super.onCreateView(inflater, container, savedInstanceState)
    }

    override fun onDestroy() {
        super.onDestroy()
        binding = null
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        onViewCreated()
    }

}

package com.abala.nav.fragment

import androidx.navigation.Navigation
import com.abala.nav.R
import com.abala.nav.databinding.FragmentHomeBinding

class HomeFragment : BaseFragment<FragmentHomeBinding>() {

    override val layoutId: Int = R.layout.fragment_home

    override fun onViewCreated() {
        binding?.toSecond?.setOnClickListener {
            Navigation.findNavController(it).navigate(R.id.action_second)
        }
    }

}

package com.abala.nav.fragment

import androidx.navigation.Navigation
import com.abala.nav.R
import com.abala.nav.databinding.FragmentSecondBinding

class SecondFragment : BaseFragment<FragmentSecondBinding>() {

    override val layoutId: Int = R.layout.fragment_second

    override fun onViewCreated() {
        binding?.toHome?.setOnClickListener {
            //返回上一次的fragment
            Navigation.findNavController(it).navigateUp()
            //Navigation.findNavController(it).navigate(R.id.action_home)
        }
        binding?.toThird?.setOnClickListener {
            Navigation.findNavController(it).navigate(R.id.action_third)
        }

    }
}

package com.abala.nav.fragment

import androidx.navigation.Navigation
import com.abala.nav.R
import com.abala.nav.databinding.FragmentThirdBinding

class ThirdFragment : BaseFragment<FragmentThirdBinding>() {

    override val layoutId: Int = R.layout.fragment_third

    override fun onViewCreated() {
        binding?.toSecond?.setOnClickListener {
            Navigation.findNavController(it).navigate(R.id.action_second)
        }
    }
}

```


## 3. navigation_graph.xml 跳转关系

``` xml
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/navigation_graph.xml"
    app:startDestination="@id/fragment_home"><!--startDestination 第一个开始的fragment-->

    <!--fragment fragment id ， name fragment类-->
    <fragment
        android:id="@+id/fragment_home"
        android:name="com.abala.nav.fragment.HomeFragment"
        android:label="fragment_home"
        tools:layout="@layout/fragment_home">
        <!--action id 跳转id ， destination 跳转到的目标fragment-->
        <action
            android:id="@+id/action_second"
            app:destination="@id/fragment_second" />
    </fragment>

    <fragment
        android:id="@+id/fragment_second"
        android:name="com.abala.nav.fragment.SecondFragment"
        android:label="fragment_second"
        tools:layout="@layout/fragment_second">
        <action
            android:id="@+id/action_home"
            app:destination="@id/fragment_home" />
        <action
            android:id="@+id/action_third"
            app:destination="@id/fragment_third" />
    </fragment>
    <fragment
        android:id="@+id/fragment_third"
        android:name="com.abala.nav.fragment.ThirdFragment"
        android:label="fragment_third"
        tools:layout="@layout/fragment_third">
        <action
            android:id="@+id/action_second"
            app:destination="@id/fragment_second" />
    </fragment>
</navigation>
```

## 4. 跳转关系与View的绑定

``` xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">


    <!-- 通过配置menu设置跳转关系 NavigationUI.setupWithNavController绑定事件-->
    <com.google.android.material.bottomnavigation.BottomNavigationView
        android:id="@+id/bottom_navigation_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        app:itemTextColor="@color/design_default_color_primary"
        app:menu="@menu/bottom_navigation" />

    <!-- app:defaultNavHost="true" 拦截系统back键  app:navGraph设置跳转关系 -->
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/nav_host_fragment_container"
        android:name="androidx.navigation.fragment.NavHostFragment"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_above="@id/bottom_navigation_view"
        android:layout_alignParentTop="true"
        app:defaultNavHost="true"
        app:navGraph="@navigation/navigation_graph" />

</RelativeLayout>


<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <!--item id 要对应跳转关系中的fragment id 点击才会有跳转效果-->
    <item
        android:id="@+id/fragment_home"
        android:title="home" />
    <item
        android:id="@+id/fragment_second"
        android:title="second" />
    <item
        android:id="@+id/fragment_third"
        android:title="third" />

</menu>


```

``` kotlin

package com.abala.nav

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import androidx.navigation.fragment.NavHostFragment
import androidx.navigation.ui.NavigationUI
import com.google.android.material.bottomnavigation.BottomNavigationView

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        setNavHostFragment()
//        setNavHost()
    }

    //Method 1
//    override fun onSupportNavigateUp(): Boolean {
//        val host = supportFragmentManager.findFragmentById(R.id.nav_host_fragment_container)
//            ?: return false
//        return NavHostFragment.findNavController(host).navigateUp()
//    }

    //Method 2
    fun setNavHost() {
        val host = NavHostFragment.create(R.navigation.navigation_graph)
        supportFragmentManager
            .beginTransaction()
            .replace(R.id.nav_host_fragment_container, host)
            .setPrimaryNavigationFragment(host)
            .commit();
    }

    //Method 3 需要绑定底部工具栏则使用此方法
    fun setNavHostFragment() {
        val navigationView = findViewById<BottomNavigationView>(R.id.bottom_navigation_view)
        val host =
            supportFragmentManager.findFragmentById(R.id.nav_host_fragment_container) as? NavHostFragment
        val controller = host?.navController ?: return
        NavigationUI.setupWithNavController(navigationView, controller)
    }
}
```


