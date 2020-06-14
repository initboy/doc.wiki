# 笔记

## 1. Handler
> Handler , Message , MessageQueue , Looper

## 2. 屏幕适配
> layout 文件根布局，重写 onMessure 宽高等比缩放子view的LayoutParams

## 3. LeakCanary
> 依赖即可用，mergeManifest 注册ContentProvider,onCreate先于Application的onCreate  
> def leakVersion = "2.2"  
> debugImplementation "com.squareup.leakcanary:leakcanary-android:$leakVersion"  
> ReferenceQueue的使用  

## 4. MVVM
> 耗内存 维护方便

## 5. 网络
> 类型：单双工，半双工，全双工  
> 协议：http,https SSL  
> 加密：对称，非对称 CA 中间人 pin-set   
> DNS污染：手动设置DNS  

## 6. 进程保活
> 账户同步拉活  
> JobService 5s

