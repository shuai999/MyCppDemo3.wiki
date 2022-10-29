# Jni
## 1. Jni是什么
Jni就是 2个 不同编程语言的 通信
### （1）：Java代码特点
跨平台，一次编写，到处运行
Java源代码（自己写的代码） -- 编译后生成 .class文件  --- JVM虚拟机把.class翻译成 操作系统能识别的 代码  ， 操作系统最终执行的就是 机器码、01代码

举例： 在 cmd 中， 命令执行 Hello.java  文件。 
调用 javac Hello.java 编译， 就会生成 Hello.class 文件， 这个就是 class文件。
![图片1](C:\Users\Administrator\Desktop\wiki图片\图片1)
### （2）：C、C++特点：
没有跨平台
源代码（自己写的代码） 编译后 --  直接生成 对应操作系统 的 01代码
Android 是基于 Linux系统的。

Java中国人    C、C++是日本人
Java 骂  C、C++， 听不懂，需要翻译， 这个翻译就是  Jni

java 发指令给 Jni， Jni把 指令给 C、C++；
C、C++把 结果返回给Jni， Jni在把结果给 java

Java和 C， 不能直接通信。 用 Jni 把 java 翻译，然后给C，C把结果回给 Jni， Jni 再把结果 回给 java
![](C:\Users\Administrator\Desktop\wiki图片\图片2.png)
