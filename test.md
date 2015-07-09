## 安全信道接口介绍

在金融APP里，为了安全需要，在客户端和服务器之间通讯会选择EMP基于TLS实现的安全信道。为了使HTML界面中的通讯达到同样的安全级别，ERT为Webview也提供了相应的Javascript接口完成网络交互。通过2.1提供的JS桥接机制，ERT将各平台Native实现的基于EMP信道的网络交互功能封装为如下的JS接口：

```
http:httpPostSync( url, body)
描述：
     发起同步网络请求
参数:
url(required)
    类型：String
    说明：请求地址
body(required)
    类型: String.
    说明: 请求报文体
Return:
    类型: String.
    说明: 服务器响应报文。
```
```
http:httpPostASync ( url, body,callback)
描述：
     发起异步网络请求
参数:
url(required)
    类型：String
    说明：请求地址
body(required)
    类型: String.
    说明: 请求报文体
callback(required)
    类型：Function
    说明：回调函数
Return:
    类型: String.
    说明: 服务器响应报文。
```

通过这两个接口可以实现在HTML界面中基于安全信道获取JSON数据或者界面报文（EMP规范或者HTML规范）。

## 应用场景

### 直接接入第三方HTML5 应用

这种场景下，通常只需要将ERT  Webview组件的URL指向到第三方的服务地址即可（此时一般使用HTTPS，不经过EMP信道），此时手机银行应用和第三方应用的业务流程相互独立，需要第三方开发者在其HTML应用中加入一些对手机银行JS API的调用以完成
- 跳回手机银行业务
- 登录
- 支付
等功能实现。这种场景需要对第三方充分信任并由第三方确保其服务的安全性。

### 分行或第三方开发HTML5应用

由分行或者信任的第三方开发HTML5应用扩展手机银行的功能，开发的HTML5应用可以直接由统一的EWP后台服务发布管理，或者发布在指定的域名服务上通过EWP请求和转发HTML界面。
这里我们以基于HTML开发转账汇款业务为例，阐述应用的扩展流程。

#### 创建channel
根据EMP开发规范，应该先创建channel，将开发出的HTML5界面存入创建channel下。在进入此channel时利用Webview展现HTML应用即可。假设分行已经将本人账户间汇款功能开发完成并且将相关HTML报文，CSS样式，IMG图片上传完成。那么在EWP服务器创建me_transfer channel，将相应文件放入对应文件夹中，目录结构如下图所示：

![](menu.png)

#### 入口界面
xhtml文件夹中生成入口嵌套界面，此界面包含webview控件用于展现HTML界面，部分代码片段为：
```
<?xml version="1.0" encoding="UTF-8" ?>
<content>
  <head>
    <style>
        .divWeb {width:320px;height:480px;}
    </style>
  <script type="text/x-lua" src="RYTL.lua"></script>
  <script type="text/x-lua">
local content = http.httpPostSync(“http://10.42.0.1:4002/test_s/get_page?”,”name=channels/me_transfer/xhtml/page1.html”);
document:getElementsByName(“divWeb”)[1]:setInnerHTML(content);
  </script>
</head>
<body>
  <div type="webview" name="divWeb"
url="" class="divWeb">
  </div>
</body>
</content>
```
展现如下图所示:

![](page1.png)

#### 界面跳转

在点击下一步时同样调用JS网络请求获取跳转页面报文并展现，下一步点击脚本为：
```
function callback1(errorCode,responseObj)
{
if (errorCode == "0")
{
  document.open();
  document.write(responseObj);
  document.close();
}else
{
alert("网络请求失败，请重试。");
}
};

//点击下一步
function bt_submit_onclick()
{
http.httpPostASync("http://10.42.0.1:4002/test_s/get_page”,”name=channels/me_transfer/xhtml/page2.html",callback1);
}
```
跳转后界面如下图所示：
![](page2.png)

#### 跳出Webview

用户完成对基于HTML界面提供的功能访问后，通常需要回到程序的入口，此时需要为HTML提供返回EMP界面的方式。ERT为Webview提供了如下的Javascript接口，用以跳出Webview并展现EMP规范的报文。
```
renovate.replace ( content)
描述：
     页面跳转
参数:
content(required)
    类型：String
    说明：页面报文
Return:
    无
```
通过该接口，可以实现如下图所示的点击返回请求二级菜单界面，即从Webview跳转回EMP界面。

![](page3.png) ![](page4.png)

部分代码片段为：
```
//回调
function callback(errorCode,responseObj)
{
    if (errorCode == "0")
    {
        renovate.replace(responseObj)
    }
    else
    {
        alert("网络请求失败，请重试。");
    }
}
//点击返回
function back()
{
    //发送异步请求
	http.httpPostASync("http://EWPHOST:4002/test_s/get_page?name=channels/login/xhtml/secondaryMenu.xhtml",callback);
}
```
在此代码中调用了http.httpPostAsync（）接口来通过信道访问EWP服务获取EMP规范的报文，通过renovate.replace（）接口展现该报文。
