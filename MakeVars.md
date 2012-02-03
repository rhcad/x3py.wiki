# Makefile 说明

## 一、变量说明（C++程序和插件）

1. ### 常用重要变量

* **PROJNAME**: 工程名，一般与实现文件所在文件夹同名。

* **PKGNAME**: 包名，用于形成包含路径。工程源码目录一般为 `source\$(PKGNAME)\$(PROJNAME)\`，对外接口文件可放在 `interface\$(PKGNAME)\$(PROJNAME)\` 或 `interface\$(PKGNAME)\`。

* **TARGET**: 工程最终输出文件（动态库、静态库、程序）的文件名，带有路径，通常输出到 `$(INSTALL_DIR)` 目录或其子目录下，例如 `$(PLUGINS_DIR)`。

* **INCLUDES**: 用于编译C++文件的包含路径参数，每个路径以-I开头， 格式形如 `-Ipath1 -Ipath2 -I"path with space"`，该参数将和`$(CPPFLAGS)`一起用于编译。

* **LIBS**: 用于链接的库文件路径和库文件的参数。每个库路径的格式为 `$(LIBPATHFLAG)yourlibpath`；每个库文件的格式为 `$(LIBFLAG)$(LIBPRE)yourlibname$(LIBEND)`；如果是外部VC++库文件，则没有LIBPRE，格式为 `$(LIBFLAG)yourlibname$(LIBEND)` 或直接写为 `yourlibname.lib` 。

1. ### VC++编译用的环境变量

  如果需要使用VC++编译器进行编译，需要定义VCBIN环境变量、在Windows上安装Unix环境模拟软件 
[MSYS](http://www.mingw.org/wiki/MSYS/ "mingw.org/wiki/MSYS")，还需要使用 [GCC](http://tdm-gcc.tdragon.net/download "Download GCC") 进行文件依赖分析（生成.d文件，不需要GCC编译）。

* **VCBIN**

      VC++的cl.exe所在目录，末尾有目录分隔符，如果不设置该变量则使用GCC编译并忽略下面几个变量。下面是示例值（需要根据实际安装路径和是否为64位VS来定，末尾有分隔符）：

      `D:\Soft\VS2008\VC\bin\amd64\`

* **VCINC**

      VC++的包含路径，格式参见INCLUDES，不要包含VC++特殊编译选项，该变量将合并到 INCLUDES 变量中。下面是示例值（需要根据实际安装路径和是否为64位VS来定）：

      `-I"D:\Soft\VS2008\VC\include"`

* **WINSDKINC**

      Microsoft Windows SDK 的包含路径，格式参见INCLUDES，包含VC++特殊编译选项，每个选项以减号开头而不是以除号开头。下面是示例值（需要根据实际安装路径和是否为64位VS来定）：

      `-EHsc -MD -W4 -DUNICODE -I"C:\Program Files\Microsoft SDKs\Windows\v6.0A\Include"`

* **VCLIBS**

      VC++的库文件路径和链接选项的参数，将合并到 LIBS 变量中。该变量包含VC++特殊链接选项，每个选项以减号开头而不是以除号开头。

      下面是示例值（需要根据实际安装路径和是否为64位VS来定）：

      `-MACHINE:X64 -libpath:"C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib\x64" -libpath:"D:\Soft\VS2008\VC\lib\amd64"`

1. ### 自动形成的命令常量

* CPP: 编译命令名。
* LINK: 链接命令名。
* AR: 打包为静态库文件的命令名。
* **CPPFLAGS**: 编译选项，和 INCLUDES 变量一起使用。
* **LDFLAGS**: 链接选项，和 LIBS 变量一起使用。
* ARFLAGS: 打包选项。

1. ### 自动形成的辅助常量，兼容GCC和VC++

* OUTFLAG: 用于替换 -o

* LIBPATHFLAG: 用于替换 -L ，每个库路径的格式为 `$(LIBPATHFLAG)yourlibpath`

* LIBFLAG: 用于替换 -l
* LIBPRE: 与LIBFLAG一起使用，对外部VC++库文件则不需要LIBPRE。

* LIBEND: 与LIBFLAG一起使用，每个库文件的格式为 `$(LIBFLAG)$(LIBPRE)yourlibname$(LIBEND)`；如果是外部VC++库文件，则没有LIBPRE，格式为 `$(LIBFLAG)yourlibname$(LIBEND)` 或直接写为 `yourlibname.lib` 。

* LIBEXT: 静态库后缀名
* OBJEXT: 目标文件后缀名
* APPEXT: 程序后缀名

1. ### 路径常量

* ROOTDIR: 根 Makefile 文件所在的相对目录，该目录下有 config.mk 文件。
* INTERFACE_DIR: 接口根目录
* INSTALL_DIR: 最终输出文件的根目录，默认为 build 目录。
* PLUGINS_DIR: 插件文件的输出目录，默认为 build/plugins 目录。
* SUBDIRS: 用于调用各个子文件夹下的 Makefile
* SOURCES: 用于识别各个CPP文件
* OBJS: 目标文件列表，从SOURCES推导而来

1. ### 条件判断常量

* OS: 所在操作系统类型
* IS_WIN: 所在操作系统为 MS Windows 或未定义
* IS_MACOSX: 所在操作系统为 Mac OS X 或未定义
* IS_CONSOLE: 当前程序为控制台程序或未定义，在包含config.mk前加上 `APPTYPE  =console` 来标识控制台程序
* IS_LIB: 当前工程为静态库或未定义，在包含config.mk前加上 `CPPFLAGS += -D_LIB` 来标识静态库


## 二、变量说明（SWIG插件）

1. ### 可能需要配置的环境变量

* **PYTHON_INCLUDE**: 包含 python.h 的目录
* **PYTHON_LIB**: 包含 python 库文件的目录
* **PYTHON_LIBFILE**: python 库文件名，没有后缀名
* **PERL5_INCLUDE**: 包含 perl.h 的目录
* **PERL5_LIB**: 包含 perl 库文件的目录
* **PERL5_LIBFILE**: perl 库文件名，没有后缀名
* **RUBY_INCLUDE**: 包含 ruby.h 的目录
* **RUBY_LIB**: 包含 ruby 库文件的目录
* **RUBY_LIBFILE**: ruby 库文件名，没有后缀名
* **JAVA_INCLUDE**: 包含 jni.h 的目录
* **SWIG_BIN**: 包含 swig.exe 的目录，末尾有目录分隔符

1. ### 自动形成的辅助常量

* SWIG_TYPE: 在根 Makefile 文件中自动定义，例如执行 `make python perl5` 就自动定义并编译。
* SWIG_INCLUDE: 
* SWIG_LIBPATH: 
* SWIG_LIBFILE: 
* SWIG_TESTEXT: 
* TESTFILE: 
* USE_PYTHON: 
* USE_PERL: 
* USE_JAVA: 
* USE_RUBY: 
* SWIG_OUTDIR: 
* SWIG_CC: 
* SWIG_PRE: 
* SWIG_EXT: 
* WRAPFILE: 
