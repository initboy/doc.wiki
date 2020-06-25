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

## 10. Binder
> 进程间的通信机制  
Binder -> /dev/Binder驱动
Binder.java -> IBinder的实现：具备跨进程的能力  
getprop dalvik.vm.heapsize 查询进程分配的内存
优点：防止OOM,隔离作用  

> Linux 一切皆文件  
Linux 的通信机制：Socket,共享内存，管道，命名管道  
内存划分：用户空间（隔离），内核空间（共享）  
寻址空间：0-47位，48-63位为0是用户空间，为1为内核空间

> 数据发送方->copy_form_user 内核地址空间-> 物理空间<- mmap数据接收方：进程地址空间  
APT -> AIDL 工具生成代码
通信：接收，发送

## 11. Webview 
> 独立module,组件化

> webview 包含WebChromeClient ，WebviewClient,WebviewSetting,JavascriptInterface  
命令模式

## 12. loC 与DI 依赖注入
> Java 注解 与动态代理