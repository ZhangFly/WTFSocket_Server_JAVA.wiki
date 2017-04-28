[WTFSocketSecure](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketSecure)服务器安全组件。服务器内部在收到数据时，和发送数据前均进行了相关的安全检查。

- 收到数据时
  - 是否使用了服务器保留的关键字：msg.from 不能为 "server" 或者 "heartbeat"
  - 是否指定了无效的目标：msg.from 为 Debug_* 时，msg.to 只能为 "server"
- 发送数据前
  - 是否使用了服务器保留的关键字：msg.to 不能为 "server"
  - 是否伪造了数据发送源：msg.from 与注册时绑定的 ioTag 不一致
  - 是否指定了不在线的目标：
  - 是否拥有发送权限：

[WTFSocketSecure](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketSecure)目前只有一个两个方法：

```java
/**
 * 设置授权代理
 *
 * @param authDelegate 代理对象
 */
public void setSendPermissionAuthDelegate(WTFSocketSecureDelegate authDelegate);

/**
 * 获取已设置的授权代理
 *
 * @return authDelegate 代理对象
 */
public WTFSocketSecureDelegate getSendPermissionAuthDelegate();
```

