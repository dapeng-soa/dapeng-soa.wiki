# 服务实例的数据结构
`public class RuntimeInstance {

    public final String service;//服务名
    public final String version;//版本
    public final String ip;//IP
    public final int port;//端口
    public final String temp_seqid; //临时节点序号
    public int weight;//服务实例权重
    private AtomicInteger activeCount = new AtomicInteger(0);//服务实例在某客户端的在途请求数
}`
# 负载均衡算法

## 带权重的随机算法(Random)

## 最小连接数算法（LeastActive）

## 带权重的轮询算法（RoundRobin）

## 一致性哈希算法（ConsistentHash）

# 权重设置