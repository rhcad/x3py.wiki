# 事件驱动机制（Observer）

## 一、事件驱动原理

## 二、使用方法概述

* 在H文件中定义事件类型：包含 eventobserver.h，使用 X3DEFINE_EVENT 宏定义每一个事件类型。

* 使用 X3_REGISTER_OBSERVER 宏注册响应函数（普通全局函数或类的静态函数），响应函数的返回值类型和形参列表必须与事件类型的定义一致。

* 在模块的入口函数CPP文件中包含 observerimpl.h 文件。

* 定义触发事件的辅助类型：包含fireevent.h，使用x3::FireEvent0等模板类定义辅助类型。

## 三、定义事件类型

在一个H文件中可定义多个事件类型，例如 myevent.h：

    #include <observer/eventobserver.h>

    // void func(int& result)
    X3DEFINE_EVENT(EventAdd, void, (int& result), "data.cms");

    // void func(int& result, int extra)
    X3DEFINE_EVENT(EventAddExtra, void, (int&, int), "data.cms");

    // bool func(int& result)
    X3DEFINE_EVENT(EventBreakDemo, bool, (int&), "data.cms");

在该文件中首先包含 [eventobserver.h](https://github.com/rhcad/x3py/blob/master/interface/core/observer/eventobserver.h "View eventobserver.h")： `#include <observer/eventobserver.h>`。

然后使用 **X3DEFINE_EVENT** 宏定义每一个事件类型，使用格式如下：

    X3DEFINE_EVENT(事件名称, 返回值类型, 形参列表, 事件名称标识后缀);

    // void func(int& result)
    X3DEFINE_EVENT(EventAdd, void, (int& result), "mypkg.x3");

其中，**事件名称** 将用于定义一个内部结构体，在触发和响应事件时将使用该事件名称；**返回值类型** 为响应函数的返回值类型，通常为void或bool；**形参列表** 为响应函数的形参列表，包含左右括号，形参的名称仅用于理解，如果没有形参则写为空括号 ()；**事件名称标识后缀** 用于避免不同模块中出现相同的事件名称，内部将事件名称和标识后缀组合形成一个不重复的字符串常量，例如"EventAdd.mypkg.x3"、"EventAdd.data.cms"。

## 四、注册响应函数

使用静态函数来响应简单事件类型，函数的返回值类型和形参列表必须与事件类型的定义一致。可使用普通全局函数或类的静态函数，例如：

    void InsertNodeFunc(int& result) {...}
    void MyClass::InsertNode(int& result) {...}

在响应函数所在模块的 x3InitializePlugin() 函数或其他函数中注册这些响应函数到对应的事件类型上。使用 **X3_REGISTER_OBSERVER** 宏注册响应函数，例如：

    #include "myevent.h"

    void registerHandlers()
    {
        X3_REGISTER_OBSERVER(EventAdd, InsertNodeFunc);
        X3_REGISTER_OBSERVER(EventAdd, &MyClass::InsertNode);
    }

在响应函数所在模块的入口函数CPP文件（module.cpp 或 main.cpp，包含了pluginimpl.h或实现了createObject函数） 中，需要包含[observerimpl.h](https://github.com/rhcad/x3py/blob/master/interface/core/observer/observerimpl.h "View observerimpl.h")文件，在该模块中只能在一个CPP文件中包含observerimpl.h文件： `#include <observer/observerimpl.h>` 。

## 五、触发简单事件

触发事件时需要指定事件的上下文参数，这些参数将转换为响应函数的形参。使用 [fireevent.h](https://github.com/rhcad/x3py/blob/master/interface/core/observer/fireevent.h "View fireevent.h")中的模板类来定义事件触发的辅助类型。

模板类有 `x3::FireEvent0` 、`x3::FireEvent1` 、`x3::FireEvent2` ，分别对应于无形参、单一形参、双形参的响应函数类型。

    typedef x3::FireEvent0<事件类型> FireYourEvent;

    typedef x3::FireEvent1<事件类型, 形参类型> FireYourEvent;

    typedef x3::FireEvent2<事件类型, 第一形参类型, 第二形参类型> FireYourEvent;

下面是事件触发辅助类型的示例文件 myobserver.h：

    #ifndef X3_EXAMPLE_MYOBSERVER_H
    #define X3_EXAMPLE_MYOBSERVER_H

    #include "myevent.h" // 事件类型
    #include <observer/fireevent.h>

    typedef x3::FireEvent1<EventAdd, int>       FireEventAdd;
    typedef x3::FireEvent2<EventAddExtra, int>  FireEventAddExtra;

    typedef x3::FireEvent1<EventBreakDemo, int, x3::FireEvent1Break>  FireEventBreak;

    #endif

然后就可以使用 `FireEventAdd(0).fireEvent()` 、`FireEventAddExtra(10, 20).fireEvent()` 来触发消息。