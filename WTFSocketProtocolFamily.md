[WTFSocketProtocolFamily](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketProtocolFamily)负责将IO收到的数据解析为通用的[WTFSocketMsg](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketMsg)对象和将[WTFSocketMsg](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketMsg)对象打包为字符串数据，通过这种方式实现对多种格式的传输协议的兼容。[WTFSocketProtocolFamily](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketProtocolFamily)的工作流程如下：

![](http://ww3.sinaimg.cn/large/006tNbRwly1ff1madn9fgj30dc0gy74u.jpg)

通过调用

```java
public void registerParser(WTFSocketProtocolParser parser);
```

可以向协议簇组成一个解析器。解析器是实际数据解析的执行者，解析器通过接口定义。

```java
public interface WTFSocketProtocolParser {
  	/**
     * 设置优先级
     *
     * @return 优先级
     */
    default int getPriority() {
      return WTFSocketPriority.MEDIUM;
	}
  
    /**
     * 是否负责解析该字符串数据
     *
     * @param data 原始数据
     * @return 是否负责
     */
    boolean isResponse(String data);

    /**
     * 是否负责打包该消息对象
     *
     * @param msg 消息对象
     * @return 是否负责
     */
    boolean isResponse(WTFSocketMsg msg);

    /**
     * 从字符串数据中解析数据产生消息对象
     *
     * @param data 原始数据
     * @return 消息对象
     */
    WTFSocketMsg parseMsgFromString(String data) throws WTFSocketProtocolBrokenException;

    /**
     * 将消息对象打包成字符串数据
     *
     * @param msg 消息对象
     * @return 打包后的字符串
     */
    String packageMsgToString(WTFSocketMsg msg);
}
```

当收到一个消息的处理任务时协议簇轮询所有已注册的解析器的isResponse方法，判定该解析器是否响应该消息。如果解析器的isResponse方法返回true，则调用解析器的相应方法处理消息。如果所有的解析器均不响应，则抛出WTFSocketProtocolUnsupportedException异常。

用户可以建立自己的类实现该接口，并将其注册到协议簇来实现对自定义协议的支持。协议簇中默认注册了一个解析器 WTFSocketDefaultProtocolParser，该解析器用于处理默认的协议（[WTFSocketProtocl](https://zoutstanding.gitbooks.io/wtfsocket-protocol/content/)）。

需要注意的是，所有的解析器在系统中均为单例模式，所以在解析器中使用静态变量和实例变量是***不安全***的。