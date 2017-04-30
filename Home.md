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
public class Main {
  public static void main(String args[]) {
    /**
 	 * 启动框架
 	 * 并以TCP的方式监听 0.0.0.0:1234
 	 */
	WTFSocket.run(new WTFSocketConfig()
                		.setTcpPort(1234));
  }
}
```

这段代码只是启动服务器，却没用为服务器添加任何功能。向服务器添加功能你需要用到 [WTFSocketScheduler](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketScheduler) 和 [WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)。现在我们尝试向服务器中添加一个新功能：

新建一个spring.xml文件放在项目classpath目录下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation=" http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-4.1.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context-4.1.xsd">

    <!-- 指定控制器实现类的包路径 --> 
    <!-- 这里使用的是注解加包扫描的方式添加beans -->
    <!-- 更多添加spring beans的方法请查看spring相关文档 --> 
    <context:component-scan base-package="controller" />
    <context:annotation-config/>

</beans>
```

新建一个包命名为controller，并在包中新建一HelloWorldController的类：

```java
package controller;

@Controller
public class HelloWorldController implements WTFSocketController {
  @Override 
  public boolean isResponse(WTFSocketMsg msg) {
    // 回应所有消息
    return true;
  }
  
  @Override
  public boolean  work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException {
    
    // 将临时成员注册为正式成员
    // 只有成为正式成员，才能自由的收发消息
    // 此次可用来进行权限控制
    if (source instanceof WTFSocketRoutingTmpItem) {
      source.setAddress(request.getFrom());
      source.setAccept(request.getVersion());
      ((WTFSocketRoutingTmpItem) source).shiftToFormal();
    }
    
    // 生成回复消息
    // 因为使用的是默认协议，所以消息的内容需要时JSONObject对象
    WTFSocketMsg helloWorld = request.makeResponse();
    helloWorld.setBody(new JSONObject() {{
      put("say", "hello world");
    }});
    responses.add(helloWorld);
    return true;
  }
}
```

```java
public class Main {
  public static void main(String args[]) {
    /**
 	 * 启动框架
 	 * 自动扫描指定包路径下添加了@Controller注解的控制器添加
 	 * 并以TCP的方式监听 0.0.0.0:1234
 	 */
	new WTFSocketServer().run(new WTFSocketConfig()
                		.setTcpPort(1234));
  }
}
```

关于自定义协议的详情请查看[WTFSocketProtocl](https://zoutstanding.gitbooks.io/wtfsocket-protocol/content/)