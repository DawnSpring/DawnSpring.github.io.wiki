# dy
## 1、java自定义Java.lang.Object类，工程可以编译通过吗？
**参考：https://blog.csdn.net/u011212394/article/details/104113847**
情况a) 在其他package下新建class Object，使用的时候可以编译通过（自己了解即可，不用answer）
```
package com.example.fupantest;

public class MyClass {
    public static void main(String[] args){
        System.out.println("welcome");
    }
}

//运行结果，打印出下面语句
welcom
```

情况b) 自定义一个包，指定包名为 java.lang ，然后在包下创建一个class Object，使用的时候编译不通过 （仅回答这个即可）
```
package java.lang;

public class MyClass {
    public static void main(String[] args){
        System.out.println("welcome");
    }
}
//结果：
错误: 在类 java.lang.Object 中找不到 main 方法, 请将 main 方法定义为:
   public static void main(String[] args)
否则 JavaFX 应用程序类必须扩展javafx.application.Application
```
  类加载的过程会遵循双亲委派原则，当一个类首次被加载时，会依次向上级类加载器委托，直到最顶层的BootstrapClassLoader。
java.lang.Object属于系统类，会由BootstrapClassLoader优先加载，最终加载的还是系统原生的java.lang.Object类，因此
会报上述错误，找不到main方法。
如果想绕过双亲委派机制，可以通过自定义类加载器实现。
参考：https://blog.csdn.net/u011212394/article/details/104113847