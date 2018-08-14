本文设计参考： https://github.com/Tencent/libwxfreq 微信频率限制

# 配置

```
[rule1]
match_app = getSkuDetails # 针对具体方法限流
rule_type = callerIp # 对每个请求端IP
min_interval = 60,600  # 每分钟请求数不多余600
mid_interval = 3600,10000 # 每小时请求数不超过1万
max_interval = 86400,80000 # 每天请求书不超过8万

[rule2]
match_app = * # 针对服务限流
rule_type = callerIp # 对每个请求端IP
min_interval = 60,600  # 每分钟请求数不多余600
mid_interval = 3600,10000 # 每小时请求数不超过1万
max_interval = 86400,80000 # 每天请求书不超过8万
```
上述的配置信息将保存在ZK中，存放在服务的路径之下，文件名命名为 flow-control.cfg。

* app 可以设定服务级别(*)或者具体的方法级别(methodName). 设定了每个 app 对应的三个统计周期：min, mid, max。单位为秒。 必须满足 max = N * min, mid = M * min
>优先匹配方法级别的规则, 且跟服务级别不叠加 
* rule_type 是限流的key类型，目前支持：
  * all  对这个服务限流
  * callerIp  按callerIp限流。
  * callerMid 按 callMid 限流。 由于callerMid 是字符串，实际按照其 hashCode 进行限流。（具有相同的hashCode的callerMid被归一处理）
  * userIp 按 userIp 进行限流
  * userId 按 userId 进行限流
* 对每一个服务，可以配置多个rule，例如，可以按照 callerIp 进行限流，可以按照 callerMid 进行限流，也可以同时进行限流。
* 支持动态的更新限流规则。

# API
`boolean reportAndCheck(String app, String rule_type, int key)`
* app: 服务名称
* rule_type 
* key：目前仅支持 int 值，例如 callerIp值， userIp值等。如果是字符串，需要先取hash，再按此进行限流。

# Design
这个API要求高效率，目标时间 < 0.1ms。因此，拟采用本地共享内存的方式来实现，在同一台服务器的多个Dapeng服务，可以共享同一个限流数据（通过使用 mmap 即将文件映射为内存，从而实现在docker化环境中也能够共享内存）

## 数据结构
```c
struct CounterNode {
  i16 app_id;  // app 被映射为 16bit id
  i16 rule_type_id;  // rule_type_id 被映射为 16bit id
  i32 key;  // ip, userId, callerMid etc.
  i32 timestamp;  // last updated unix epoch, seconds since 1970.
  i32 min_count;  // min interval counter
  i32 mid_count;  // mid interval counter
  i32 max_count;  // max interval counter
}
hash(node) = (app_id << 16 | rule_type_id) ^ key
```

我们使用共享内存来存储上述的CounterNode，每个Node为24字节，整个共享内存结构如下：

