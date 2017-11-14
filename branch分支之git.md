1、创建本地分支
git branch 分支名， 例如：git branch mybranch

2、切换本地分支
git checkout 分知名， 例如从master切换到分支： git checkout mybranch

3、远程分支就是本地分支push到服务器上。比如master就是一个最典型的远程分支（默认）。
git push origin mybranch

4、远程分支和本地分支需要区分好，所以，从服务器上拉取特定分支的时候，需要指定远程分支的名称。
git checkout --track origin/mybranch

5、提交分支数据到远程服务器
git push origin <local_branch_name>:<remote_branch_name>
例如：git push origin mybranch:mybranch ， 已办当前如果不在该分支时，使用这种方式提交。如果当前在该mybranch分支下，也可以直接提交： git push origin mybranch

6、删除远程分支
git push origin :develop

/***************************************/
7、从已有的分支创建新的分支，创建一个dev分支
git checkout -b dev

8、创建完可以查看一下，分支已经切换到dev
git branch 
    *dev
     master
9、提交该分支到远程仓库
git push origin dev

10、测试从远程获取dev
git pull origin dev
或者：如果用命令行，运行git fetch， 就可以将远程分支信息获取到本地，再运行 git checkout -b local-branchname origin/remote_branchname  就可以将远程分支映射到本地命名为local-branchname  的一分支

11、我觉得现在重要的就是设置git push,pull默认的提交获取分支,这样就很方便的使用git push 提交信息或git pull获取信息
git branch --set-upstream-to=origin/dev
取消对master的跟踪， git branch --unset-upstream master

12、现在随便修改一下工程文件的内容,然后git commit ,git push,之后就可以直接提交到远程的dev分支中,而不会是master