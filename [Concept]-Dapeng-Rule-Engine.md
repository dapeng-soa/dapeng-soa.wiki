
```
rule     : ('cs' | 'cr' | ‘sr’ | ‘ss’) left '=>' right. —- client-send, client-recv, server-recv, server-send
left     : matcher (';' matcher)*
matcher  : var 'match' pattern (',' pattern)*
var      : id
         | @id —- match request field id
         | #id —- match response field id
         | var '.' id   —- var is a struct
         | var ‘*.’ id  —- var is an list or map, exists var[?].id match some pattern 
         | var '.' '@length'  -- var is a list or map, eval as var.length()
pattern  : '~' pattern
         | "string"   -- escape with \
         | 'multi-line-string no escape' -- no escape
         | x"string"  -- string interpolation 
         | x"string${id}string"   -- string interpolation support
         | number
         | number..number  -- range"number..number"
         | 'true'
         | 'false'
right.   :   action (',' action)*
action   :   name
         |   name '(' arg (',' arg)* ')'

```

support variables:
- callerIp, callerMid, callerIp, calleeMid, header fields etc.
- @field.fld1.fld2: thrift body fields
- @field.fld1*.fld2 match pattern: any field.fld1[?].fld2
- @field.fld1*.fld2*.fld3: match ant field.fld1[?].fld2[?].fld3
- @field.fld1.@length : field.fld1.length()
- env.HOST_IP: the HOST_IP enviroment or property  

supported patterns:
- rexgexp  r"\\d+" or r'\d+'
- range    range"1..10"
- ip       ip"1.2.3.4", ip"1.2.3/24"
- addr     addr"1.2.3.4:80" addr"1.2.3/24:80..90"
- kv       kv"k1=v1,k2=v2"
- mod      mod"1024n+1" mod"1024n+1..10"
- json     json"{name:'wangzx', scores:[1,2,3]}" json"{name:${@name}, scores:[1,2,3] }"
- error    error"100:message"

Actions:
- route( ip"1.2.3.4" | addr"1.2.3.4:80" )
- cookie( "storeId", @storeId)
- cookie( "_set", "set1")
- return( err"100:request fobbidden" )
- return( json"""{skuId: ${@skuId}}"""
- limit( lmt"100/s", err"" )
- dumpPacket
- freqLimit( callerIp, "10,100,1000") 

```
cs method match r”get.*” => route( ip”1.2.3.4” );
cs method match r”get.*”; @order.skus*.id match 100 => limit( rate”100/s” ); 
```