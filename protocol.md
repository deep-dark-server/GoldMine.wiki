# http

## register
```
PUT /register
{
  "userId": [short],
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
  "result": [96bit-integer]
}
```

## servers
```
GET /servers
```
```
[
    {
        "userId": [short],
        "rank": [int],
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
  "userId": [short],
  "problem": [96bit-integer]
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
  "problem": [96bit-integer],
  "pn1": [32bit-integer],
  "pn2": [32bit-integer],
  "pn3": [32bit-integer]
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