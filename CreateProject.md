# 08-如何创建插件工程 #

## 方法一、使用 makeplugin.py 自动创建工程 ##

makeplugin.py 的功能：复制一个工程的所有文件到新的目录，然后替换文件名和文件内容（将包和工程名替换为新的）。

在运行 makeplugin.py 之前先确保已安装 [python](http://downloads.activestate.com/ActivePython/releases/ "ActivePython for Windows")。可将*.py文件关联到Python.exe，这样双击py文件就可直接运行。

运行 tools/makeplugin.py 后按照提示就可创建出一个新工程。 对提示信息说明如下：
  
  * Project name: 输入新工程名，不含有目录、空格、特殊字符，例如 mytool 。
  * Target package name (example): 输入新工程所在的包的名称，不含有目录、空格、特殊字符，如果为空则取为example，如果对应包目录不存在则自动创建目录。
  * Template project name (pltempl): 输入已存在的模板工程的名称，如果为空则取为pltempl。将复制模板工程文件到新工程目录下。
  * Template package name (example): 输入模板工程所在的包的名称，如果为空则取为example。
  * Need swig (y/n) ? (n): 如果需要同时创建SWIG工程则输入 y ，否则回车。

## 方法二、手动创建工程 ##

使用Visual Studio的向导创建工程后，按照下列步骤可配置为插件工程。

1. 设置包含路径
1. 包含插件实现文件