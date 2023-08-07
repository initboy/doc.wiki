#  一、缘起
> 使用命令行操作 Linux 文件系统

> Ubuntu 20.04  安装AS https://blog.csdn.net/wowocpp/article/details/118993286
# 二、常用命令

## 查询

- df -T 分区空间使用率 disk free
- tree -L 1 /home 一层目录结构
  - bin 二进制可执行文件
  - boot 启动系统的文件
  - dev 设备文件
  - etc 系统配置文件
  - lib 共享库文件
  - media 挂载的媒体文件
  - mnt 挂载的移动设备文件
  - opt 安装的软件
  - proc 系统当前正在运行的进程信息
  - root 系统用户主目录
  - sbin 系统管理的必须程序
  - srv 系统管理的必须程序
  - sys 全局设备文件
  - tmp 临时文件
  - usr 任意的文件
  - var 长度可变的文件，例如日志文件。
- pwd 当前目录
- cd /etc 改变目录 Change Directory
- which/whereis cd 工具的目录
- file some.txt 文件的类型
- ls -alh 列出当前目录下的文件信息 a 所有 l 详细信息 h 合适的单位
- ls /home -l 列出指定目录下的文件信息

## 搜索
- find /home -name work.txt 搜索指定目录下指定名称的文件

## 查看文件内容
- cat tmp.log 显示文件全部内容
- head tmp.log 显示文件头部信息
- tail tmp.log 显示文件尾部信息
- more -ds -10 /keyword tmp.log 按页显示文件内容 可搜索
- **less -mN tmp.log** 可上下滚动显示文件内容 
> 输入/keyword 可搜索  按u 上飜半页 d下翻半页 n下一个 鼠标流动内容

## 符号连接

- touch tmp.log 创建文本文件
- echo "content" > tmp.log 覆盖文件内容
- echo "append text" >> tmp.log 追加文件内容
- cat tmp.log 打印全部文件内容
- ln tmp.log hard.log 创建tmp.log的硬连接
- ln -s tmp.log soft.log 创建tmp.log的软连接
> 写入tmp.log soft.log hard.log的内容 打开三个文件都是相同的内容
- rm tmp.log 删除源文件 
> 软连接soft.log 将失效，无法再查看到内容，而hard.log硬连接依然可以查看内容
- rm -rf soft.log 删除软连接文件
- rm -rf ./soft.log 删除软连接目录，不删除其内容
- rm -rf ./soft.log/ 删除软连接目录，同时删除其内容


## 文件权限
- drwxr-xr-x
> 第1位指文件类型：-bcdlps
- -指文本文件或可执行文件
- b指块文件
- c指设备文件
- d指目录文件
- l指符号链接，像Windows的快捷方式
- p指一个管道，用于通讯
- s指套接字，用于通讯

> 第2-10位指权限 2-4位用户权限 5-7位用户组权限 8-10其它用户权限 ：rwx
- r 读权限
- w 写权限
- x 执行权限
> 使用 chmod 用户（a/u/g/o）+/- 权限（rwx） 文件名 命令格式来操作文件权限 change mode
- chmod u-x test.txt 为test.txt文件去掉用户的可执行权限
  - a 所有用户
  - u 用户
  - g 用户组
  - o 其它用户
- chmod 777 test.txt，代表所有用户都用于对 test.txt 文件的最大操作权限
  - 0 无权限
  - 1 执行权限
  - 2 写权限
  - 4 读权限
- folder sudo chmod -R 777 apps

