[WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler)是框架工作流程的控制器，从接受到消息、进行安全性检查到确定目标对象、转发消息，所有的工作流程均在其中完成，具体如下：

![](http://ww3.sinaimg.cn/large/006tNbRwly1ff1jhqx6e6j30g80h3mxx.jpg)

[WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler)中一个重要的方法就是设置处理程序：

```java
public void setHandler(WTFSocketHandler handler);
```
这个方法允许用户设置自己的处理程序来处理服务器解析好的数据，`WTFSocketHandler` 接口的定义如下：

```java
public interface WTFSocketHandler {
    void handle(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException;
}
```

[WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler)在调用处理服务的handle方法时会传入接收到的消息（request）和发送消息的“用户”（request）以及一个响应消息de数组（responses）。responses 用于保存处理服务对这条消息处理的结果。如果 reponses.isEmpty() == true，服务器会将结果逐条取出并发送，同时request被消费；如果 reponses.isEmpty() == false，服务器则直接将request转发。

尽管允许用户灵活地自定义处理服务，但在默认的情况下[WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler)使用的是[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)来完成这项工作。

从流程图中可以看出，工作流程的任何步骤抛出异常（[WTFSocketException](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketException)）都能中断消息的发送。妥善的利用这一性质可以实现一些复杂的功能如黑/白名单等。