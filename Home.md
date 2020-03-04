## Implementation of ZRTP key exchange protocol

Media clients such as VoIP clients may use this library to negotiate and exchange encryption keys using the
media connection, usually RTP. After negotiation the keys the client application switches to SRTP to send and
receive end-to-end encrypted data. ZRTP does not require and is not bound to a signaling protocol like SIP, however
may use data transmitted by the signaling protocol.

### How to use ZRTP 