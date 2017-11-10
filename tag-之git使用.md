tag 用于创建一个标签，用于在开发阶段，某个阶段的完成，创建一个版本，在开发中都会使用到，可以创建一个tag来指向软件开发中的一个关键时期，比如版本号更新的时候可以创建Version1.0， Version2.0 之类的标签，这样在以后回顾的时候会比较方便。

tag 基本操作：查看tag、创建tag、验证tag、共享tag。

1、查看tag
git tag  ：列出所有tag。 这样列出的tag是按字母排序的，和创建时间没关系。如果只是想看某些tag的话，可以加限定： git tag -l version1.*  这样就只会列出1.几的版本。

2、创建tag
git tag version1.0  (git tag 1.0)         :创建轻量级tag。 
git tag -a version1.0 -m "first version"  :带有信息的tag。
git tag -s version1.0 -m "first version"  :带有签名的tag。
