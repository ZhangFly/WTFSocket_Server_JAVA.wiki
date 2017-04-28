[WTFSocketRouting](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketRouting)是框架内部路由，负责消息的定位，定位操作都是基于路由表（WTFSocketRoutingMap<>）完成的。WTFSocketRoutingMap<>定义如下：

```java
public class WTFSocketRoutingItemMap<T extends WTFSocketRoutingItem>{
    private ConcurrentHashMap<String, T> firstKeys = new ConcurrentHashMap<>();
    private ConcurrentHashMap<String, String> secondKeys = new ConcurrentHashMap<>();
}
```

它是通过两个键来定位一个值，有点像数据库中的联合主键。这样设计的原因是对于任意一个客户端有两个唯一标志：

- ioTag（firstKey）

  客户端连接服务器的端口标志，使用 IP + 端口的方式标记。客户端每次连接服务器都会产生全新的ioTag。

- address（secondKey）

  客户端通信地址，这个地址对同一个客户端是不变的，使用 手机号／mac地址 等方式标记。

发送信息时使用的是客户端的address，框架根据address去查找对应的ioTag，并最终确定客户端的连接。这样客户端之间的通信只用知道相互的address而不用去关心实际的连接。



[WTFSocketRouting](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketRouting)中包含有三张这样的表，定义如下：

```java
/**
 * 临时用户表
 * 临时用户定义为已连接到服务器，但还没有完成注册的用户
 * 服务器会定时清理这些用户，以保证服务器的健康
 * 临时用户不具有发送和接受消息的权限
 */
public final WTFSocketRoutingItemMap<WTFSocketRoutingTmpItem> TMP_MAP;

/**
 * 正式用户表
 * 正式用户是服务器已经验证过的合法用户
 * 正式用户拥有发送和接受消息的权限
 */
public final WTFSocketRoutingItemMap<WTFSocketRoutingFormalItem> FORMAL_MAP;

/**
 * 调试用户表
 * 调试用户是辅助系统开发的用户
 * 成为调试用户可以监控服务器中产生的数据流
 */
public final WTFSocketRoutingItemMap<WTFSocketRoutingDebugItem> DEBUG_MAP;

```



与三张表相对于的是系统中的三种用户角色，三个角色的均继承自WTFSocketRoutingItem，继承关系如下图：

![](http://ww4.sinaimg.cn/large/006tNc79gy1ff2fuyjbd7j30qo07x74l.jpg)

相互之间的转换关系是：

WTFSocketRoutingTmpItem -> WTFSocketRoutingFormalItem

WTFSocketRoutingTmpItem -> WTFSocketRoutingDebugItem

这种转换都是单向的，转换的方法如下定义在WTFSocketRoutingTmpItem类中：

```java
public class WTFSocketRoutingTmpItem extends WTFSocketRoutingItem {
  /**
   * 将临时用户转换为正式用户
   */
  public void shiftToFormal() {
    WTFSocket.ROUTING.TMP_MAP.remove(this);
    WTFSocket.ROUTING.FORMAL_MAP.add(new WTFSocketRoutingFormalItem(this));
  }

  /**
   * 将临时用户转换为调试用户
   */
  public void shiftToDebug() {
    WTFSocket.ROUTING.TMP_MAP.remove(this);
    WTFSocket.ROUTING.DEBUG_MAP.add(new WTFSocketRoutingDebugItem(this));
   }
}
```

何时进行这种转换是由开发者根据自己的业务逻辑来确定的，这些逻辑可以在controller中实现，下面是一段参考代码：

```java
@Controller
public class RegisterController implements WTFSocketController {
  @Override
  public boolean isResponse(WTFSocketMsg msg) {
    return true;
  }

  @Override
  public void work(WTFSocketRoutingItem source, WTFSocketMsg request, List<WTFSocketMsg> responses) throws WTFSocketException{
    if (source instanceof WTFSocketRoutingTmpItem) {
      // 使用本条消息的发送地址作为用户的通信地址
      source.setAddress(request.getFrom());
      // 设置用户可接受的协议版本
      source.setAccept(request.getVersion());
      ((WTFSocketRoutingTmpItem) source).shiftToFormal();
      
      WTFSocketMsg success = request.makeResponse();
        success.setBody(new JSONObject() {{
           put("flag", true);
        }});
        responses.add(success);
    }else {
      WTFSocketMsg failure = request.makeResponse();
        failure.setBody(new JSONObject() {{
           put("flag", false);
        }});
        responses.add(failure);
    }  
  }
}
```

