## 应用组件信息
这里可以查看应用的四大组件信息，并可以传递参数启动activity。

由于包名可能比较长，所以展示的时候，如果包名和manifest中声明的一致，则类名只显示包名之后的那一部分。并且在条目的最后会标明一个`缩`字。组件列表中可以进行搜索，英文关键词使用空格分隔即可。其他的列表搜索基本和此页面规则一致。

在四大组件列表中，`exported=true`和`enabled=false`的组件将被标红。可以使用`NoteComponent`注解给activity以及service配置mock参数，在activity详情页面中，选择参数列表tab后，可以通过右上角的按钮跳转到指定activity中。 如果给activity的参数不是基本类型，可以通过`new`按钮初始化对象json，当然，这里的对象需要实现`Parcelable`接口。如果`new`一个数组，则默认生成一个长度为2的数组，并自动将一个实体模板复制到粘贴板中，以供您自由粘贴。没有使用注解给service配置参数的页面，在service详情中不会有多个tab。此时右上角也只有一个启动按钮，但是能否跳转成功，完全取决service是否没有必传参数。

![](https://github.com/su1216/workbox/blob/master/images/activity_mock_and_launch.png)


### manifest文件查看
这里已将workbox自身的四大组件信息过滤不再这里显示。

## 数据查看与导出
在build时如果未启用instant run功能，则可以在这里将已经安装好的app其安装包导出到sdcard指定目录中。这里还可以将app的数据库、SharedPreference等文件导出到sdcard中。也可将Manifest文件导出到sdcard中，如果想直接查看，可在`组件信息` -> `manifest文件`中查看


## 权限列表
权限列表中，列出了你的app使用了哪些权限，哪些用户已经授权给你了，可以通过点击列表中的条目进行授权请求。

## 当前Activity
可配置显示task与component信息

## 生命周期历史纪录
自动保存Activity生命周期历史，若想保存Fragment生命周期纪录，需要调用`Workbox.registerFragment(Fragment)`