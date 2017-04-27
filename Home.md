`WTFSocket` 是服务器框架的入口类，含有5条属性，对应了5大组件：

- **[WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler)**：框架工作流程控制。
```java
public static final WTFSocketScheduler SCHEDULER;
```

- **[WTFSocketProtocolFamily](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketProtocolFamily)**：通信数据解析。
```java
public static final WTFSocketProtocolFamily PROTOCOL_FAMILY;
```

- **[WTFSocketRouting](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketRouting)**：消息双方定位。
```java
public static final WTFSocketRouting ROUTING;
```

- **[WTFSocketSecure](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketSecure)**：安全策略。
```java
public static final WTFSocketSecure SECURE;
```

- **[WTFSocketEventsGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketEventsGroup)**：事件的监听。
```java
public static final WTFSocketEventsGroup EVENTS_GROUP;
```

WTFSocket 是以静态方式实现，在任意位置调用方法：
```java
static void run(WTFSocketConfig config);
```
即可启动框架。一段参考的启动代码如下：

```java
/**
 * 启动框架
 * 并以TCP的方式监听 0.0.0.0:1234
 */
WTFSocket.run(new WTFSocketConfig()
                .setTcpPort(1234));
```
