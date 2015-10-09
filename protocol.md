# http

## register
```
PUT /register
{
  "userId": [int16],
  "protocol": [protocol]
}
{
  "result": [boolean]
}
```

### protocol
  - *1* http
  - *2* binary
  - *3* both

## issue
```
GET /issue
```
```
{
  "result": [int96]
}
```

## servers
```
GET /servers
```
```
[
    {
        "userId": [int16],
        "rank": [int16],
        "ip": [string],
        "protocol": [protocol]
    },
    ...
]
```

## distribute
```
POST /distribute
{
  "userId": [int16],
  "problem": [int96]
}
```
```
{
  "result": true
}
```

## answer
```
PUT /answer
{
  "problem": [int96],
  "pn1": [int32],
  "pn2": [int32],
  "pn3": [int32]
}
```
```
{
  "result": [boolean]
}
```

## ping
```
POST /ping
```

## pong
```
POST /pong
```

## error
```
{
  "error": error-code
}
```
- *500* unknown error


***

# binary

```
[message-length]
[message-type]
[fields...]
```

## register [0x01]
```
[userId:int16]
[protocol:int8]
```
```
[bool]
```

### protocol
  - http [0x1]
  - binary [0x2]
  - both [0x3]

## issue [0x02]
```
nothing
```
```
[int96]
```

## servers [0x03]
```
nothing
```
```
[count:int16]
[userId:int16]
[rank:int16]
[ip:char(15)]
[protocol:int8]
...
```

## distribute [0x04]
```
[userId:int16]
[problem:int96]
```
```
[bool]
```

## answer [0x05]
```
[problem:int96]
[pn1:int32]
[pn2:int32]
[pn3:int32]
```
```
[bool]
```

## ping [0x06]
```
nothing
```

## pong [0x07]
```
nothing
```

## error [0xFF]
```
[errorCode:int16]
```
- unknown error [0x1F4]