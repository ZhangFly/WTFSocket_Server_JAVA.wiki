[WTFSocketException](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketException)定义了框架中发生的异常，它本身是一个抽象类，其他的异常均继承至它。异常的继承关系如下：

![WTFSocketException](http://ww4.sinaimg.cn/large/006tNbRwly1ff1lbddigzj30pa0hsgn5.jpg)

[WTFSocketException](https://github.com/ZhangFly/WTFSocket_Server_JAVA/wiki/WTFSocketException)有两个抽象的子类WTFSocketNormalException / WTFSocketFatalException。其中WTFSocketNormalException一般是指不影响系统正常运行的异常；WTFSocketFatalException一般是指影响系统正常运行的异常，扔出这种异常会导致系统强行**关闭连接**。

已定义的具体异常如下：

- WTFSocketNormalException
  - WTFSocketPermissionDeniedException：权限不够
  - WTFSocketInvalidTargetException：无效的通讯目标
- WTFSocketFatalException
  - WTFSocketInvalidSourceException：无效的发生源
  - WTFSocketKeepWordsException：使用了系统关键字
  - WTFSocketProtocolBrokenException：协议破损无法解析
  - WTFSocketProtocolUnsupportedException：不被支持的协议格式

用户可以自己选择性的继续这些抽象类，通过抛出这些异常来控制系统的工作流程。​