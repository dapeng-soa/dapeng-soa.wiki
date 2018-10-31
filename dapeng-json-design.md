## 性能测试


|序号|Json大小/kb|复杂度|次数/万次|耗时1/ms|耗时2/ms|备注|
|-|-|-|-|-|-|-|
|1|0.8|低|10|2198|1070|xx|
|2|0.8|高|10|4641|2513|xx|
|3|7|中|10|14898|11141|xx|
|4|5|高|10|21832|10646|xx|

## 特性清单
- [x] 基础数据结构支持(包括number, bool, String, enum, struct, map, list, set)
- [x] 嵌套list/set
- [x] 复杂数据结构的list/set
- [ ] null数据的处理
- [ ] Date类型处理
- [ ] Binary数据类型处理
- [ ] Byte数据类型的处理
- [ ] BitSet数据类型处理

## 代办事项
- [ ] 支持Thrift的CompactProtocol
- [ ] 性能测试
- [ ] ~~嵌套Map~~
- [ ] ~~复杂数据结构的Map~~

## 设计思路
新的dapeng Json序列化框架,支持根据服务的请求响应元数据, 直接实现json String<-->ByteBuf的相互映射, 省去了通过三方Json解析包(例如Jackson,FastJson等)的传统模式下的中间环节:json String<-->java object<-->ByteBuf. 少了一道序列化反序列化操作, 没有中间商赚差价, 性能理论上当然是最优的.

dapeng Json的实际性能也让人期待. 底层的json解析器借鉴了[Spray-json](https://github.com/spray/spray-json)的基于字符流的方式.
然后通过定义一个CallBack接口对解析过程中的各种数据结构进行回调.
```
public interface JsonCallback {

    void onStartObject() throws TException;
    void onEndObject() throws TException;

    void onStartArray() throws TException;
    void onEndArray() throws TException;

    void onStartField(String name) throws TException;
    void onEndField() throws TException;

    void onBoolean(boolean value) throws TException;
    void onNumber(double value) throws TException;
    void onNull() throws TException;

    void onString(String value) throws TException;
}
```

## 特殊数据类型的处理
### Enum
Json中支持以id或者name, 但最终传输的是id值.
``` 
如果是id,那么直接把id写入ByteBuf;
如果是name,那么转成id再写入ByteBuf.
```
