# 一、缘起
用于在ubuntu中的终端git操作。[教程](http://www.hechaku.com/git/git_showmingling.html)

![原理架构图](http://www.hechaku.com/uploads/allimg/c171030/150933564P20-5L34.jpg)
# 二、命令

## 查询
- 所有分支 git branch -a
- 本地分支 git branch
- 远程分支 git branch -r
- 当前分支状态 git status / git status -s
- 远程仓库 git remote show
- 显示N个对象(blobs，树，标签和提交) git show 按q退出
- 提交日志 git log 按q退出
- 配置 git config --list

## 操作
- 克隆远程仓库 git clone url.git
- 初始化本地仓库 打开工程目录 git init
- 添加文件到下一次提交中，添加目录会递归遍历目录下所有文件,如果新增的文件没有提交，又做了修改，需要重新add. git add data.txt
- 提交 git commit -m 'init repos data txt'
- 忽略 
```
# 忽略.a后缀的文件
*.a

# 忽略build目录
build/
 
# 忽略 doc目录下的txt文件
doc/*.txt

# 忽略 doc目录下及子目录下的txt文件
doc/**/*.txt

```



