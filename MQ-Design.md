### MQ base on Kafka
- [ ] kafka 与dapeng-msg结合
- [ ] kafka producer api设计

### Message kafka for binlog
- [ ] kafka 同步mysql数据变更，消息生成
- [ ] kafka binglog 消息存储
- [ ] kafka connect api 设计(低优先)

## kafka与dapeng框架结合的方案
基于dapeng
-

- consumer
    - dapeng help 消费消息，调用方法
    - topic
    - groupId

- producer
    - 基于提供的一套api
    - 可变实体发生改变 -> 即发送消息(改动前后)
    - 使用 thrift 发送序列化的消息    
    
##### consumer

设计将消息使用 thrift 序列化


---

使用注解
-

一个服务的一个方法，对应一个消费者.(前提是这个方法上面需要有注解，注明)
一个service对应一个`                                                                                                                                                                           group`，每个方法对应一个`topic`

##### 注解

- MessageConsumer
    - 用法，在服务接口类上面注解(eg: HelloService 接口上面)
- MessageConsumerAction
    - 用法，在具体的服务方法上面使用。注明订阅的topic
    


ConsumerContext
-

- iface **服务接口**

- SoaFunctionDefinition  **服务方法**

- action

- consumer

- groupId   **消费组**

- topic     **订阅组，topic**

#### MessageConsumerService


主要管理 consumer

- addConsumer 添加consumer

- removeConsumer 移除consumer

- clearConsumers 清理consumer


Notice
-

*消费者* 是dapeng-message

他类似于一个中介的命令
收到了消息以后，再遍历consumers列表，把这些消息逐一发布到 每一个consumer里面。

- consumer 是根据 groupId 和 topic  进行区分的

`groupId` 类   helloService

`topic`   方法 sayHello 

helloService:topic

addConsumer
-

```java
if (TOPIC_CONSUMERS.containsKey(consumerKey)) {
        TOPIC_CONSUMERS.get(consumerKey).addCustomer(context);
    } else {
        KafkaConsumer consumer = new KafkaConsumer(groupId, topic);
        consumer.start();
        consumer.addCustomer(context);
        TOPIC_CONSUMERS.put(consumerKey, consumer);
}
```


如果没有key,启动一个线程，也就是启动了一个Consumer实例
有的话，直接去get，相当于,group:topic相同的，只启动一个线程，去消费，但是，他会在他的消费者里去遍历这些consumer，发消息给他们。


`List<ConsumerContext> customers`
-

`editUserPoint` and `editUserPointDetail` 两个都会需要订阅用户注册成功的事件

这个事件： 

- group_id  user
- topic register

---

这样，两个方法设置一样的 group_id 和 topic

```
customers.get(KEY).add(consumers);

```
这样就会add 两个consumer，但是只会启动一个kafka_consumer 实例.

然后这个consumer收到消息后，处理消息，会处理这两个方法。

Question
-

如果，我启动多个服务实例呢？<br/>
比如，有两个实例,每个实例有两个方法(`editUserPoint` and `editUserPointDetail`) <br/>

怎么做？

两个实例，有两个 consumer，但是他们属于同一个consumer 组




```
graph LR
Consumer-A --> Consumer-B

```
kafka中的一个partition中的数据，只会发送到同一个consumer组下面的，一个consumer消费者上面。

所以两个服务实例，只有一个会接收到消息，并进行处理。

因此，不会造成消息的重复消费。







