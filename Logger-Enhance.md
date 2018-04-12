## 名词解释
```
web	service1	service2	service3	service4
 |________m1()
           |_______________m2()
           |                |_____________________________m4()
           |______________________________m3()
```
1. 服务session: 如上图是一个服务会话,由服务发起者(web)一次服务调用引发的一系列服务调用.
2. 服务调用者: 单次服务调用的调用端(例如对于1.2的服务会话中, web以及service2都是服务调用端),对应信息有caller的相关字段
3. 服务发起者: 服务调用的最初发起者, 发起者也是调用者, 但是它调用的服务可能引发一连串的服务调用(也就是一次服务会话), 从而产生若干服务调用者. 上图三个服务会话的发起者都是web层, 对应信息有userId,userIp
4. caller信息:
```
   4.1 callerMid: 服务全限定名, serviceName:method:version, web->URL, script, task
   4.2 callerIp: ip
   4.3 callerPort:
   4.4 callerTid: 服务调用者的tid,一般指服务实现者的tid.
   4.5 serviceTime: 服务调用耗时(从发出请求到收到响应,包括网络开销)
```
5. sessionTid: 由服务发起者创建的全局唯一id, 通过InvocationContext传递,用于跟踪一次完整的服务调用过程. 当SessionTid为0时，服务实现端会使用当前创建的Tid作为sessionTid
6. callee信息, 通过InvocationContext的lastInfo返回:
```
   6.1 calleeMid: 服务全限定名, serviceName:method:version, web->URL, script, task
   6.2 calleeIp: ip
   6.3 calleePort: port
   6.4 calleeTid: 服务被调者的tid
   6.5 calleeTime1,//服务提供方消耗时间（从接收到请求 到 发送响应）,单位毫秒
   6.6 calleeTime2,//服务提供方消耗时间（从开始处理请求到处理请求完成）,单位毫秒
```

## InvocationContext
调用者可以把一些定制的信息放到InvocationContext中, 以改变服务调用的行为.

使用范例:
```
InvocationContext context = InvocationContextFactory.getInvocationContext();

context.calleeIp("....");
context.timeout(10s);

someclient.somethod();

context.getLastInvocationInfo().calleeIp();
context.getLastInvocationInfo().getTid();
```

```
public interface InvocationContext {
    /**
     * 设置服务会话ID
     *
     * @param sessionTid
     * @return
     */
    InvocationContext sessionTid(final String sessionTid);
    Optional<String> sessionTid();

    /**
     * 设置服务会话发起人Id, 特指前台用户,可用于频率控制
     *
     * @param userId
     * @return
     */
    InvocationContext userId(final Long userId);
    Optional<Long> userId();

    /**
     * 设置用户Ip,可用于频率控制
     *
     * @param userIp
     * @return
     */
    InvocationContext userIp(final String userIp);
    Optional<String> userIp();

    /**
     * 服务会话发起操作人Id, 特指后台用户
     * @param operatorId
     * @return
     */
    InvocationContext operatorId(final Long operatorId);
    Optional<Long> operatorId();
    /**
     * 设置超时,单位毫秒
     *
     * @param timeout
     * @return
     */
    InvocationContext timeout(final Integer timeout);
    Optional<Integer> timeout();

    /**
     * 设置thrift协议
     *
     * @param protocol
     * @return
     */
    InvocationContext codecProtocol(final CodecProtocol protocol);
    CodecProtocol codecProtocol();

    /**
     * 设置负载均衡策略
     *
     * @param loadBalanceStrategy
     * @return
     */
    InvocationContext loadBalanceStrategy(final LoadBalanceStrategy loadBalanceStrategy);
    Optional<LoadBalanceStrategy> loadBalanceStrategy();

    /**
     * 设置服务IP
     *
     * @param calleeIp
     * @return
     */
    InvocationContext calleeIp(final String calleeIp);
    Optional<String> calleeIp();

    /**
     * 设置服务端口
     *
     * @param calleePort
     * @return
     */
    InvocationContext calleePort(final Integer calleePort);
    Optional<Integer> calleePort();

    /**
     * 调用端tid
     * @return
     */
    InvocationContext callerTid(final String callerTid);
    String callerTid();

    /**
     * 设置调用端moudleId
     *
     * @param callerMid
     * @return
     */
    InvocationContext callerMid(final String callerMid);
    Optional<String> callerMid();

    /**
     * 供服务提供方返回时填写, 例如耗时, calleeIp等
     *
     * @param invocationInfo
     */
    InvocationContext lastInvocationInfo(InvocationInfo invocationInfo);
    InvocationInfo lastInvocationInfo();


    /**
     * 用于日志信息...
     * todo
     * @param seqId
     * @return
     */
    InvocationContext seqId(Integer seqId);
    Integer seqId();

    /**
     * 兼容目前的全局事务实现
     * @param currentTransactionId
     * @return
     */
    InvocationContext transactionId(Integer currentTransactionId);
    InvocationContext transactionSequence(Integer currentTransactionSequence);

    @Deprecated
    String serviceName();
    @Deprecated
    InvocationContext serviceName(String serviceName);

    @Deprecated
    String methodName();
    @Deprecated
    InvocationContext methodName(String methodName);

    @Deprecated
    String versionName();
    @Deprecated
    InvocationContext versionName(String versionName);

    interface InvocationInfo {
        /**
         * 服务提供方的tid
         *
         * @return
         */
        String calleeTid();

        /**
         * 服务IP
         *
         * @return
         */
        String calleeIp();

        /**
         * 服务端口
         *
         * @return
         */
        Integer calleePort();

        /**
         * 服务提供方MoudleId
         *
         * @return
         */
        String calleeMid();

        /**
         * 服务提供方消耗时间（从接收到请求 到 发送响应）,单位毫秒
         *
         * @return
         */
        Integer calleeTime1();

        /**
         * 服务提供方消耗时间（从开始处理请求到处理请求完成）,单位毫秒
         *
         * @return
         */
        Integer calleeTime2();

        /**
         * 从发起请求到收到响应所消耗的时间,单位毫秒
         *
         * @return
         */
        Integer serviceTime();
    }
}
```

