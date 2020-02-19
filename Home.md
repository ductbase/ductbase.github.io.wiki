## API

Based on the [HTTP/2 protocol](https://httpwg.org/specs/rfc7540.html#FrameHeader) with limitations. Primerly there is no need to account for headers at this time. 

## Establishing a connection

The client initiates a connection by first saending a http/2 preface message, which consists of the following 24 octets:

    0x505249202a20485454502f322e300d0a0d0a534d0d0a0d0a

The client should then send the SETTINGS frame that may immediately follow the client preface. The first frame sent by the server will be the settings frame. The server setting frame must be acknoledged by the client. Likewise the server will acknowledge the client settings frame. 

The server will acknowledge only the following settings:

| SETTING | PAYLOAD |
|------------|-------------|
| ENABLE_PUSH | 0x02 |
| MAX_CONCURRENT_STREAMS | 0x03 |

The SETTINGS frame on either side must be acknoledged by a ACK frame before the settings can take affect. The SETTINGS ACK frame is an empty SETTINGS frame with flag set to `0x01`.

The SETTING frames __must__ be sent by both endpoints at the start of any connection and may laso be sent at other times. 

## HTTP/2 Transport Layer Frame Formats

Frame formats are implemented as described by the [spec](https://httpwg.org/specs/rfc7540.html#FramingLayer). See comments in data DUC Operation data models for application layer data formats. The standard frame is as follows:

```
+-----------------------------------------------+
|             Payload Length (24)               |
+---------------+---------------+---------------+
|   Type (8)    |   Flags (8)   |
+-+-------------+---------------+-------------------------------+
|R|                 Stream Identifier (31)                      |
+=+=============================================================+
|                   Frame Payload (0...)                      ...
+---------------------------------------------------------------+

```

The 24 bit payload length is 0 if there is no payload. The following are the standard HTTP/2 frame types:
 
|Type | Description |
|-------|--------------|
| DATA (0x00) | Data passed to application |
| HEADERS (0x01) | HTTP headers, generally unused in this implentation |
|~~PRIORITY (0x02)~~ | Stream priority |
| ~~RST_STREAM (0x03)~~ | Reset a stream |
| ~~SETTING (0x04)~~ | Settings frame. Empty for now |
| PUSH_PROMISE (0x5) | Used when server wants to initiate a send without a request |
| PING (0x6) | Check if the server is live |
| GOAWAY (0x7) | Close a connection and also used to transmit an internal error that cannot be revcovered from |
| ~~WINDOW_UPDATE  (0x8)~~ | |


### SETTINGS and SETTINGS Acknowledgement

Each setting is defined in 6 cotects where the first two octets identify the setting and the next four the value passed. 

```
+-------------------------------+
|       Identifier (16)         |
+-------------------------------+-------------------------------+
|                        Value (32)                             |
+---------------------------------------------------------------+
```

The following setting frame informs the server that it is accepting push frames and it is requesting that the server handle a maimum of 128 concurrent streams. 

    00000C 04 00 00000000 0002 00000000 0003 00000080
    
These are the only two settings accepted at this time. Please see the http2 docs for a complete list of settings. The settings frame is acknoledged by a `0x04` flag and zero length payload as follows:

    000000 04 01 00000000 

The connection is assume to be established when setting frames are received by both endpoints. The `ACK` is preferable but not guaranteed to be sent or received. If it is not received the sender may not assume that the server will be able to handle the requested settings. 

## Application Layer Operations

DUCTdb maintains a ledger of all operations performed. The root of the ledger is a stem cell. Application layer operations are in the following format. 

```
+---------------+---------------+
|  Reserved (7) | Operation (8) |
+---------------+---------------+-------------------------------+
|           Application data in JSON or BSON                    |
+---------------------------------------------------------------+
```

See the datamodel for operation codes. 

| Operation             | Data           | Response                 | 
|---------------------|--------------| ------------------------| 
| `SIGNUP`               | `{ "email": "user email", "password": "password",  "name": "User Name", "cellPhone": "+1-000-000-0000" }`  | `{"success": true, "uuid": [UInt8[0..<16]}]` |  
| `VALIDATE_EMAIL` | `{ "userId": "users uuid", "code": "919918" }` | `{"success": true }` |
| `LOGIN` |  `{ "userId": "user email", "password": "password" }` |  `{"success": true }` |
| `CREATE_STEM_CELL` |  |  `{"success": true }` |



The service may return `success` attribute and may not. In case it is not present `success` should be assumed. In case of an error, the json may return an error code and an optional error description as follows:

```
{
    "success": false,
    "errorCode": UInt8,
    "message": "Descriptive message"
}
```


| Error            | Data           | Response                 | 
|---------------------|--------------| -----------------------| 
| `SIGNUP`               | `{ "email": "user email", "password": "password",  "name": "User Name", "cellPhone": "+1-000-000-0000" }`  | `{"success": true, "uuid": [UInt8[0..<16]}]` |  
| `EMAIL_VALIDATE` | `{ "userId": "users uuid", "code": "919918" }` | `{"success": true }` |
| `LOGIN` |  `{ "userId": "user email", "password": "password" }` |  `{"success": true }` |
| `ACCESS_CREATE` |  `{ "userId": "last-four", "access-level": "readonly or admin or write"}` |  `{"success": true }` |
"userId": "user email",


```
[UInt8[0..<16]:     Represents an array of 16 integers of bytes size each.

```

#### Create a Stem Cell
The stem cell is created for a path and all further updates are relative to that path. The paths for all the stem cells cannot overlap. For example you cannot create a stem cell with the path `/customers/accounts` if you have already created a stem cell for the root path `/customers`. The path must start with a `/`. If you create a cell with the `/` path, that can be the only stem cell in your database. Do not include any blank spaces in the path and it must be coded in .utf8 and cannot be longer than `2048 bytes`. 

```
+-+-------------+---------------+-------------------------------+
|B|   Reserved (7)|          0x10 |          Path length        |
+-+-------------+---------------+-------------------------------+
|                      Root document path                       |
+---------------------------------------------------------------+

Response: 

{
    "success": true,
    "cellId": UInt8[0..<16]
}

{
    "success": false,
    "errorCode": UInt8,         // 0 if no error
    "message": "optional description"
}

Error Codes: 

0x01:   Please login
0x10:   Internal Error
0x11:   Overlapping document path
0x12:   Malformed path
```

#### List stem cells
List all of the stem cells owned by this user or the user has access to.  Access list is not returned for the stem cell if the user is not the owner. 

```
+---------------+---------------+-
| Reserved (8)  |          0x11 | 
+---------------+---------------+

Response: 

{
    "success": true,
    "stemCells": [
        {
            "path": "/root-path",
            "isOwner": true,
            "cellId": UInt8[0..<16]
            "accessList": [
                {
                    "userId": "last-5 of user guid",
                    "userName": "user-name",
                    "access": "read-only | read-write | admin"
                }
            ]
        }, 
        {
            "path": "/root-path",
            "isOwner": false, 
            "cellId": UInt8[0..<16]
            ]
        }
    ]
}

Error Codes: 

0x01:   Please login
0x10:   Internal error
```
#### Add user
Add a user to the access list for a stem-cell. The last 5 of the user's uuid is needed by the owner who will generate a code that the owner can send to the user. The user calls a service to add him/her self to the access list. First `create access code` method is called by the owner.

```
CREATE ACCESS CODE

+---------------+---------------+
| Reserved (8)  | 0x00          |
+---------------+---------------+-------------------------------+
|                                                               |
|  { "userId": "user email", "userId": "last-4 only" } in utf8  |
|                                                               |
+---------------------------------------------------------------+


Response:

{
    "success": true | false, 
    "accessCode": "xxxxxx",
    "expiresOn" : epochTime
}

0x01:   Please login
0x10:   Internal error
```

The user for whome the access code is generated must submit the following within the time specified. The user must be logged in. 

```
ACCEPT ACCESS:

+---------------+---------------+
| Reserved (8)  | 0x00          |
+---------------+---------------+-------------------------------+
|                                                               |
|  { "accessCode": "xxxxx" } in utf8  |
|                                                               |
+---------------------------------------------------------------+


Response:

{
    "success": true | false
}

0x01:   Please login
0x10:   Internal error

```


| Error | Description |
|-------|--------------|
| DATA (0x00) | Data passed to application |


#### Create Operation

Record a `create` operation in the ledger. The operation must supply the `next cell name` where the operation is to be stored, which is only available in the last record in the ledger. If the user does not (yet) posess the last cell in the ledger it may peform a `LEDGER FETCH` operation to get to the last one. 





