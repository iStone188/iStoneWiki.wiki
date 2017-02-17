
### 为什么要使用自动打包工具？

项目在进入测试阶段后，产品和测试都会介入。此时，每修改一个问题或者几个问题，都要打包给测试或者产品，我们都要clean->build->archive->ipa->通知测试。而且使用xcode打包时，clean build archive可以一气呵成，但生产ipa时需要操作好几步，我们都要时刻盯着这个过程，费时又费力。如果有一个工具能帮我们完成这一系列繁琐的步骤，起步快哉？

### 准备工作

确认本机装有xcode和python，默认情况下装有Python。 可通过下列方式检验。


xcodebuild -version


Xcode 8.2

Build version 8C38


python --version

Python 2.7.10

### xcode控制台命令

xcode 控制台命令基本都是以 xcodebuild 开头的介绍几个简单的命令，大家可以在命令行试试。

xcodebuild -version 查看xcode的版本号和build的版本号

xcodebuild -showsdks 显示当前系统的SDK、及其版本

xcodebuild -list 先 cd 到工程目录下执行此命令 显示target Schemes 等

## 方式一 （使用xcodebuild 和 xcrun）

### 没有使用 cocoaPods 项目的编译

如果你的项目是普通的项目没有使用cocoaPods 那么 cd 到工程目录下直接执行 xcodebuild build ，就会自动编译了 参数都是默认 默认build release。
你也可以指定 xcodebuild -configuration debug build build的时候会在你工程目录下生成一个build文件夹，build/Release-iphoneos/xx.app
就是一会打包成ipa需要的文件。 第一次build速度会比较慢，要把编译环境拉下来，不要删除build文件夹，以后build 速度就会变快。

### 使用了 cocoaPods 项目的编译

如果使用了cocoaPods , 编译的时候就比较麻烦了 ，首先还是 cd 到项目目录 。但是你要指定编译文件和 scheme
而且还要指定build后build文件夹的位置，如果位置找不到，后面怎么自动打包ipa？。

命令大概是这样的：
xcodebuild -workspace xxx.xcworkspace -scheme 你的scheme -configuration debug -derivedDataPath 指定路径 ONLY_ACTIVE_ARCH=NO
这样就能正常编译并把build指定到我们想要去的目录

### 打包ipa

打包ipa只要上面路径对了，打包指定从.app 文件的路径 ， 打包到你指定地方就行了。

命令：
xcrun -sdk iphoneos PackageApplication -v 这里填.app的路径 -o 指定存放ipa路径/文件名.ipa

### 总结(对上述自动打包)

1、xcodebuild -project xxx.xcodeproj -target targetname -configuration Release -sdk iphoneos

或者

xcodebuild -workspace xxx.xcworkspace -scheme schemename -configuration Release -sdk iphoneos


2、使用xcrun

xcrun -sdk iphoneos -v PackageApplication ./build/Release-iphoneos/xxx.app -o ~/Desktop/xxxipa


## 方式二（使用xcodebuild）

先生成 .xcarchive 再导出 .ipa

1、xcodebuild archive -workspace xxx.xcworkspace -scheme xxx -configuration Release -archivePath "~/Desktop/xxx.xcarchive"

或

xcodebuild -project xxx.xcodeproj -target targetname -configuration Release -sdk iphoneos

2、xcodebuild -exportArchive -archivePath archive包存储路径 -exportPath ipa包存储路径 -exportOptionsPlist 描述文件名称

## 将自动打包命令脚本化(Python)  

[python脚本实现](https://github.com/iStone188/iStoneWiki)

[参考一](http://stonedu.site/2016/08/17/iOS-本地打包工具/)

[参考二](http://www.jianshu.com/p/2d1c6fdc88f2)

[参考三](http://www.jianshu.com/p/722adedaa3bf)

[参考四](http://blog.csdn.net/baidu_31683691/article/details/53099020)

[参考五](http://www.jianshu.com/p/a4d6cb4ab7a2)

[参考六](http://www.jianshu.com/p/97c97c2ec1ca)

[参考七](http://www.cnblogs.com/lvyinbentengzhe/p/5406821.html)

[参考八](http://liumh.com/2015/11/25/ios-auto-archive-ipa/#overview-about-xcodebuild)

[参考九](http://www.jianshu.com/p/88d9f2e57004)

以上都是写的非常不错的关于自动打包的文章，都很详细，哈哈，我只是搬运一下咯。

## 遇到过的坑

1、Python 语法很严谨，注意tab 和 空格、括号、脚本代码对其 的使用

2、方式二 使用了 -exportOptionsPlist 这个plist文件，

    method的可选值为:app-store, package, ad-hoc, enterprise, development, and developer-id

3、xcode8可以使用自动管理证书，这里一定注意在打enterprise、ad-hoc、app-store 包时使用的证书和描述文件。 若使用自动管理：打包时会默认选取配置文件为 iOS Team Provisioning Profile的文件，此时exportOptionsPlist 配置会失效，当时我就遇到了这样的坑。 若使用手动管理：这就需要去Build Settings 选择对应的配置文件和证书，然后在执行py脚本。

4、在Developer开发者中心，若更改了配置文件的Name，可能会导致在Xcode Acoounts->View Details 中无法下载

5、[详解Shell脚本实现iOS自动化编译打包提交](http://www.jianshu.com/p/bd4c22952e01)

这篇文章极力推荐看看！！！