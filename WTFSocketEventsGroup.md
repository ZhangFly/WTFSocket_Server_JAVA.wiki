[WTFSocketEventsGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketEventsGroup)是服务器内部的事件通知组，通过向[WTFSocketEventsGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketEventsGroup)注册相应的监听者，可以在服务器工作的某些周期获得相应的事件通知。该模块目前也在逐步研究和完善中。

已有的监听事件类型包括：

```java
public enum WTFSocketEventsType {
  /**
   * 连接断开
   */
   Disconnect,
     
  /**
   * 连接建立
   */
   Connect,
     
  /**
   * 收到消息时
   */
    OnReceiveData,
     
  /**
   * 发送消息前
   */
   BeforeSendData
}
```

每个监听者都能抛出相应的异常，这些异常能够控制服务器的工作流程，妥善的利用这一性质可以完成一些复杂的功能，如黑白名单之类。