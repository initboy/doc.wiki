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
- 远程仓库简称及URL git remote -v
- 显示N个对象(blobs，树，标签和提交) git show 按q退出
- 提交日志 git log 按q退出
- 提交内容差异与次数 git log -p -2
- 提交日志带统计 git log --stat
- 提交日志一行显示 git log --pretty=oneline/short/full/fuller
- 提交日志定制显示 git log --pretty=format:"%h - %an , %ar : %s"
- 提交日志定制带图提示 git log --pretty=format:"%h - %an , %ar : %s" --graph
- 配置 git config --list

## 操作
- 克隆远程仓库 git clone url.git
- 初始化本地仓库 打开工程目录 git init
- 添加文件到下一次提交中，添加目录会递归遍历目录下所有文件,如果新增的文件没有提交，又做了修改，需要重新add. git add data.txt
- 提交 git commit -m 'init repos data txt'
- 跳过暂存直接提交 git commit -a -m 'jump stag option.'
- 比较没有暂存的修改 git diff git diff --cached/staged
- 移除 git rm data.txt
- 强制移除，不可恢复 git rm -f data.txt
- 移除缓存区 git rm --cached data.txt
- 移除一个目录下的txt文件 git rm b/\*.txt
- 重命名文件 git mv ca.txt cat.kt
- 最后一笔提交追加修改不改日志 git commit --amend --no-edit
- 最后一笔修改提交日志 windows git commit --amend 然后输入i ，修改完成后，esc -> :wq 保存退出
- 撤消暂存区某文件的修改 git reset HEAD data.txt
- 清理某个文件的修改，恢复到上次提交时的内容 git checkout -- data.txt
- 添加新的远程仓库 git remote add name url
- 重命名远程仓库 git remote rename old_name new_name
- 移除远程仓库 git remote rm name
- 抓取远程仓库本地没有的数据但不会合并到本地 git fetch remote_repos_name
- 抓取远程仓库文件并尝试合并到本地当前分支 git pull
- 推送提交到远程仓库 git push remote_name local_name

## 追加
- git add *
- git commit --amend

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



