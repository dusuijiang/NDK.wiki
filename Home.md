NDK: 让你能在 Android 上面使用 C 和 C++ 代码的工具集。
CMake: 外部构建工具。如果你准备只使用 ndk-build 的话，可以不使用它。
LLDB: Android Studio 上面调试本地代码的工具。
你可以使用 SDK Manager 来安装上述组件:

打开一个项目，从菜单栏中选择 Tools > Android > SDK Manager
点击 SDK Tools 选项卡
勾选 LLDB，CMake 和 NDK ，然后安装 

(images／aaaa.jpeg)

Name :              javah
Description :       javah
Tool settings
Program:       $JDKPath$\bin\javah
Parameters:    -d $ModuleFileDir$\src\main\jni -jni $FileClass$
Working directory:       $ModuleFileDir$\build\intermediates\classes\debug






















































