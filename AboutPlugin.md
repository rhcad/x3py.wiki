# 关于插件

本框架所提到的C++插件，是指在动态链接库文件（DLL/SO）或可执行主程序文件的基础上，在此文件中实现了统一的导出函数，这样其他模块就可以自动通过这些导出函数访问其接口的功能。

## 插件原理图
![插件原理图](http://hiphotos.baidu.com/x3py/pic/item/d77f70f536d12f2e1afc8b2b4fc2d56284356821.jpg)

## 插件调用序列图
### 加载插件
![加载插件序列图](http://hiphotos.baidu.com/x3py/pic/item/3d1c84fe08fa513d77b048953d6d55fbb3fbd98c.jpg)
### 使用插件接口

### 卸载插件
![卸载插件序列图](http://hiphotos.baidu.com/x3py/pic/item/3b99145c251f95ca0960b6fdc9177f3e6609520d.jpg)