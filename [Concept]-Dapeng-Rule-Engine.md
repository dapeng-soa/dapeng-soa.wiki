
```
rule     : left '=>' right
left     : matcher (';' matcher)*
matcher  : id 'match' pattern (',' pattern)*
pattern  : '~' pattern
         | string
         | r"string"  -- regex
         | number
         | number..number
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