## InvocationContextProxy
用于用户传递信息, 用户在调用服务之前, 会回调proxy的方法来设置SoaHeader的值. 用法示例:
```
public class ServiceInvocationProxy implements InvocationContextImpl.InvocationContextProxy {

    public void init() {
        InvocationContextImpl.Factory.setInvocationContextProxy(this);
    }

    public void destroy() {
    }

    @Override
    public Optional<String> callerMid() {
        return Optional.of("eywa");
    }

    @Override
    public Map<String, String> cookies() {
        return new HashMap<>(16);
    }

    @Override
    public Optional<Long> userId() {
        LoginUser loginUser = UserSessionHelper.getCurrentLoginUser();
        if (loginUser != null) {
            return Optional.of(loginUser.getStaffId().longValue());
        }
        return Optional.empty();
    }

    @Override
    public Optional<Long> operatorId() {
        LoginUser loginUser = UserSessionHelper.getCurrentLoginUser();
        if (loginUser != null) {
            return Optional.of(loginUser.getStaffId().longValue());
        }
        return Optional.empty();
    }

    @Override
    public Optional<String> sessionTid() {
        return Optional.of(DapengUtil.generateTid());
    }

    @Override
    public Optional<String> userIp() {
        return Optional.ofNullable(UserSessionHelper.getIpAddress());
    }
}
```
```
public interface InvocationContextProxy {
        /**
         * 服务会话Id
         * @return
         */
        Optional<String> sessionTid();

        /**
         * 服务会话发起者Ip
         * @return
         */
        Optional<String> userIp();

        /**
         * 服务会话发起者id, 特指前台用户
         * @return
         */
        Optional<Long> userId();

        /**
         * 服务会话发起者id, 特指后台用户
         * @return
         */
        Optional<Long> operatorId();

        /**
         * 调用源
         * @return
         */
        Optional<String> callerMid();

        /**
         * 自定义信息
         */
        Map<String, String> cookies();
    }
```
## SoaHeader
SoaHeader用于包装需传递到服务提供方的信息.
```
public class SoaHeader {

    /**
     * 服务名称
     */
    private String serviceName;

    /**
     * 方法名称
     */
    private String methodName;

    /**
     * 版本号
     */
    private String versionName;

    /**
     * 服务会话ID, 在某次服务调用中会一直蔓延至本次服务调用引发的所有服务调用
     */
    private Optional<String> sessionTid = Optional.empty();
    /**
     * 服务会话发起人Id, 特指前台用户
     */
    private Optional<Long> userId = Optional.empty();
    /**
     * 服务会话发起人Ip
     */
    private Optional<String> userIp = Optional.empty();
    /**
     * 服务会话发起操作人Id, 特指后台用户
     */
    private Optional<Long> operatorId = Optional.empty();


    private Optional<String> callerTid = Optional.empty();

    private Optional<Integer> timeout = Optional.empty();
    /**
     * 调用源
     */
    private Optional<String> callerMid = Optional.empty();

    /**
     * 调用者ip
     */
    private Optional<String> callerIp = Optional.empty();
    /**
     * 调用者port, 只有在dapeng容器内才需要设置这个值
     */
    private Optional<Integer> callerPort = Optional.empty();


    /**
     * 返回码
     */
    private Optional<String> respCode = Optional.empty();

    /**
     * 返回信息
     */
    private Optional<String> respMessage = Optional.empty();

    private Optional<String> calleeTid = Optional.empty();
    private Optional<String> calleeIp = Optional.empty();
    private Optional<Integer> calleePort = Optional.empty();
    private Optional<String> calleeMid = Optional.empty();
    private Optional<Integer> calleeTime1 = Optional.empty();
    private Optional<Integer> calleeTime2 = Optional.empty();

    /**
     * 全局事务id
     */
    private Optional<Integer> transactionId = Optional.empty();

    /**
     * 当前过程所属序列号
     */
    private Optional<Integer> transactionSequence = Optional.empty();

    /**
     * 添加备用字段，可以自定义传递消息
     */
    private Map<String, String> cookies;
}
```

