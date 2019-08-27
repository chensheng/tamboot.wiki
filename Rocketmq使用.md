# tamboot-rocketmq-client

* [概述](#概述)
* [引入依赖](#引入依赖)
* [最小配置](#最小配置)
* [普通消息](#普通消息)
* [有序消息](#有序消息)
* [延时消息](#延时消息)
* [事务消息](#事务消息)
* [事件消息](#事件消息)
* [更多配置](#更多配置)
* [其他功能](#其他功能)


## 概述
tamboot-rocketmq-client模块基于[rocketmq-spring](https://github.com/apache/rocketmq-spring)，封装了普通消息、有序消息、延时消息、事务消息的收发方法。


## 引入依赖

```xml
<dependency>
  <groupId>com.tamboot</groupId>
  <artifactId>tamboot-rocketmq-client</artifactId>
</dependency>
```


## 最小配置

`在application.yml中添加以下配置:`

```yml
rocketmq:
  name-server: 127.0.0.1:9876
  producer:
    group: tamboot
```


## 普通消息

* [发送普通消息](#发送普通消息)
* [接收普通消息](#接收普通消息)

#### 发送普通消息

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private TambootRocketMQTemplate rocketMQTemplate;

    public void sendSimpleMsg() {
        SimpleMessage msg = new SimpleMessage();
        msg.setOrderNo("NO3987359834759348534");
        msg.setAmount(new BigDecimal(200));
        msg.setOrderTime(new Date());
        msg.setUserId(888888l);
        rocketMQTemplate.syncSend("Topic_Simple", msg);
    }
}
```

#### 接收普通消息

@RocketMQMessageListener中的topic、consumerGroup支持占位符${}

```java
@Component
@RocketMQMessageListener(topic = "Topic_Simple", consumerGroup = "GID_Tamboot_Simple")
public class SimpleMessageListener implements RocketMQListener<SimpleMessage>, RocketMQPushConsumerLifecycleListener {
    private static final Logger logger = LoggerFactory.getLogger(SimpleMessageListener.class);

    private AtomicInteger consumeTimes = new AtomicInteger(0);

    public void onMessage(SimpleMessage message) {
        if (consumeTimes.getAndIncrement() % 2 == 0) {
            logger.error("try to consume later");
            throw new BusinessException("consume later");
        }
        logger.info("receive simple message: {}", JsonMapper.nonNullMapper().toJson(message));
    }

    public void prepareStart(DefaultMQPushConsumer consumer) {
        //可以在此处，根据配置文件信息来设置消息消费者的参数
        consumer.setConsumeThreadMin(2);
        consumer.setConsumeThreadMax(2);
    }
}
```


## 有序消息

* [发送有序消息](#发送有序消息)
* [接收有序消息](#接收有序消息)

#### 发送有序消息

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private TambootRocketMQTemplate rocketMQTemplate;

    public void sendOrderly() {
        for (int orderNo = 1; orderNo < 6; orderNo++) {
            for (int sequence = 1; sequence < 5; sequence ++ ) {
                OrderlyMessage msg = new OrderlyMessage();
                msg.setOrderNo("NO" + orderNo);
                msg.setSequence(sequence);
                //第3个能数"orderNo"表示：orderNo字段相同的消息保持有序
                rocketMQTemplate.syncSendOrderly("Topic_Orderly", msg, "orderNo");
            }
        }
    }
}
```

#### 接收有序消息

```java
@Component
@RocketMQMessageListener(topic = "Topic_Orderly", consumerGroup = "GID_Tamboot_Orderly", consumeMode = ConsumeMode.ORDERLY)
public class OrderlyMessageListener implements RocketMQListener<OrderlyMessage>,RocketMQPushConsumerLifecycleListener {
    private static final Logger logger = LoggerFactory.getLogger(OrderlyMessageListener.class);

    @Override
    public void onMessage(OrderlyMessage message) {
        logger.info("receive orderly message: {}", JsonMapper.nonNullMapper().toJson(message));
    }

    @Override
    public void prepareStart(DefaultMQPushConsumer consumer) {
        consumer.setConsumeThreadMin(2);
        consumer.setConsumeThreadMax(2);
    }
}
```


## 延时消息

延时消息会在发送消息后的某个时间被消息。以取消超时未付款订单为例：用户下单后，30分钟未付款则取消订单，此时可发送一条取消订单的延时消息，消费者30分钟后收到消息，判断是否已付款，如果未付款则取消订单。

* [发送延时消息](#发送延时消息)
* [接收延时消息](#接收延时消息)

#### 发送延时消息

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private TambootRocketMQTemplate rocketMQTemplate;

    @Override
    public void sendDelay() {
        DelayMessage msg = new DelayMessage();
        msg.setCreateTime(new Date());
        rocketMQTemplate.syncSendWithDelay("Topic_Delay", msg, MessageDelayLevel.DELAY_30S);
    }
}
```

#### 接收延时消息

参考[接收普通消息](#接收普通消息)。


## 事务消息

事务消息一般用于保证多个系统间的数据一致性。以订单系统与库存系统的交互为例：用户下单成功后需扣减库存，些时可在下单的逻辑中添加发送减库存事务消息的代码，然后通过回查消息接口来判断下单的逻辑是否已成功，如果成功则提交事务消息，库存系统就能接收到减库存的事务消息来触发减库存操作，反之则回滚事务消息。

* [发送事务消息](#发送事务消息)
* [接收事务消息](#接收事务消息)
* [回查事务消息](#回查事务消息)

#### 发送事务消息

发送消息后，消息处于半事务状态，该状态下消息不会被消费者消费。

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private TambootRocketMQTemplate rocketMQTemplate;
 
    @Override
    public void sendTransaction() {
        TxMessage message = new TxMessage();
        message.setField1("field1");
        message.setField2("field2");
        Long checkParams = 1234l;
        rocketMQTemplate.syncSendInTransaction("Topic_Transaction", message, checkParams);
    }
}
```

#### 接收事务消息

可参考[接收普通消息](#接收普通消息)。


#### 回查事务消息

通过回查事务消息，来确认事务消息是否能被消费者消费。

```java
@Component
public class TxMessageChecker extends TransactionMessageChecker<TxMessage, Long> {
    @Autowired
    private TestTxMessageService testTxMessageService;

    @Override
    protected RocketMQLocalTransactionState doCheck(Long checkParams) {
        if (checkParams == null) {
            return RocketMQLocalTransactionState.ROLLBACK;
        }
        
        //根据checkParams判断本地事务是否已经执行成功
        boolean success = testTxMessageService.isLocalTxSuccess(checkParams);
        if (success) {
            return RocketMQLocalTransactionState.COMMIT;
        }

        return RocketMQLocalTransactionState.UNKNOWN;
    }
}
```

## 事件消息

系统中可能存在若干异步事件处理逻辑，而且这些异步事件的优先级相近，如果单独为每个异步事件定义一个consumer，会造成资源的浪费。为了解决这个问题，框架封装了事件消息，使用一个consumer来处理这些异步事件。

* [添加事件配置](#添加事件配置)
* [定义事件](#定义事件)
* [发送事件](#发送事件)
* [接收事件](#接收事件)

#### 添加事件配置

```yml
rocketmq:
  name-server: 127.0.0.1:9876
  producer:
    group: tamboot
  event:
    topic: Topic_Event
    tag: Tag_TestApp
    consumerGroup: GID_TestApp_Event
```

#### 定义事件

```java
public class TestEvent extends Event {
    @Override
    protected String type() {
        return "TEST";
    }

    private String info;
    
    public String getInfo() {
        return info;
    }
    
    public void setInfo(String info) {
        this.info = info;
    }
}
```

#### 发送事件

```java
@Service
public class TestServiceImpl implements TestService {
    @Autowired
    private TambootRocketMQTemplate rocketMQTemplate;
 
    @Override
    public void sendEvent() {
        TestEvent event = new TestEvent();
        event.setInfo("test");
        rocketMQTemplate.syncSendLocalEvent(event);
    }
}
```

#### 接收事件

```java
@Component
public class TestEventHandler extends EventHandler<TestEvent> {
    private static final Logger logger = LoggerFactory.getLogger(TestEventHandler.class);

    @Override
    protected void doHandle(TestEvent event) {
        logger.info("Receive test event {}", JsonMapper.nonNullMapper().toJson(event));
    }
}
```

## 更多配置

参数|说明|类型|默认值
----|----|----|----
rocketmq.nameServer|rocketmq的name server地址，格式：host:port;host:port|String|
rocketmq.accessChannel|可选值为LOCAL、CLOUD|String|
rocketmq.producer.group|消息生产者组，无实际作用|String|
rocketmq.producer.sendMessageTimeout|发送消息的超时时间。单位：毫秒|Integer|3000
rocketmq.producer.compressMessageBodyThreshold|当消息体大小大于该值时，对消息体进行压缩。单位: byte|Integer|4*1024
rocketmq.producer.retryTimesWhenSendFailed|同步发送消息的重试次数|Integer|2
rocketmq.producer.retryTimesWhenSendAsyncFailed|异步发送消息的重试次数|Integer|3
rocketmq.producer.retryNextServer|当出现发送消息失败时，是否尝试使用另一个broker|Boolean|false
rocketmq.producer.maxMessageSize|允许发送的最大消息大小。单位：byte|Integer|4*1024*1024
rocketmq.producer.accessKey|权限校验时用到的accessKey|String|
rocketmq.producer.secretKey|权限校验时用到的secretKey|String|
rocketmq.producer.enableMsgTrace|是否开启消息轨迹|Boolean|true
rocketmq.producer.customizedTraceTopic|消息轨迹使用的topic|String|RMQ_SYS_TRACE_TOPIC
rocketmq.tx-producer.group|事务消息生产者组。当用到事务消息时必须定义，事务回查线程会根据该值来检查事务消息。|String|
rocketmq.tx-producer.corePoolSize|事务回查线程池初始线程数|Integer|1
rocketmq.tx-producer.maximumPoolSize|事务回查线程池最大线程数|Integer|1
rocketmq.tx-producer.keepAliveTime|事务回查线程空闲时间。单位：毫秒|Long|60*1000
rocketmq.tx-producer.blockingQueueSize|事务回查最大排队数|Integer|2000
rocketmq.tx-producer.*|其他属性可参考rocketmq.producer.*||
rocketmq.event.topic|事件消息使用的topic|String|
rocketmq.event.tag|事件消息的tag|String|*
rocketmq.event.consumerGroup|事件消息的消费者组|String|
rocketmq.event.consumerThreadMin|消费事件消息的最小线程数|Integer|1
rocketmq.event.consumerThreadMax|消费事件消息的最大线程数|Integer|1


## 其他功能

其他功能可调用`TambootRocketMQTemplate#getDelegate()`。