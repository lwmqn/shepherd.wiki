# [TBD]
# LWMQN Channels
  
* LWMQN equipped several channels to implement the LWM2M interfaces based on MQTT pub/sub approach.
* These channels are MQTT topics, and such special topics are named as _**channels**_ to distinguish from generic topics.
  
<br />

## Topic and Message in Each Channel

* Client Pub / Server Sub
    * request/response working together for: read, discover, write, write attributes, execute, observe, and ping

    | Channel     | Topic (String)           | Message (JSON)                                     |
    |-------------|--------------------------|----------------------------------------------------|
    | register    | `register/${clientId}`   | `{ transId, lifetime, ip, mac, version, objList }` |
    | deregister  | `deregister/${clientId}` | `{ transId }`                                      |
    | update      | `update/${clientId}`     | `{ lifetime, ip, version, objList }`               |
    | shcedule    | `shcedule/${clientId}`   | `{ sleep, duration }`                              |
    | ping        | `ping/${clientId}`       | `{ transId }`                                      |
    | announce    | -                        | -                                                  |
    | request     | -                        | -                                                  |
    | response    | `response/${clientId}`   | `{ transId, cmdId, status, data }`                 |
    | notify      | `notify/${clientId}`     | `{ oid, iid, rid, data }`                          |


* Client Sub / Server Pub

    | Channel     | Topic (String)                    | Message (JSON)                                              |
    |-------------|-----------------------------------|-------------------------------------------------------------|
    | register    | `register/response/${clientId}`   | `{ transId, status }`                                       |
    | deregister  | `deregister/response/${clientId}` | `{ transId, status }`                                       |
    | update      | `update/response/${clientId}`     | `{ status }`                                                |
    | ping        | `ping/response/${clientId}`       | `{ status }`                                                |
    | announce    | `announce`                        | Any thing can be serialized which depends on implementation |
    | request     | `request/${clientId}`             | `{ transId, cmdId, oid, iid, rid, data }`                   |
    | response    | -                                 | -                                                           |
    | notify      | `notify/response/${clientId}`     | `{ status }`                                                |

<br />

## Message Schema

* register
* deregister
* update
* ping
* announce

* request/read

* request/discover

* request/write

* request/writeAttrs

* request/execute

* request/create

* request/delete

* request/ping

* request/ping

