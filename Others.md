## WebView调试
可以通过注解给要调试的`url`进行配置。配置项包括`title`、`header`、`method`、`parameter`等等。在这里打开页面的时会toast出您所配置的所有参数，页面带随着这些参数访问此`url`。页面右上角有清除WebView缓存已经分享页面的功能，这里的页面分享指包含`url`以及相应的`parameter`，不包含其他信息。

![](https://github.com/su1216/workbox/blob/master/images/webview_test.png)