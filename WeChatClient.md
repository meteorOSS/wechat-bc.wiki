WeChatClient对象是整个程序的入口，如果你不需要将WeChatBc嵌入你自己的项目，只需要以main方法启动即可。
大部分你需要完成的功能，都可以通过继承BasePlugin类编写WeChatBc插件来完成。

不过，如果你需要的话，以下是关于WeChatClient对象的指导

### 创建 WeChatClient

``` java
WeChatClient wechatClient = new WeChatClient(Logger logger)
```

使用默认的构造方法来创建一个Client对象

### 登录

既然是微信客户端的实现，必定是要登录的

main方法实现了 `Launch` 接口以辅助登录，其中实现的逻辑如下

``` java
    default WeChatClient login(Logger logger){

        infoLogo(); 

        WeChatLogin weChatLogin = new WeChatLogin(logger); 

        weChatLogin.login();

        BaseRequest loginInfo = weChatLogin.getLoginInfo();

        WeChatClient weChatClient = new WeChatClient(logger);

        weChatClient.initWeChatCore(loginInfo);

        return weChatClient;
    }
```

得到WeChatClient对象后，调用初始化方法

```java
weChatClient.start();
```

如果你需要阻塞主程序的话

``` java
weChatClient.loop();
```

该操作会调起一个简单的控制台，你可以通过相关api注册指令