1. Root Page: 4K 存储基本的信息： 
  * i16 version 目前版本号为 1
  * i16 NodePageCount NodePageCount，一般建议取 16K 的整数倍，这个值越大，NodePage的数量越多，每个node page中的node就越少冲突，当然，也需要消耗更多的内存。(如果为16K，则占用16M内存，建议最小配置为 64K ）。
  * i32 RootPageLock 对RootPage进行修改前，必须获得的自旋锁，为0时，表示free。  
  * i16 nextUtf8offset 下一个可分配的字符串偏移量
  * i16 nextDictionId 下一个字典ID，从1开始。
2. Dictionary Root：12K，是一个字符串到id的映射区，这个区中保存了当前共享内存中的app_id, rule_type_id等String的id映射。其基本数据结构如下,最多存储2K个字符串。
```
struct DictionaryItem {
  i16 length;
  i16 id;
  i16 utf8offset; // DictionaryData[ 2 * utf8offset ] 处开始存储这个字符串。
}
DictionaryItem 分配新ID时，需要对 RootPageLock 进行加锁。
```

3. Dictionary Data: 128K：作为 Dictionay Root中的utf8offset。每个字符串以utf8编码，最后补0. 
4. Node Page。 一个 Node Page为 1024 byte，具有相同的 Hash 值的 CounterNode 保存在同一个Page 中。一个Page可以存储 42 个 Node。每个Page的前16个字节是保留的。 16 + 42 * 24 = 1024。
   * i32 pageLock
   * i32 hash
   * i16 nodes
   * i16 * 3 reversed
   * CounterNode * 42 

目标：使用64M 共享内存，可以管理64K个 NodePage， 最多可以支持2.75M 个 CounterNode。由于设置了64K个Hash分散，尽可能避免Hash冲突，提高操作效率。

  
## boolean reportAndCheck(String app, String rule_type, int key)
1. 首先检查app/rule_type等本地是否已经有映射的ID，如果没有，则需要从共享内存中查找（或新建ID）
   1. 在共享内存中查找 string， 对 RootPageLock 加锁。
   2. 遍历 Dictionary Root，如果某个 item 的字符串值匹配，则返回对应的ID
   3. 如果没有便利到，则分配一个新的 DictionaryItem， 更新 nextUtf8Offset, nextDictionId。
   4. 释放RootPageLock。
   5. 在Java本地cache这个ID映射。
1. 计算 NodeHash = (app_id << 16 | rule_type_id) ^ key
2. 计算对应的 NodePageIndex = NodeHash % NodePageCount
3. 在 NodePage[NodePageIndex]中查找 CounterNode
   1. 获取 NodePage 的自旋锁 (pageLock)
   2. 如果 nodes == 42，则表示当前 Page 已满，对当前页中的 Node 进行淘汰。
   3. 如果 nodes < 42，则采用遍历的方式比较每一个 CounterNode， 是否具有相同的 app_id, rule_type_id, key
      1. 找到了对应的 Node，更新计数器。 （参见如下算法）
      2. 如果没有找到对应的Node，则尝试新增一个 CounterNode
   4. 释放自旋锁。

## 更新计数器
* Node: app_id, rule_type_id, key, timestamp, min, mid, max
* Meta: (app_id rule_type_id) -> (min_interval, min_limit), (mid_interval, mid_limit), (max_interval, max_limit) 这个信息暂时不在共享内存中管理，而是在ZK中管理，应用会缓存这几个值。
```scala
val now = (System.currentTimeMillis() / 1000).toInt % 86400
val isSameMin = now / min_interval == timestamp / min_interval
val isSameMid = now / mid_interval == timestamp / mid_interval
val isSameMax = now / max_interval == timestamp / max_interval

if(isSameMin) min +=1 else min = 1
if(isSameMid) mid += 1 else mid = 1
if(isSameMax) max += 1 else max = 1

timestamp = now
```

## 淘汰 CounterNode
对每一个节点，计算如下因子：
```
val now = System.currentTimeMillis() / 1000 % 86400
val isSameMin = now / min_interval == timestamp / min_interval
val isSameMid = now / mid_interval == timestamp / mid_interval
val isSameMax = now / max_interval == timestamp / max_interval

if(!isSameMin) min = 0
if(!isSameMid) mid = 0
if(!isSameMax) max = 0

val min_rate = min / min_limit *  min_interval / (now % min_interval + 1)
val mid_rate = mid / mid_limit * mid_interval / (now % mid_interval + 1)
val max_rate = max / max_limit * max_interval / (now % max_interval + 1)

val rate = if(min_rate < mid_rate) { if(mid_rate < max_rate) max_rate else mid_rate } else { if(mix_rate < max_rate) max_rate else mix_rate }
if(rate < 0.1)  // mark node removed

// 如果没有 rate < 0.1的节点，则 筛选 rate 最小的2个节点，删除之。

```

# 开发计划
需验证性能：
1. reportAndCheck的时间开销低于 10us。

# 挑战 如何在Java中进行共享内存的操作。
1. 使用 java.nio.FileChannel.map（mode, position, size)来进行文件映射。
2. 使用 sun.misc.Unsafe来对内存进行直接操作。
   1. unsafe.getInt, unsafe.putInt等操作直接修改内存。
   2. unsafe.compareAndSwapInt(null, address, expect, changed)等来进行CAS操作。
参见代码实例：
```java
    public static void main(String[] args) throws Exception {

        //Unsafe unsafe = Unsafe.getUnsafe();
        Field f = Unsafe.class.getDeclaredField("theUnsafe"); //Internal reference
        f.setAccessible(true);
        Unsafe unsafe = (Unsafe) f.get(null);

        File file = new File("shm.data");

        RandomAccessFile access = new RandomAccessFile(file, "rw");

        MappedByteBuffer buffer = access.getChannel().map(FileChannel.MapMode.READ_WRITE, 0, 1024);

        Field address = Buffer.class.getDeclaredField("address");
        address.setAccessible(true);

        long addr = (Long) address.get(buffer);

        buffer.putInt(0x31_32_33_34);

        System.out.println("buffer = " + buffer + " addr = " + addr);

        int it = unsafe.getInt(addr);
        System.out.println("it = " + it); // 0x34333231

        boolean set = unsafe.compareAndSwapInt(null, addr, 0x34333231, 0x35363738);

        System.out.println("set = " + set);
        System.out.println("it = " + unsafe.getInt(addr)); // 0x35363738

    }
```