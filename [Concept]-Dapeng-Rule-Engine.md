
```
rule     : left '=>' right
left     : matcher (';' matcher)*
matcher  : id 'match' pattern (',' pattern)*
pattern  : '~' pattern
         | "string"
         | """multi-line-string no escape"""
         | x"string"
         | x"""string${id}string"""   -- string interpolation support
         | number
         | number..number  -- range"number..number"
         | r"string"  -- regex
         | ip"1.2.3.4"
         | ip"1.2.3/24"
         | %"1024n+1"
         | %"1024n+1..10"
         | kv"key=value,key=value"
         | json"{any json}"
         | addr"1.2.3.4:80"
         | addr"1.2.3/24:80"
right.   :   action (',' action)*
action   :   name
         |   name '(' arg (',' arg)* ')'

```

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