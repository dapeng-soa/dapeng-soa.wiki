# 负载均衡算法

## 带权重的随机算法(Random)
    
   在服务实例的权重进行更改后或者删减和增加服务实例后，对所有实例进行遍历，在遍历的过程中，判断所有实例的权重是否相同并计算总权重。如果所有实例的权重相同则随机选取一个实例（与权重无关），如果权重不相同，则以总权重为上限，随机产生一个offset，然后遍历实例一次减去当前实例的权重，当offset<0时，则选到目标实例。
    如此权重越高的实例，被选中的可能性越高。

````
    public static RuntimeInstance random(List<RuntimeInstance> instances) {
        RuntimeInstance result = null;

        if(instances.size() > 0) {
            int length = instances.size();
            final Random random = new Random();
            if (SoaSystemEnvProperties.SOA_CHANGE_WEIGHE) {//权重更改了，则重新计算totalWeight、isSame
                totalWeight = 0;
                int minweight = Integer.MAX_VALUE;
                for (int i = 0; i < length; i++) {
                    int tempWeight = instances.get(i).weight;
                    totalWeight += tempWeight;
                    maxWeight = Math.max(maxWeight, tempWeight);
                    minweight = Math.min(minweight, tempWeight);
                }
                isSame = (minweight == maxWeight);
                SoaSystemEnvProperties.SOA_CHANGE_WEIGHE = false;
            }
            if (totalWeight > 0 && !isSame) {//权重相同的情况下的处理方法
                int offset = random.nextInt(totalWeight);
                for (int i = 0; i < length; i++){
                    offset -= instances.get(i).weight;
                    if (offset < 0){
                        return instances.get(i);
                    }
                }
            }else {
                return instances.get(random.nextInt(length));
            }
        }

        return result;
    }
````
## 最小连接数算法（LeastActive）

    该算法遍历所有实例，选取在途连接数最小的实例。该算法没有涉及实例的权重。

## 带权重的轮询算法（RoundRobin）
  
该算法同样是在服务实例的权重进行更改后或者删减和增加服务实例后遍历所有的实例，遍历过程中判断权重是否相同，如果相同则使用无权重的轮询。如果不相同，则要计算所有实例的权重的最大公约数。然后轮询时，使用lastIndex和currentWeight记录上次轮询的状态，每次轮询时使用currentWeight减去权重最大公约数，只有当当前实例的权重大于currentWeight时才选择该实例。例如有3个实例权重比为1:10:1，会选择第二个实例
9次，再依次轮询3个实例。

````
 public static RuntimeInstance roundRobin(List<RuntimeInstance> instances) {

        RuntimeInstance result = null;

        if (instances.size() >0){
            int length = instances.size();
            if (SoaSystemEnvProperties.SOA_CHANGE_WEIGHE) {//权重更改了，则重新计算totalWeight、isSame
                weights = new int[length];
                maxWeight = 0;
                int minweight = Integer.MAX_VALUE;
                for (int i = 0; i < length; i++) {
                    int tempWeight = instances.get(i).weight;
                    maxWeight = Math.max(maxWeight, tempWeight);
                    minweight = Math.min(minweight, tempWeight);
                    weights[i] = tempWeight;
                }
                isSame = (minweight == maxWeight);
                //计算权重最大公约数
                gcdWeight = gcdWeight(weights,weights.length);
                SoaSystemEnvProperties.SOA_CHANGE_WEIGHE = false;
            }

            //实例权重相同
            if (isSame){
                return  instances.get((++lastIndex) % length);
            }


            if(lastIndex >= length){
                lastIndex = length -1;
            }
            while (true){
                lastIndex = (lastIndex+1) % length;
                if (lastIndex == 0){
                    currentWeight = currentWeight - gcdWeight;
                    if (currentWeight <= 0){
                        currentWeight = maxWeight;
                    }
                }
                if (weights[lastIndex] >= currentWeight){
                    return  instances.get(lastIndex);
                }
            }
        }
        return result;
    }
````
   


## 一致性哈希算法（ConsistentHash）

  该算法还未实现

# 服务实例的数据结构
````
public class RuntimeInstance {

    public final String service;//服务名
    public final String version;//版本
    public final String ip;//IP
    public final int port;//端口
    public final String temp_seqid; //临时节点序号
    public int weight;//服务实例权重
    private AtomicInteger activeCount = new AtomicInteger(0);//服务实例在某客户端的在途请求数
}
````
  在原有的服务实例中添加了权重这个属性
# 权重配置数据结构
````
public class Weight {
    public String ip; //需要配置权重的IP地址
    public int port;  //对某个端口的具体事例配置权重，如果没有配置，则对上述IP地址下的所有实例配置权重
    public int weight; //配置的权重值
}
````
添加了Weight类用来保存配置的权重信息。

# 权重设置
  ````
    public RuntimeInstance(String service, String ip, int port, String version, String temp_seqid) {
        this.service = service;
        this.version = version;
        this.ip = ip;
        this.port = port;
        this.temp_seqid = temp_seqid;
        this.weight = SoaSystemEnvProperties.SOA_INSTANCE_WEIGHT; //在服务初始化时，配置默认值100
    }
  ````

  在服务实例的构造函数中添加了权重的设置，初始化时默认赋值为100.
在zk的节点路径：soa/config/services下可以配置：
````
   weight/192.168.4.107/9095/700
   weight/192.168.4.107/500
````
 该配置为全局配置，表示对在192.168.4.107:9095下的所有服务设置权重为600；表示对在192.168.4.107下的所有服务设置权重为500.当两个同时配置时，前者的优先级高。

同时在ZK的节点路径：soa/config/services/xxx.service下对相应的服务进行权重设置，根据实际情况动态的改变该服务下的实例的权重值，从而改变负载均衡算法选择的服务实例。例如在该节点下进行如下配置：

````
   timeout/800ms,register:4001ms,modifySupplier:200ms
   processTime/3000ms,register:4001ms,modifySupplier:200ms
   loadBalance/random,createSupplier:random,modifySupplier:roundRobin
   weight/192.168.4.107/9095/700
   weight/192.168.4.107/500
````
  config的格式为：
  每一行对一个功能进行配置；
  按"/"分割服务级别和方法级别的配置:包含"/"表示服务级别，不包含则表示方法级别
  该配置表示
  timeout:对xxx.service服务设置超时=800ms，该服务中的register和modifySupplier两个方法设置不同的超时时间；
  
  processTime:对xxx.service服务设置慢服务时间阈值，该服务中的register和modifySupplier两个方法设置不同的慢服务时间阈值；
  
  loadBalance:对xxx.service服务设置负载均衡算法为随机算法，该服务中的createSupplier和modifySupplier两个方法设置不同的算法；
  
  weight:对该服务下的192.168.4.107:9095服务实例设置权重=700；
  
  weight:对该服务下IP为192.168.4.107的服务实例设置权重为500;

  当出现如上设置情况时：指定设置的特定实例192.168.4.107:9095与指定设定的IP：192.168.4.107相同时，则以配置weight/192.168.4.107/9095/700为准。





