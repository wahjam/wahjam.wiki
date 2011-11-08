# Concepts

TODO

Client
Server
User
Channel
Interval
Beats Per Minute (Tempo)
Beats Per Interval

# Protocol

The protocol uses a TCP network connection.  All values are in little endian
representation so that the least significant byte comes first.

## Message Header
Client and server messages start with the following header:

    Offset Type     Field
    0x0    uint8_t  Type
    0x1    uint32_t Length (bytes, not including header)
    0x5    ...      Payload

Each supported command in the protocol has a Type value.  All message types,
their payload layout, and their semantics are described below.

## Message Types

### Server Auth Challenge (0x00)
First message when a new client connection is accepted.  The payload layout is:

    Offset Type       Field
    0x0    uint8_t[8] Challenge
    0x8    uint32_t   Server Capabilities
    0xc    uint32_t   Protocol Version
    0x10   ...        License Agreement (NUL-terminated)

The Protocol Version field should contain 0x00020000.

If the Server Capabilities field has bit 0 set then the License Agreement is
present.

The Server Capabilities field bits 8-15 contains the client keepalive interval
in seconds.  The client sends a Keepalive message if it has sent no messages
for the interval.

The client responds with the Client Auth User message.

### Server Auth Reply (0x01)
Server reply to Client Auth User.  The payload layout is:

    Offset Type    Field
    0x0    uint8_t Flag
    0x1    ...     Error Message (NUL-terminated, variable-length)
    x+0x0  uint8_t Max Channels

The Error Message field is optional.  If it is omitted then the Max Channels
field is also missing.

If authentication succeeded then Flag field bit 0 is set.  On success the Error
Message field may be present and contains an updated username.

If authentication failed then Error Message may be present and contains a
human-readable string describing the error.

The Max Channels field is the maximum number of channels per user.

The client responds with Client Set Channel Info.

### Server Config Change Notify (0x02)
Informs clients that bpm/bpi have changed.  The payload layout is:

    Offset Type     Field
    0x0    uint16_t Beats Per Minute
    0x02   uint16_t Beats Per Interval

Changing bpm/bpi takes effect on the next interval.

### Client Auth User (0x80)
Client reply to Server Auth Challenge message.  The payload layout is:

    Offset Type        Field
    0x0    uint8_t[20] Password Hash (binary hash value)
    0x14   ...         Username (NUL-terminated variable-length)
    x+0x0  uint32_t    Client Capabilities
    x+0x4  uint32_t    Client Version

The Password Hash field is calculated by SHA1(SHA1(username + ":" + password) +
challenge).

If the user acknowledged a license agreement from the server then Client
Capabilities bit 0 is set.

The server responds with Server Auth Reply.

### Client Set Channel Info (0x82)
Channel parameters from a client.  The payload layout is:

    Offset Type     Field
    0x0    uint16_t Channel Parameter Size (bytes)
    0x2    ...      Channel Name (NUL-terminated, variable-length)
    x+0x0  int16_t  Volume (dB gain, 0=0dB, 10=1dB, -30=-3dB, etc)
    x+0x2  int8_t   Pan [-128, 127]
    x+0x3  uint8_t  Flags
    x+0x4  ...      Zero Padding (up to Channel Parameter Size)

Each channel has its parameters added to the message so there may be zero or
more channels described in one message.  If there are no channels then the
payload is empty and zero length.

TODO document Flags field

### Client Keepalive (0xfd)
Sent periodically by client.  It has no payload.