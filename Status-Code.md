# [TBD]

| Status Code               | Description                                                                                                                                                                              |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 (Ok)                  | Everything is fine                                                                                                                                                                       |
| 201 (Created)             |                                                                                                                                     |
| 202 (Deleted)             |                                                                                                                                     |
| 204 (Changed)             |                                                                                                                                     |
| 205 (Content)             |                                                                                                                                     |
| 400 (BadRequest)          | There is an unrecognized attribute/parameter within the request message                                                                                                                  |
| 401 (Unauthorized)        |                                                                                                                                     |
| 404 (NotFound)            | The Client not found                                                                                                                                                                     |
| 405 (MethodNotAllowed)    | If you are trying to change either `clientId` or `mac`, to read something unreadable, to write something unwritable, and execute something unexecutable, then you will get this response |
| 408 (Timeout)             |                                                                                                                                     |
| 409 (Conflict)            |                                                                                                                                     |
| 500 (InternalServerError) | The Client has some trouble                                                                                                                                                              |
