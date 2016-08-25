## Messaging Examples

### Register

* Client pub a register request
```js
    {
        transId: 12,
        lifetime: 86400,
        ip: '192.168.1.18',
        mac: 'd8:fe:e3:e5:9f:3b',
        version: '0.0.1',
        objList: {
            '3301': [ 0 ],
            '3302': [ 6 ],
            '3303': [ 0, 1, 18 ]
        }
    }
```
* Server pub back a register response
```js
{
    transId: 12,
    status: 201     // Created
}
```

### Deregister
- Client pub a deregister request
```js
{
    transId: 231
}
````
- Server pub back a deregister response
```js
{
    transId: 231,
    status: 202     // Deleted
}
```

### Update
- Client pub an update request
```js
{
    transId: 176,
    lifetime: 86400,            // optional
    ip: '192.168.1.18',         // optional
    version: '0.0.1',           // optional
    objList: {                  // optional
        '3301': [ 0 ],
        '3302': [ 6 ],
        '3303': [ 0, 1, 18 ]
    }
}
````
- Server pub back an update response
```js
{
    transId: 176,
    status: 204     // Changed
}
```

### Schedule
- Client pub a checkin/checkout indication
```js
// (1) Checkin
{
    transId: 88,
    sleep: false
}

// (2) Checkout
{
    transId: 88,
    sleep: true
}

// (3) Checkout with a duration
{
    transId: 88,
    sleep: true,
    duration: 600   // will wake up after 600 seconds
}
````
- Server pub back a checkin/checkout acknowledgement
```js
// Response for case (1), (2), and (3)
{
    transId: 88,
    status: 200     // OK
}
```

### Ping
- Client pub a ping request
```js
{
    transId: 241
}
````
- Server pub back a ping response
```js
{
    transId: 241,
    status: 200     // OK
}
```

### Announce
- Client pub: **none**
- Server pub an announcement: Any thing can be serialized

### Request/Response
- **Server Pub** via **request** channel
```js
{
    transId: 26,
    cmdId: 
    oid:
    iid:
    rid:
    data: 
}
````
- **Client Pub** via **response** channel
```js
{
    transId: 26,
    cmdId: 
    status: 
    data: 
}
```

### Notify
- Client pub a notify indication
```js
{
    transId: 36,
    oid: x,
    iid: x,
    rid: x,
    data: x
}
````
- Server pub back a notify acknowledgement
```js
{
    transId: 36,
    status: 204     // Changed
}
```
