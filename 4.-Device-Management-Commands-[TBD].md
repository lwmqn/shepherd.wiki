# [TBD] DON'T READ! NOT FINISHED YET!
## Read
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `0`  or string id `'read'`                                                                |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then all the Object Instances of the Object are returned.    |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then the whole Object Instance is returned.                         |

    - example

```js
{
    transId: 12,
    cmdId: 0,
    oid: 3302,
    iid: 0,
    rid: 3
}
```

* Response from Client to Server  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `0`  or string id `'read'`                                                                |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then `data` will be the returned data of  Object Instances   |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 205 (Content), 404 (NotFound), 405 (MethodNotAllowed)                                                                     |
| data     | Depends          | Required  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 0,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 205,
    data: 'hello world'
}
```

## Discover
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `2`  or string id `'discover'`                                                            |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then all the Object Instances of the Object are returned.    |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then the whole Object Instance is returned.                         |

- example

```js
{
    transId: 12,
    cmdId: 2,
    oid: 3302,
    iid: 0,
    rid: 3
}
```

* Response from Client to Server  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `2`  or string id `'discover'`                                                            |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then `data` will be the returned data of  Object Instances   |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 205 (Content), 404 (NotFound), 405 (MethodNotAllowed)                                                                     |
| data     | Object           | Required  |                                                                                                                           |

    - example

[TODO] check for (1) Object (2) Object Instance (3) Resource

```js
(1) Object
{
    transId: 12,
    cmdId: 2,
    oid: 3302,
    iid: null,
    rid: null,
    status: 205,
    data: {
        attrs: {
            pmin: 5,
            pmax: 120,
            resrcList: {
                0: [ 1, 2, 3, 4, 6 ],
                1: [ 2, 6, 25 ]
            }
        }
    }
}

(2) Object Instance
{
    transId: 12,
    cmdId: 2,
    oid: 3302,
    iid: 0,
    rid: null,
    status: 205,
    data: {
        attrs: {
            pmin: 5,
            pmax: 120,
        }
    }
}


(3) Resource
{
    transId: 12,
    cmdId: 2,
    oid: 3302,
    iid: 0,
    rid: 2,
    status: 205,
    data: {
        attrs: {
            pmin: 5,
            pmax: 120,
            lt: 200
        }
    }
}
```

## Write
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `1`  or string id `'write'`                                                                |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then all the Object Instances of the Object are returned.    |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then the whole Object Instance is returned.                         |
| data     | Depends          | Required  | Value, The new value to update the Resource.                                                                              |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: 'hello'
}
```

* Response from Client to Server  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `2`  or string id `'write'`                                                               |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then `data` will be the returned data of  Object Instances   |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 404 (NotFound), 405 (MethodNotAllowed)                                                                     |
| data     | Depends          | Required  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'hello'
}
```

## Write Attributes
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `3`  or string id `'writeAttrs'`                                                          |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then all the Object Instances of the Object are returned.    |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then the whole Object Instance is returned.                         |
| data     | Object           | Required  | Attributes                                                                                                                |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: {
        pmin:,
        pmax:,
        gt:,
        lt:,
        stp:,
        cancel:
    }
}
```

* Response from Client to Server [TODO] 
    - `{ transId, cmdId, oid, iid, rid, status }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `3`  or string id `'writeAttrs'`                                                          |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Optional  | Allocates the Object Instance to read. If no `iid` is given, then `data` will be the returned data of  Object Instances   |
| rid      | Number \| String | Optional  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 404 (NotFound), 405 (MethodNotAllowed)                                                                     |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'hello'
}
```

## Execute
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to execute                                                                                         |
| data     | Array            | Required  | The arguments of the execution                                                                                            |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: [ 'foo', 'bar', { x: 3, y: 20 } ]
}
```

* Response from Client to Server 
    - `{ transId, cmdId, oid, iid, rid, status, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 400 (BadRequest), 404 (NotFound), 405 (MethodNotAllowed), 500 (InternalServerError)                        |
| data     | Array            | Optional  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 4,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'job done'
}
```

## Create
* Not supported

## Delete
* Not supported


## Observe [TODO]
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to execute                                                                                         |
| data     | Array            | Required  | The arguments of the execution                                                                                            |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: [ 'foo', 'bar', { x: 3, y: 20 } ]
}
```

* Response from Client to Server 
    - `{ transId, cmdId, oid, iid, rid, status, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 400 (BadRequest), 404 (NotFound), 405 (MethodNotAllowed), 500 (InternalServerError)                        |
| data     | Array            | Optional  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 4,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'job done'
}
```

## Notify [TODO]
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to execute                                                                                         |
| data     | Array            | Required  | The arguments of the execution                                                                                            |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: [ 'foo', 'bar', { x: 3, y: 20 } ]
}
```

* Response from Client to Server 
    - `{ transId, cmdId, oid, iid, rid, status, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 400 (BadRequest), 404 (NotFound), 405 (MethodNotAllowed), 500 (InternalServerError)                        |
| data     | Array            | Optional  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 4,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'job done'
}
```

## Ping [TODO]
* Request from Server to Client  
    - `{ transId, cmdId, oid, iid, rid }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to execute                                                                                         |
| data     | Array            | Required  | The arguments of the execution                                                                                            |

    - example

```js
{
    transId: 12,
    cmdId: 1,
    oid: 3302,
    iid: 0,
    rid: 3,
    data: [ 'foo', 'bar', { x: 3, y: 20 } ]
}
```

* Response from Client to Server 
    - `{ transId, cmdId, oid, iid, rid, status, data }`

| Filed    | Type             | Mandatory | Description                                                                                                               |
|----------|------------------|-----------|---------------------------------------------------------------------------------------------------------------------------|
| transId  | Number           | Required  | An identifier of this transaction                                                                                         |
| cmdId    | Number \| String | Required  | Command id, can be a numeric id `4`  or string id `'execute'`                                                             |
| oid      | Number \| String | Required  | Allocates the Object                                                                                                      |
| iid      | Number \| String | Required  | Allocates the Object Instance                                                                                             |
| rid      | Number \| String | Required  | Allocates the Resource to read. If no `rid` is given, then `data` will be the returned data of  a single Object Instance  |
| status   | Number           | Required  | 204 (Changed), 400 (BadRequest), 404 (NotFound), 405 (MethodNotAllowed), 500 (InternalServerError)                        |
| data     | Array            | Optional  |                                                                                                                           |

    - example

```js
{
    transId: 12,
    cmdId: 4,
    oid: 3302,
    iid: 0,
    rid: 3,
    status: 204,
    data: 'job done'
}
```