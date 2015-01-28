### 1. add a branch for repo
git branch <new_branch_name> # create a new branch  
git checkout -b <new_branch_name> # create and checkout to new branch

### 2. remove untracked files
git clean -f # 删除 untracked files  
git clean -fd # 连 untracked 的目录也一起删掉  
git clean -nf # 在用上述 git clean 前，墙裂建议加上 -n 参数来先看看会删掉哪些文件，防止重要文件被误删

### 3. git fetch | git pull的区别  
http://blog.csdn.net/hudashi/article/details/7664457

### 4. 如何把已提交的commit从一个branch提交到另一个  
http://blog.csdn.net/wangjia55/article/details/8489748

### * git入门到精通简明手册  
http://www.ihref.com/read-16369.html

### * 见过最好的git入门教程
http://lostechies.com/joshuaflanagan/2010/09/03/use-gitk-to-understand-git/