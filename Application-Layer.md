Application layer requests and responses are conducted via the DATA frame (x00). 


Data Frame Format
```
+-----------------------------------------------+
|             Payload Length (24)               |
+---------------+---------------+---------------+
|   0x00        |   Flags (8)   |
+-+-------------+---------------+-------------------------------+
|R|                 Stream Identifier (31)                      |
+=+=============================================================+
| Pad length (8)|
+---------------+---------------+
|   Reserved    |   Operation   |
+---------------+---------------+-------------------------------+
|                    Operation Data (JSON/BSON/?)               |
+---------------------------------------------------------------+
|                           Padding                             |
+===============================================================+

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




