# 如何使用插件接口

使用接口比较简单，在C++代码中包含相应的接口H文件（一般不需要更多的内核头文件，需要有`iobject.h`和`objptr.h`文件），然后使用智能指针模板类 [x3::Object](https://github.com/rhcad/x3py/blob/master/interface/core/objptr.h "interface/core/objptr.h") 来创建对象或者从一个对象得到其他接口。

    #include <plsimple/isimple.h>               // 包含接口文件
    #include <plsimple/isimple2.h>              // 包含其他接口文件

    int test()
    {
        x3::Object<ISimple> p(clsidSimple);     // 给定类ID创建对象

        if (p)                  // 检查是否创建成功，或 if (p.valid())
        {
            p->add(1, 2);       // 调用接口函数，就像普通指针一样
        }

        x3::Object<ISimple2> other(p);  // 从已有对象得到其他接口的实例

        if (other.valid())      // 用 if (p.valid()) 或 if(p) 检查
        {
            std::vector<int> nums;
            other->add(nums);   // 调用新接口的函数
        }

        // 会自动释放对象
    }
