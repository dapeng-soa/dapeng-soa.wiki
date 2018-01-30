dapeng一些可变的静态变量,var,可变集合
-
#### dapeng-transaction
类`GlobalTransactionFactory`下的如下可变静态变量
```java
private static GlobalTransactionService globalTransactionService;

private static GlobalTransactionProcessService globalTransactionProcessService;
```
#### dapeng-route
类`RouteEngineFactory`的
```java
private static RouteEngine engine;
```
属于单例工厂模式

类`RouteEngineFactory`和`RouteEngine`在api和impl中都出现而重复了!

#### dapeng-registry
类`RegistryAgentProxy`持有两个静态可变的`RegistryAgent`对象

类`RegistryAgentImpl` 可变集合
```java
private Map<ProcessorKey, SoaServiceDefinition<?>> processorMap;
//可变列表
List<RuntimeInstance> runtimeList = new ArrayList<>();
```
类`ZookeeperWatcher`的可变集合
```java
private final Map<String, List<ServiceInfo>> caches = new ConcurrentHashMap<>();

private final Map<String, Map<ConfigKey, Object>> config = new ConcurrentHashMap<>();

```
类`KafkaConsumer`里面的可变集合和var

```
private List<ConsumerContext> customers = new ArrayList<>();
```
#### dapeng-core
类`FilterContextImpl`下的var 可变集合
```java
private Map<Filter, Map<String, Object>> attachmentsWithFilter = new HashMap<>();

private Map<String, Object> attachments = new HashMap<>();
```
类`MasterHelper`,静态可变集合
```java
public static Map<String, Boolean> isMaster = new HashMap<>();
```
这里主要是判断服务是不是`master`,在`ZookeeperHelper`中会使用到。

#### dapeng-container
类`ContainerFactory` 静态可变变量

```java
public static Map<String, Boolean> isMaster = new HashMap<>();
```
类`DapengApplication`可变集合
```java
private final Map<String, Object> LOGER_MAP = new ConcurrentHashMap<>();
```



类`DapengContainer` 可变集合

```java
private List<AppListener> appListeners = new Vector<>();
private List<Application> applications = new Vector<>();
private List<Plugin> plugins = new ArrayList<>();
private Map<ProcessorKey, SoaServiceDefinition<?>> processors = new ConcurrentHashMap<>();
private Map<ProcessorKey, Application> applicationMap = new ConcurrentHashMap<>();
```
类`SpringAppLoader` 可变list
```java
private List<Object> springCtxs = new ArrayList<>();
```
这个list是为了优雅停机而做的，看代码目前并没有完成！

类`ApiDocPlugin`的 可变集合

```java
List<Controller> controllers = new ArrayList<>();
```






#### dapeng-client-netty
类`IdleConnectionManager`,管理netty心跳的类,静态可变集合
```java
private static Map<Channel, AtomicInteger> channels = new ConcurrentHashMap<>();
```
类`SoaConnectionPoolImpl`可变集合
```java
private Map<String, ServiceZKInfo> zkInfos = new ConcurrentHashMap<>();

private Map<IpPort, SubPool> subPools = new ConcurrentHashMap<>();
```

#### dapeng-api-doc
类`ServiceCache`静态可变集合
```java
private static Map<String, com.github.dapeng.core.metadata.Service> services = new TreeMap<>();

private static Map<String, com.github.dapeng.core.metadata.Service> fullNameService = new TreeMap<>();

public static TreeMultimap<String, String> urlMappings = TreeMultimap.create();
```
**[后续再补充！！！]**


