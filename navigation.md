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

