# 1、打开Android Device Monitor(用于性能优化),遇到的问题
## 1) Android Device Monitor 新的启动方式
找到android-sdk目录,找到tools，会看到monitor.bat,双击打开就可以了。
## 2) could not open selected vm debug port(8700)解决方法
参考：https://my.oschina.net/u/1786928/blog/3098838
a.AS 的terminal中执行 adb kill-server,此时Event Log窗口会显示重启adb，在adb重启成功之前拔掉连接的手机(关闭AS,可以不关)；
b.连接手机，terminal执行 adb kill-server,adb start-server；
c.打开AS，发现可以debug了，问题解决！
## 3)内存泄漏分析
https://blog.csdn.net/my_rabbit/article/details/79831911
