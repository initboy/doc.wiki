# 笔记

## 1. Handler
> Handler , Message , MessageQueue , Looper

## 2. 屏幕适配
> layout 文件根布局，重写 onMessure 宽高等比缩放子view的LayoutParams:whidth,height,margin  
重写onLayout 等比 padding

## 3. LeakCanary
> 依赖即可用，mergeManifest 注册ContentProvider,onCreate先于Application的onCreate  
> def leakVersion = "2.2"  
> debugImplementation "com.squareup.leakcanary:leakcanary-android:$leakVersion"  
> ReferenceQueue的使用  

## 4. MVVM
> 优点：维护方便  
缺点：耗内存  

## 5. 网络
> 类型：单双工，半双工，全双工  
> 协议：http,https SSL  
> 加密：对称，非对称 CA 中间人 pin-set   
> DNS污染：手动设置DNS UnkownHostException   

## 6. 进程保活
> 账户同步拉活  
> JobService 5s

## 7. 万能的权限架构
> startPermissonActivity
> AspectJ  
面向切口编程

## 8. MVP + Jetpack
> BaseActivit<T presenter, V view>  
presenter observable  view boserver  
activity implements LifecycleOwner   
getLifecycle().addObserver(presenter)  

## 9. 设计模式
> 原则：  
单一职责  
开-闭原则  
里氏替代
> 门面模式：封装SDK
> 代理模式：抽象接口，接口程序（包含真实对象），实现接口的真实对象。


