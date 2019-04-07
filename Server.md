**这部分绝大多数内容需要配合OkHttp才能使用**

## 域名切换
这里可以统一切换域名，包括WebView部分。

## 停机维护
开启停机维护时，debugger可以对所有接口返回统一的json，以便模拟停机维护。

## 数据模拟
步骤：
1. 选择模拟策略

    策略分为三种：手动、手动+自动、无（即不进行模拟）

![](https://github.com/su1216/debugger/blob/master/images/policy_selection.png)

    debugger包含一个request自动收集器。它会将所有请求的request和response内容收集（不包含二进制部分）。收集的结果会存入本地数据库中。自动是只使用自动收集器收集回来的数据。

    手动是指使用通过修改自动收集器收集的数据、或者通过json导入到debugger中的模拟数据。mock详情页面可以对`mothod`、`request header`、`query`、`body`、`response header`、`response`修改，也可以设置此条数据是否为自动收集的数据。

2. 制造模拟数据

   制造数据可以通过上面提到的自动收集器，也可以将mock数据的编辑json保存到以下两个目录中的一个：

```
/storage/emulated/0/Android/data/packageName/files/mock
/storage/emulated/0/mock
```


    前一个目录在android4.4+不需要权限。如果放在后面的目录中，需要给app读取外存的权限。

    当json放入指定目录时，点击`导入mock数据`进行导入即可。

3. 选取模拟数据

    在`数据模拟接口列表`中选中想要进行模拟的接口接口。当你编辑某一条模拟数据后，debugger会自动把这条数据选中作为您想要使用的模拟数据，当您返回`数据模拟接口列表`可以看到此数据已经被勾选。

    在模拟的过程中，我们有时需要**过滤**一些字段。

> 如果我们的请求伴随一个随机变量的时候，每次的请求都会被视为不同的请求，这样当我们想使用模拟数据的时候，debugger找不到所对应的请求，此时就无法进行模拟。


    但是，debugger提供一种过滤此类字段的手段，需要您自行配置。被过滤掉的字段在自动收集器中将不会被保存，在您编辑json文件时，也不要把这类字段保存到json文件中。

    数据模拟是区分域名的。当您使用域名切换时，自动收集器会收集到同一请求在多域名中的请求数据。此时进入数据模拟接口列表时，会多出一级按域名分组的页面，长按可删除整组数据。

### 数据格式
```
{
	"url": "",
	"method": "POST",
	"contentType": "",
	"auto": 0,
	"requestHeaders": "",
	"requestBody": "",
	"responseHeaders": "",
	"response": "",
	"description": "",
	"inUse": true
}
```
其中`requestHeaders`、`requestBody`、`responseHeaders`、`response`四个字段可为json对象

## 流量统计
针对OkHttp请求进行统计，可按域名分组汇总，查看每个请求每一部分的流量消耗


## WebView调试
可以通过注解给要调试的`url`进行配置。配置项包括`title`、`header`、`method`、`parameter`等等。在这里打开页面的时会toast出您所配置的所有参数，页面带随着这些参数访问此`url`。页面右上角有清除WebView缓存已经分享页面的功能，这里的页面分享指包含`url`以及相应的`parameter`，不包含其他信息。

![](https://github.com/su1216/debugger/blob/master/images/webview_test.png)