## TransactionContext
TransactionContext 用于在服务提供方保存一些服务调用信息.
```
public class TransactionContext {

    private CodecProtocol codecProtocol = CodecProtocol.CompressedBinary;

    /**
     * 服务会话ID, 在某次服务调用中会一直蔓延至本次服务调用引发的所有服务调用
     */
    private Optional<String> sessionTid = Optional.empty();
    /**
     * 服务会话发起人Id, 特指前台用户
     */
    private Optional<Long> userId = Optional.empty();
    /**
     * 服务会话发起人Ip
     */
    private Optional<String> userIp = Optional.empty();
    /**
     * 服务会话发起操作人Id, 特指后台用户
     */
    private Optional<Long> operatorId = Optional.empty();

    /**
     * 调用者Tid
     */
    private Optional<String> callerTid = Optional.empty();
    /**
     * 调用者ip
     */
    private Optional<String> callerIp = Optional.empty();
    /**
     * 调用者port, 只有dapeng服务作为调用者的时候才有这个值
     */
    private Optional<Integer> callerPort = Optional.empty();

    /**
     * 客户端指定的超时
     */
    private Optional<Integer> timeout = Optional.empty();
    /**
     * 调用源
     */
    private Optional<String> callerMid = Optional.empty();


    /**
     * 用于服务调用传递. 当本服务作为调用者调用其它服务时, callerTid=calleeTid
     */
    private String calleeTid;


    private SoaHeader header;

    private Integer seqid;

    private SoaException soaException;

    /**
     * 全局事务相关信息
     */
    private boolean isSoaGlobalTransactional;

    private Integer currentTransactionSequence = 0;

    private Integer currentTransactionId = 0;
}
```
## MDC设置
1. 第一个inboundHandler(SoaMsgDecoder)设置IO线程的MDC值, 最后一个inboundHandler(SoaServerHandler)清除IO线程的MDC值.
2. 在第一个outboundHandler(SoaMsgEncoder)中设置IO线程的MDC值, 最后一个outboundHandler(SoaMsgEncoder)中清除IO线程的MDC值
3. 在Filter中, 添加一个LogFilter,判断服务端同步还是异步:
 ```
服务端同步:
在LogFilter::onEntry中设置业务线程以及应用的MDC值(虽然在同一个线程, 但是不同classLoader), 在onExit中清除MDC值
```
```
服务端异步: 
在LogFilter::onEntry中设置业务线程以及应用的MDC值(虽然在同一个线程, 但是不同classLoader),在onEntry返回后清除MDC值.
由于是异步,在onExit中是另外一个线程. 故需要重新设置业务线程以及应用的MDC值,并最终在整个filter走完后清除MDC值
```

## 日志格式


## 日志输出样例
### 正常服务调用

### 异常服务调用

## 丰富日志信息
- [X] 请求/响应日志不需要打印包体
- [X] 请求/响应日志前分别添加:Request:/Response:标志, Optional的没用信息不需要显示
- [X] 响应日志后添加耗时
- [X] 有助于排错的debug信息需要丰富一点

## 根据logback的规范, 定制自己的Appender
- [X] 通过JMX能动态配置日志级别
- [ ] 通过SoaHeader能提升某次服务调用的日志级别(可把动态级别放到ThreadLocal之类的地方-异步?)