## 崩溃日志
查看崩溃日志详情并可分享日志

收集崩溃日志

需要将`CrashLogHandler`设置为`DefaultUncaughtExceptionHandler`

```java
if (BuildConfig.DEBUG) {
    Thread.setDefaultUncaughtExceptionHandler(Workbox.newLogUncaughtExceptionHandler(true));
}
```
或者，在您的`UncaughtExceptionHandler`中调用`CrashLogHandler`其`uncaughtException`方法

根据需要设置是否杀死进程

## 应用日志
查看当前应用日志，可根据level、tag以及关键词过滤日志。若日志内容过多，请通过删除菜单及时清理日志。

![](https://github.com/su1216/workbox/blob/master/images/logs.jpg)