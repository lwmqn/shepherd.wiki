| Interface                       | LWM2M  | LWMQN              |
|---------------------------------|--------|--------------------|
| **Bootstrap**                   | O      | Simple auth.       |
| **Client Registration**         |        |                    |
| Register                        | O      | O                  |
| Deregister                      | O      | O                  |
| Update                          | O      | O                  |
| Schedule                        | Q mode | Schedule (Note[1]) |
| **Device Mgmt and Service En.** |        |                    |
| Read                            | O      | O                  |
| Discover                        | O      | O                  |
| Write                           | O      | O                  |
| Write Attributes                | O      | O                  |
| Exectue                         | O      | O                  |
| Create                          | O      | X (Note[2])        |
| Delete                          | O      | X (Note[2])        |
| Ping                            | X      | O                  |
| Announce                        | X      | O                  |
| **Information Reporting**       |        |                    |
| Observe                         | O      | O (Note[3])        |
| Notify                          | O      | O                  |
| Cancel Observation              | O      | O                  |

Note:  
1. LWMQN has an interface for clients to checkin and checkout from the network. Once checked out, a client can be powered down mode (deep sleep) or even powered off.  
2. LWMQN doesn't support create and delete to keep things simple, this is for the reasons of security and constrained environment at client-side (machines).  
3. At this moment, LWMQN doesn't support the observation upon an _Object_.  