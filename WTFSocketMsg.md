```java
/**
 * 消息接口
 */
public interface WTFSocketMsg {
   /**
    * 消息的发送源通信io标记
    */
   String getIoTag();
   
   void setIoTag(String ioTag);
   /**
    * 消息的发送源通信地址
    */
   String getFrom();

   void setFrom(String from);
  
   /**
    * 消息的发送的目标的通信地址
    */
   String getTo();

   void setTo(String to);

   /**
    * 消息ID，一般为自增的数字
    */
   int getMsgId();

   void setMsgId(int msgId);

   /**
    * 消息类型，可自定义
    */
   int getMsgType();

   void setMsgType(int msgType);

   /**
    * 传输状态
    */
   int getState();

   void setState(int state);

   /**
    * 消息发送源的连接类型
    */
   String getConnectType();

   void setConnectType(String connectType);

   /**
    * 消息的版本号
    */
   String getVersion();

   void setVersion(String version);

   /**
    * 消息内容
    */
   JSONObject getBody();

   <T> T getBody(Class<T> tClass);

   void setBody(Object body);

   /**
    * 生成一个回复消息
    */
   WTFSocketMsg makeResponse();
}
```

