<a name="Overview"></a>
## 1. Overview

Lightweight MQTT machine network ([**LWMQN**](http://lwmqn.github.io)) is an open source project that follows part of [**OMA LWM2M v1.0**](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0) specification to meet the minimum requirements of machine network management.  

Here is a [**demo webapp**](https://github.com/lwmqn/lwmqn-demo) that shows a simple smart home application built with LWMQN.  
![LWMQN Network](https://raw.githubusercontent.com/lwmqn/documents/master/media/lwmqn_net.png)

* **Build Your IoT Network without Cloud Service**
    - LWMQN offers a solution of establishing a _**Local Area Machine Network**_ with MQTT.
    - Cloud becomes an option. LWMQN Server is your local machine gateway and application runner. But if you like to let your machines go up cloud, why not? It's node.js!

* **LWM2M-like Interfaces and Smart Object Model**
    - Not only has the LWM2M-like interfaces, LWMQN also utilizes the [IPSO Smart Object](http://www.ipso-alliance.org/) as its fundamental of resource organization, this leads to a comprehensive and consistent way in describing real-world gadgets.
    - Everything has been well-organized to ease the pain for you to create RPC interfaces for your webapps, such as RESTful and websocket-based APIs.

* **mqtt-shepherd and mqtt-node libraries**
   - LWMQN project provides you with a server-side **mqtt-shepherd** library and a machine-side [**mqtt-node**](https://github.com/lwmqn/mqtt-node) library to run your machine network with JavaScript and node.js. By these two libraries and node.js, you can have your own authentication, authorization and encryption subsystems to secure your network easily.


## LWMQN Server: mqtt-shepherd
* This module, **mqtt-shepherd**, is an implementation of LWMQN server that can run on platforms equipped with node.js.
* It is a server-side application framework with functionality of network and devices management, e.g. permission of device joining, device authentication, reading resources, writing resources, observing resources, and executing procedures on remote devices.  
* It's easy to allocate and query resources on remote devices with an URI-style *path* in the shape of `'oid/iid/rid'`. In the following example, both of these two requests is to remotely read the sensed value from a temperature sensor on a machine.
    ```js
    qnode.readReq('temperature/0/sensorValue', function (err, rsp) {
        console.log(rsp); // { status: 205, data: 18 }
    });

    qnode.readReq('3304/0/5700', function (err, rsp) {
        console.log(rsp); // { status: 205, data: 18 }
    });
    ```

**Note**:  
* IPSO uses **_Object_**, **_Object Instance_** and **_Resource_** to describe the [hierarchical structure](https://github.com/PeterEB/smartobject#1-overview) of resources, where `oid`, `iid`, and `rid` are identifiers of them respectively used to allocate resources on a Client Device.  
* An IPSO **_Object_** is like a Class, and an **_Object Instance_** is an entity of such Class. For example, when you have many 'temperature' sensors, you have to use an unique `iid` on each Object Instance to distinguish one entity from the other.  

#### Acronyms and Abbreviations
* **Server**: LWMQN server
* **Client** or **Client Device**: LWMQN client (machine)
* **MqttShepherd**: Class exposed by `require('mqtt-shepherd')`  
* **MqttNode**: Class to create a software endpoint(proxy) of a remote Client Device on the server
* **qserver**: Instance of MqttShepherd Class 
* **qnode**: Instance of MqttNode Class  
