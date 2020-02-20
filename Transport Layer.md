DUCTdb is implemented using Apple's Network Framework based on a HTTP/2 **like** protocol. 

## Establishing a connection

As soon as the connection is established the client must send the following 24 octet header. And may also send the SETTINGS frame immediately following.

    0x505249202a20485454502f322e300d0a0d0a534d0d0a0d0a

Immediately following its receipt the server will send its preface frame that is actually an empty SETTINGS frame. The Server may also send a settings frame following its preface. 

At this time the following settings are recognized: 

| SETTING | PAYLOAD |
|------------|-------------|
| ENABLE_PUSH | 0x02 |
| MAX_CONCURRENT_STREAMS | 0x03 |


The SETTINGS frame is acknoledged by the settings ACK frame on either side for them to take affect. However the settings are not negotiable. 

The SETTING frames __must__ be sent by both endpoints at the start of any connection and may also be sent at other times. 

## Frame Formats

Frame formats are implemented as described by the [spec](https://httpwg.org/specs/rfc7540.html#FramingLayer). The 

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

The 24 bit payload length is 0 if there is no payload. The following are HTTP/2 frame types:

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

For example following setting frame informs the server that it is accepting push frames and it is requesting that the server handle a maimum of 128 concurrent streams. 

    00000C 04 00 00000000 0002 00000000 0003 00000080
    
The SETTINGS frame is acknowledged by an empty SETTINGS and the flag value of `0x01` as follows:

    000000 04 01 00000000 

The connection is assumed to be established when setting frames are received by both end points. However default settings may be assumed and connection may proceed even without the settings frame being received. 

At this time only TCP connections are supported. 

## STREAMS
HTTP/2 streams are not implemented at this time. 