1. 调用介绍
2. 调用流程
3. 调用URL
4. 系统参数
5. 签名Api使用说明

**调用介绍：**

  开放平台（TOP）API 调用为HTTP 方式，开发者可以按一定格式拼装HTTP请求进行API 调用。

**调用流程：**

   只要用户按照规范拼装一个正确的URL，通过HTTP请求到考拉，就能够拿到用户自己需要的数据。调用原理示意图如下：

![](https://github.com/kaola-thirdpart/netease-kaola-thirdpart/blob/master/doc/pic/call-api.png)


**调用URL：**

  调用入口即调用接口（API）的请求访问该地址。
其中正式环境对应考拉线上数据，沙箱则是对应沙箱数据，两者分开，相应的对应的AppKey、AppSecret 等参数也各自不同。沙箱环境测试使用沙箱环境的入口网关、AppKey、AppSecret及沙箱的测试账号等；正式环境测试则直接用正式环境的入口网关、AppKey、AppSecret及正式账号。

  正式环境：http://thirdpart.kaola.com/api/${接口地址}

  沙箱环境：http://223.252.220.85/api/${接口地址}


**系统参数：**

