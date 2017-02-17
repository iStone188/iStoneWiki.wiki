Xcode提供了一套构建打包的命令，就是xcodebuild和xcrun。xcodebuil将对应的项目打包成.app文件，xcrun将对应的.app文件转换为对应的.ipa文件。了解这两套命令可以查看对应的[xcodebuild官方文档](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/xcodebuild.1.html)和[xcrun官方文档](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/xcrun.1.html)，或者在终端输入man xcodebuild 及man xcrun命令，查看对应的man page。

xcodebuild命令:

NAME

    xcodebuild -- build Xcode projects and workspaces
SYNOPSIS

     xcodebuild [-project name.xcodeproj] [[-target targetname] ... | -alltargets]
                [-configuration configurationname] [-sdk [sdkfullpath | sdkname]]
                [action ...] [buildsetting=value ...] [-userdefault=value ...]

     xcodebuild [-project name.xcodeproj] -scheme schemename
                [[-destination destinationspecifier] ...] [-destination-timeout value]
                [-configuration configurationname] [-sdk [sdkfullpath | sdkname]]
                [action ...] [buildsetting=value ...] [-userdefault=value ...]

     xcodebuild -workspace name.xcworkspace -scheme schemename
                [[-destination destinationspecifier] ...] [-destination-timeout value]
                [-configuration configurationname] [-sdk [sdkfullpath | sdkname]]
                [action ...] [buildsetting=value ...] [-userdefault=value ...]

     xcodebuild -version [-sdk [sdkfullpath | sdkname]] [infoitem]


以xcodebuild -list 为例：

首先在终端中进入到项目所在的文件目录下，输入xcodebuild -list


Information about project "iStoneWork":


    Targets:
        iStoneWork

    Build Configurations:
        Debug
        Release

    If no build configuration is specified and -scheme is not passed then "Release" is used.

    Schemes:
        iStoneWork


会的到项目如下信息：Targets、Configurations、Schemes，这几项在xcodebuild 都能用到。

总结：

* 需要在包含name.xcodeproj的目录下执行xcodebuild命令，且如果该目录下有多个projects,那么需要使用-project指定需要build的项目

* 在不指定build的target的时候，默认情况下会build project下的第一个target

* 当build workspace时，需要同时指定-workspace 和 -scheme参数，scheme参数控制了哪些targets会被build以及以怎样的方式build。

* 诸如-list，-showBuildSettings, -showsdks的参数可以查看项目或者工程的信息，不会对build action造成任何影响。

1、xcodebuild -showsdks: 列出 Xcode 所有可用的 SDKs

2、xcodebuild -showBuildSettings: 查看当前工程 build setting 的配置参数，Xcode 详细的 build setting 参数参考官方文档 [Xcode Build Setting Reference](https://developer.apple.com/legacy/library/documentation/DeveloperTools/Reference/XcodeBuildSettingRef/0-Introduction/introduction.html)， 已有的配置参数可以在终端中以 buildsetting=value 的形式进行覆盖重新设置.

3、xcodebuild [-project name.xcodeproj] [[-target targetname] ... | -alltargets] build: 会 build 指定 project，其中 -target 和 -configuration 参数可以使用 xcodebuild -list 获得，-sdk 参数可由 xcodebuild -showsdks 获得，[buildsetting=value ...] 用来覆盖工程中已有的配置。可覆盖的参数参考官方文档 [Xcode Build Setting Reference](https://developer.apple.com/legacy/library/documentation/DeveloperTools/Reference/XcodeBuildSettingRef/0-Introduction/introduction.html), action... 的可用选项如下, 打包的话当然用 build，这也是默认选项。

build

Build the target in the build root (SYMROOT). This is the default action, and is used if no action is given.

analyze

Build and analyze a target or scheme from the build root (SYMROOT). This requires specifying a scheme.

archive

Archive a scheme from the build root (SYMROOT). This requires specifying a scheme.

test

Test a scheme from the build root (SYMROOT). This requires specifying a scheme and optionally a destination.

installsrc

Copy the source of the project to the source root (SRCROOT).

install

Build the target and install it into the target’s installation directory in the distribution root (DSTROOT).

clean

Remove build products and intermediate files from the build root (SYMROOT).

4、xcodebuild -workspace name.xcworkspace -scheme schemename build: build 指定 workspace，当我们使用 CocoaPods 来管理第三方库时，会生成 xcworkspace 文件，这样就会用到这种打包方式.