workbox可用于查看app和手机软硬件基本信息，以及app内四大组件与权限信息。使用workbox通过注解可直接启动相应activity以及参数传递，可以查看与修改app中的SharedPreference。

Network部分需要配合OkHttp使用，可以对请求统一切换域名，模拟数据、流量统计等，也可对WebView进行调试。

Log部分可自动收集并存储应用崩溃日志，可查看应用日志，并可根据tag、level以及关键词进行过滤

Others部分可以调试通过JavascriptInterface注解为WebView提供的接口，如果集成了rhino框架，也可以通过rhino直接调用js进行调试

Ui部分可以对组件位置进行校准，可以测量距离，屏幕拾色


## 悬浮面板
悬浮面板配置页面可以自定义面板内容，长按面板模块拖拽排序。<br><br>
![](https://github.com/su1216/workbox/blob/master/images/float_panel_settings.jpg)