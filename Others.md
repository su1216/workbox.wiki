## WebView调试
可以通过注解给要调试的`url`进行配置。配置项包括`title`、`header`、`method`、`parameter`等等。在这里打开页面的时会toast出您所配置的所有参数，页面带随着这些参数访问此`url`。页面右上角有清除WebView缓存已经分享页面的功能，这里的页面分享指包含`url`以及相应的`parameter`，不包含其他信息。

![](https://github.com/su1216/workbox/blob/master/images/webview_test.png)

## android - js接口调试
这里可以对通过`JavascriptInterface`注解暴露给WebView的方法进行测试。通过`NoteJsCallAndroid`注解到方法上可以配置方法所需要的参数。调用方只需按着页面的提示传递参数即可。测试页面为一个WebView，点击`run`按钮相当于在WebView中调用我们暴露给其的函数。如果成功调用，表示暴露的接口OK。

当我们给WebView通过多个对象暴露方法时，workbox会生成多个配置文件，在测试页面中，您可以看到当前函数应该通过哪个注入对象进行调用。
![](https://github.com/su1216/workbox/blob/master/images/js_call.png)



## rhino调用调试
此功能会出现在已使用`rhino`框架的app中。此功能需要读写外存的权限。

可以将编写好的Js函数文件放入指定目录进行调试。可以对js函数进行配置说明，比如js函数的参数类型，js函数的返回值类型等等。js文件可以放入外存中也可以放入项目的assets中。通过`NoteJsFunction`下的`NoteJsFilepath`指定js文件位置。当js存放于assets时，您无法编辑或者删除此文件，只能进行查看。

在方法调试页面中，右上角的菜单中可以对参数进行格式化（如果参数为json格式），也可以重置参数。 最上面的黄色字体为`NoteJsFunction`中的您对函数描述的配置信息

![](https://github.com/su1216/workbox/blob/master/images/rhino_js_funtion_detail.png)