# Implementation of ZRTP key exchange protocol

Media clients, such as VoIP clients, may use this library to negotiate encryption keys using the media connection,
for example RTP. Once the keys are available ZRTP does not use the media connection anymore, thus does not require
any bandwidth. The client uses the key to setup SRTP which performs the end-to-end encryption of the data. 

Because ZRTP uses the established media connection, it does not require and is not bound to a signaling protocol, for 
example SIP. ZRTP _may_ use data transmitted by the signaling protocol to inform the other client that ZRTP is
available.

## How to use ZRTP

The following diagram shows how ZRTP uses the media connection to exchange its packets and returns the negotiated
keys to setup SRTP:

![ZRTP operation](/wernerd/ZRTPCPP/blob/develop/doc/images/ZRTPOperation.png)

The blue boxes implement the ZRTP and SRTP parts which connect to some RTP stack implementation on one side
and the the application specific code on the other side. To reduce implementation efforts only the
`RTP packet filter/router` needs to be implemented and adapted to the specific RTP stack and the application
specific API. All other parts of ZRTP and self-contained. The ZRTP library contains an SRTP implementation, however,
an application may use its own SRTP implementation as well.

