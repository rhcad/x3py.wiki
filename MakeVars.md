# Makefile 说明

## 一、变量说明（C++程序和插件）

1. ### 常用重要变量

* **PROJNAME**: 工程名，一般与实现文件所在文件夹同名。
* **PKGNAME**: 包名，用于形成包含路径。工程源码目录一般为 `source\$(PKGNAME)\$(PROJNAME)\`，对外接口文件可放在 `interface\$(PKGNAME)\$(PROJNAME)\` 或 `interface\$(PKGNAME)\`。
* **TARGET**: 工程最终输出文件（动态库、静态库、程序）的文件名，带有路径，通常输出到 `$(INSTALL_DIR)` 目录或其子目录下，例如 `$(PLUGINS_DIR)`。
* **INCLUDES**: 用于编译C++文件的包含路径参数，每个路径以-I开头， 格式形如 `-Ipath1 -Ipath2 -I"path with space"`，该参数将和`$(CPPFLAGS)`一起用于编译。
* **LIBS**: 用于链接的库文件路径和库文件的参数。每个库路径的格式为 `$(LIBPATHFLAG)yourlibpath`；每个库文件的格式为 `$(LIBFLAG)$(LIBPRE)yourlibname$(LIBEND)`；如果是外部VC++库文件，则没有LIBPRE，格式为 `$(LIBFLAG)yourlibname$(LIBEND)` 或直接写为 `yourlibname.lib` 。

1. ### VC++编译用的环境变量

* **VCBIN**

      VC++的cl.exe所在目录，末尾有目录分隔符，如果不设置该变量则使用GCC编译并忽略下面几个变量。

      下面是示例值（需要根据实际安装路径和是否为64位VS来定，末尾有分隔符）：
      `C:\Program Files\Microsoft Visual Studio 9.0\VC\bin\amd64\`

* **VCINC**

      VC++的包含路径，格式参见INCLUDES，不要包含VC++特殊编译选项，该变量将合并到 INCLUDES 变量中。

      下面是示例值（需要根据实际安装路径和是否为64位VS来定）：
      `-I"C:\Program Files\Microsoft Visual Studio 9.0\VC\include"`

* **WINSDKINC**

      Microsoft Windows SDK 的包含路径，格式参见INCLUDES，包含VC++特殊编译选项，每个选项以减号开头而不是以除号开头。

      下面是示例值（需要根据实际安装路径和是否为64位VS来定）：
      `-EHsc -MD -W4 -DUNICODE -I"C:\Program Files\Microsoft SDKs\Windows\v6.0A\Include"`

* **VCLIBS**

      VC++的库文件路径和库文件的参数，将合并到 LIBS 变量中。该变量包含VC++特殊链接选项，每个选项以减号开头而不是以除号开头。

      下面是示例值（需要根据实际安装路径和是否为64位VS来定）：
      `-MACHINE:X64 -libpath:"C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib\x64" -libpath:"C:\Program Files\Microsoft Visual Studio 9.0\VC\lib\amd64"`

1. ### 自动形成的命令常量

* CPP: 编译命令名。
* LINK: 链接命令名。
* AR: 打包为静态库文件的命令名。
* **CPPFLAGS**: 编译选项，和 INCLUDES 变量一起使用。
* **LDFLAGS**: 链接选项，和 LIBS 变量一起使用。
* ARFLAGS: 打包选项。

1. ### 自动形成的辅助常量

* OUTFLAG: 
* LIBPATHFLAG: 
* LIBFLAG: 
* LIBPRE: 
* LIBEND: 
* LIBEXT: 
* OBJEXT: 
* APPEXT: 

1. ### 路径常量

* ROOTDIR: 
* INTERFACE_DIR: 
* INSTALL_DIR: 
* PLUGINS_DIR: 
* SUBDIRS: 
* SOURCES: 
* OBJS: 

1. ### 条件判断常量

* OS: 
* IS_WIN: 
* IS_MACOSX: 
* IS_CONSOLE: 
* IS_LIB: 


## 二、变量说明（SWIG插件）

1. ### 可能需要配置的环境变量

* **PYTHON_INCLUDE**: 
* **PYTHON_LIB**: 
* **PYTHON_LIBFILE**: 
* **PERL5_INCLUDE**: 
* **PERL5_LIB**: 
* **PERL5_LIBFILE**: 
* **RUBY_INCLUDE**: 
* **RUBY_LIB**: 
* **RUBY_LIBFILE**: 
* **JAVA_INCLUDE**: 
* **SWIG_BIN**: 

1. ### 自动形成的辅助常量

* SWIG_TYPE: 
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
