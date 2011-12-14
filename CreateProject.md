# 如何创建工程 #

## 一、使用 tools/makeplugin.py 创建工程 ##

在运行 makeplugin.py 之前先确保已安装 [python](http://downloads.activestate.com/ActivePython/releases/ ActivePython for Windows)。可将*.py文件关联到Python，这样双击py文件就可直接运行。

运行 tools/makeplugin.py 后按照提示就可创建出一个新工程。 对提示信息说明如下：
  
  * Project name: 输入新工程名，不含有目录、空格、特殊字符，例如 mytool 。
  * Target package name (example): 输入新工程所在的包的名称，不含有目录、空格、特殊字符，如果为空则取为example，如果对应包目录不存在则自动创建目录。
  * Template project name (plsimple): 输入已存在的模板工程的名称，如果为空则取为plsimple。将复制模板工程文件到新工程目录下。
  * Template package name (example): 输入模板工程所在的包的名称，如果为空则取为example。
  * Need swig (y/n) ? (n): 如果需要同时创建SWIG工程则输入 y ，否则回车。