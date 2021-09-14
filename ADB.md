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

# 三、脚本

## 抓取应用打开过的SDCard的文件
``` python
# coding: utf-8
import os
import re

sdcard = "/storage/emulated/0"
android_data = "/storage/emulated/0/Android/data"
pkg_name = "com.tencent.qqpimsecure"
cmd_root = "adb root"
cmd_ps = "adb shell ps |grep %s"
cmd_fd = "adb shell ls -alh /proc/%s/fd |grep /storage/emulated/0"
cmd_pkg = "adb shell dumpsys window |grep mCurrentFocus.*/.*"
feature_dir = "%s|%s"
save_file = "residue_info.txt"

def getPids(pkg_name):
    cmd = cmd_ps % pkg_name
    result = os.popen(cmd)
    pids = []
    for line in result:
        pid = re.split("\s+",line)[1]
        pids.append(pid)
    result.close()
    return pids
    
def getFd(pkg_name):
    os.popen(cmd_root)
    pids = getPids(pkg_name)
    fds = []
    for pid in pids:
        cmd = cmd_fd % pid
        result = os.popen(cmd)
        for line in result:
            if android_data not in line:
                fd = re.split("\s+",line)
                feature = fd[-2].replace(sdcard,"")
                feature = feature_dir % (feature,pkg_name)
                fds.append(feature)
        result.close()
        return fds
        
def getPkgName():
    result = os.popen(cmd_pkg)
    pkg = ""
    for line in result:
        if "/" in line:
            pkg = re.split("\s+",line)[-2]
            pkg = re.split("/",pkg)[0]
            break
    result.close()
    return pkg

def saveFeature():
    pkg_name = getPkgName()
    fds = getFd(pkg_name)
    fp = open(save_file,"a+")
    for fd in fds:
        fp.write("\n")
        fp.write(fd)
        print("find >>> %s." % fd)
    fp.close()
    print("found %s feature(s)." % len(fds))
    
saveFeature()
```