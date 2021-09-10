# 一、缘起
> 通过adb调试应用，查看系统信息

# 二、命令

## 查询
### adb shell am monitor 正在运行的包信息 按q退出
### adb shell pm 安装包信息
- pm list packages 所有包
- pm list packages -d 禁用包
- pm list packages -e 启用包
- pm list packages -3 第三方包
- pm list packages -i 安装源
- pm list packages -u 未安装（待定）
- pm list packages -f apk路径
- pm list packages -3 "qq" 搜索引号内容的包名信息

### 进程信息
- adb shell ps 所有进程信息
- adb shell ps|grep "qq" 搜索引号内容的进程信息

## 操作
### adb install apk_path 安装应用
### adb uninstall package_name 卸载应用
### adb shell kill -9 pid 杀进程号pid的进程
### adb shell am force-stop package_name 杀包名package_name的所有进程