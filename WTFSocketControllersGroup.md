[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)实现了WTFSocketHandler接口，是框架默认提供的一个处理服务，也是我们推荐使用的方式。[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)管理了一系列控制器，每一个控制器对应着一项任务。框架在接受到消息是会选择相应的控制器处理消息，这样服务器的业务逻辑就可以写在每一个控制器中。
[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)的工作流程如下：
![](http://ww3.sinaimg.cn/large/006tNc79gy1ff269ryfy9j30qe0icdhd.jpg)

[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)的工作流程与[WTFSocketProtocolFamily](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketProtocolFamily)类似，两者最大的区别是：[WTFSocketProtocolFamily](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketProtocolFamily)在其中一个解析器响应了请求后，请求将会被消费；[WTFSocketControllersGroup](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketControllersGroup)在其中一个控制器响应了请求后，请求不会被消费，剩下的控制器仍然可以响应该请求，并通过操纵reponses数组对以前的控制器的回复数据进行修改。

下面来看看WTFSocketController的定义：

```java
/**
 * 控制器接口
 */
public interface WTFSocketController {

    /**
     * 是否响应该请求
     *
     * @param request 请求消息
     * @return 是否响应
     */
    boolean isResponse(WTFSocketMsg request);

    /**
     * 执行工作
     *
     * @param source 请求发送者
     * @param request 请求消息
     * @param responses 回复消息数组
     * @throws WTFSocketException 发送异常
     */
    void work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException;

}
```

如果isResponse() == true，则调用work() 方法；添加一个控制器的方法是：

```java
public WTFSocketControllersGroup addController(WTFSocketController controller);
```
---



下面介绍两种添加控制器的方法：

- 第一种，直接调用addController()方法。

创建自己的控制器类实现WTFSocketCOntroller接口。

```java
package controller;

public class MyController1 implements WTFSocketController {
  @Override
  public boolean isResponse(WTFSocketMsg request) {
    return false;
  }
  
  @Override
  public void  work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException {
    //do something
  }
}
```
```java
package controller;

public class MyController2 implements WTFSocketController {
  @Override
  public boolean isResponse(WTFSocketMsg request) {
    return false;
  }
  
  @Override
  public void  work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException {
    //do another something
  }
}
```
添加自定义控制器，并启动服务器。
```java
package main;

public class Main {
  public static void main(String args[]) {
    // 添加controller
    WTFSocketControllersGroup controllersGroup = new WTFSocketControllersGroup();
    controllersGroup.addController(new MyController1())
    controllersGroup.addController(new MyController2());
    
    WTFSocket.SCHEDULER.setHandler(controllersGroup);
    
    // 启动服务器
    WTFSocket.run(new WTFSocketConfig()
                 		.setTcpPort(1234));
  }
}
```

---



- 第二种，使用spring beans方式加载（***推荐***）：

在classpath目录下新建spring配置文档，并命名为spring.xml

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

在自定义的控制器上添加@Controller注解。

```java
package controller;

@Controller
public class MyController1 implements WTFSocketController {
  @Override
  public boolean isResponse(WTFSocketMsg request) {
    return false;
  }
  
  @Override
  public void  work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException {
    //do something
  }
}
```
```java
package controller;

@Controller
public class MyController1 implements WTFSocketController {
  @Override
  public boolean isResponse(WTFSocketMsg request) {
    return false;
  }
  
  @Override
  public void  work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException {
    //do anthor something
  }
}
```
启动服务器，会自动扫描指定包路径下添加了@Controller注解的控制器添加。
```java
package main;

public class Main {
  public static void main(String args[]) {
	// 自动扫描指定包路径下添加了@Controller注解的控制器添加
    // 启动服务器
    WTFSocket.run(new WTFSocketConfig()
                 		.setTcpPort(1234));
  }
}
```
---

需要注意的是所用的控制器在框架中均以单例模式实现，所以在控制器中使用静态变量和实例变量是***不安全***的。