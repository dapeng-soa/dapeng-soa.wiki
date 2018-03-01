# 2.0.1-SNAPSHOT - February 2018
## 框架
- [X] DDD事件IDL模型
- [X] DDD事件总线
     - [事件方案](https://www.zybuluo.com/zane123/note/1048675)
- [X] 异步接口参数保持跟同步一致
- [X] 消息编解码跟业务逻辑分离
- [ ] 完善测试demo.
`目前已经覆盖了完整的正常路径测试. 但异常路径测试还没覆盖.`
- [X] java异步服务,元数据获取代码生成oom
```
方案(使用伪异步来避免使用JDK通用线程池):
@Override
public CompletableFuture<getServiceMetadata_result> apply(I iface, getServiceMetadata_args args) {
   getServiceMetadata_result result = new getServiceMetadata_result();
   return CompletableFuture.supplyAsync(() -> {
       try (InputStreamReader isr = new InputStreamReader(GoodsAdminServiceCodec.class.getClassLoader().getResourceAsStream("com.today.api.goods.service.GoodsAdminService.xml"));
             BufferedReader in = new BufferedReader(isr)) {
                    int len = 0;
                    StringBuilder str = new StringBuilder("");
                    String line;
                    while ((line = in.readLine()) != null) {

                        if (len != 0) {
                            str.append("\r\n").append(line);
                        } else {
                            str.append(line);
                        }
                        len++;
                    }
                    result.success = str.toString();

                } catch (Exception e) {
                    e.printStackTrace();
                    result.success = "";
                }

                return result;
    });
}
==>
@Override
public CompletableFuture<getServiceMetadata_result> apply(I iface, getServiceMetadata_args args) {
   getServiceMetadata_result result = new getServiceMetadata_result();

   CompletableFuture<getServiceMetadata_result> completableFutureResult = 
                    new CompletableFuture<getServiceMetadata_result>();

   try (InputStreamReader isr = new InputStreamReader(GoodsAdminServiceCodec.class.getClassLoader().getResourceAsStream("com.today.api.goods.service.GoodsAdminService.xml"));
       BufferedReader in = new BufferedReader(isr)) {
                    int len = 0;
                    StringBuilder str = new StringBuilder("");
                    String line;
                    while ((line = in.readLine()) != null) {

                        if (len != 0) {
                            str.append("\r\n").append(line);
                        } else {
                            str.append(line);
                        }
                        len++;
                    }
                    result.success = str.toString();

                } catch (Exception e) {
                    e.printStackTrace();
                    result.success = "";
                }

   completableFutureResult.complete(result);
   return completableFutureResult;

}
```
- [X] json支持thrift压缩二进制协议
- [ ] 配置中心/IDL基本配置项(超时,路由,负载均衡)
- [ ] zk改造

## 文档站点

- [X] 服务接口页面结构体弹窗显示
- [X] 服务接口页面,接口返回描述错误
- [X] 支持事件结构体的展示
- [ ] 服务接口权限配置

## source compose

- [ ] 支持git submodule模式
- [ ] 忽略对github的推送

## 工具

- [ ] 16进制/二进制报文解析
把DumpUtil打印出来的byteBuf解析出来
```
02-05 10:47:29 027 pool-1-thread-39 ERROR - =======[
00 00 01 b6 02 01 00 00 00 00 19 0b 00 01 00 00  ................
00 2e 63 6f 6d 2e 74 6f 64 61 79 2e 61 70 69 2e  ..com.today.api.
73 75 70 70 6c 69 65 72 2e 73 65 72 76 69 63 65  supplier.service
2e 53 75 70 70 6c 69 65 72 53 65 72 76 69 63 65  .SupplierService
0b 00 02 00 00 00 0e 63 72 65 61 74 65 53 75 70  .......createSup
70 6c 69 65 72 0b 00 03 00 00 00 05 31 2e 30 2e  plier.......1.0.
30 0b 00 04 00 00 00 0a 4a 73 6f 6e 43 61 6c 6c  0.......JsonCall
65 72 02 00 15 00 0d 00 17 0b 0b 00 00 00 00 00  er..............
0c 00 01 0b 00 01 00 00 00 01 7a 08 00 02 00 00  ..........z.....
00 01 08 00 03 00 00 00 01 0b 00 04 0b 00 05 0b  ................
00 06 0b 00 07 08 00 08 00 00 00 30 0b 00 09 00  ...........0....
00 00 01 7a 0b 00 0b 0b 00 0a 0b 00 0c 00 00 00  ...z............
03 e5 9c a8 0b 00 0e 00 00 00 0b 31 33 38 37 31  ...........13871
34 31 35 34 36 36 0b 00 0d 08 00 0f 00 00 00 01  415466..........
08 00 10 00 00 00 0a 08 00 11 00 00 00 01 0b 00  ................
12 00 00 00 02 31 30 0b 00 13 00 00 00 02 31 30  .....10.......10
0b 00 14 00 00 00 02 31 30 0b 00 15 00 00 00 03  .......10.......
e5 9c a8 0b 00 16 00 00 00 03 e5 9c a8 0b 00 17  ................
00 00 00 03 e5 9c a8 0b 00 1c 00 00 00 03 e5 9c  ................
a8 0f 00 1d 0c 00 00 00 01 0b 00 01 00 00 00 03  ................
e5 9c a8 0b 00 02 00 00 00 03 e5 9c a8 0b 00 03  ................
00 0f 00 1e 0c 00 00 00 01 0b 00 01 00 00 00 0e  ................
48 55 41 5a 48 4f 4e 47 43 41 49 47 4f 55 0b 00  HUAZHONGCAIGOU..
07 00 00 00 05 57 55 48 41 4e 0b 00 02 00 00 00  .....WUHAN......
0d 57 55 48 41 4e 4c 45 4e 47 43 41 4e 47 0b 00  .WUHANLENGCANG..
03 00 00 00 08 4c 45 4e 47 44 4f 4e 47 08 00 04  .....LENGDONG...
00 00 00 01 04 00 05 40 24 00 00 00 00 00 00 08  .......@$.......
00 06 7f ff ff ff 00 00 00 03                    ..........
```

# 2.0.2-SNAPSHOT - March 2018
分布式事务重构

服务监控重构

配置中心-cmd

服务依赖

sourceCompose改造

# 2.0.3-SNAPSHOT - April 2018
配置中心-gui

日志

调用链跟踪

线上诊断

# 2.0.4-SNAPSHOT - May 2018
开发者手册

服务治理

部署平台

# 2.0.5-SNAPSHOT - June 2018
告警平台

监控平台??
