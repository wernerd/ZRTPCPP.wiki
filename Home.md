# Implementation of ZRTP key exchange protocol

Media clients, such as VoIP clients, may use this library to negotiate encryption keys using the media connection,
for example RTP. Once the keys are available ZRTP does not use the media connection anymore, thus does not require
any bandwidth. The client uses the key to setup SRTP which performs the end-to-end encryption of the data. 

Because ZRTP uses the established media connection, it does not require and is not bound to a signaling protocol, for 
example SIP. ZRTP _may_ use data transmitted by the signaling protocol to inform the other client that ZRTP is
available.

## ZRTP as part of a client application

The following diagram shows how ZRTP links into an application and how it uses the media connection to send and
receive its packets. The upper layer application code never receives or sends any ZRTP packet data.

![ZRTP operation](/wernerd/ZRTPCPP/blob/develop/doc/images/ZRTPOperation.png)

The blue boxes implement the ZRTP and SRTP parts which connect to some RTP stack implementation on one side
and the application specific code on the other side. To reduce implementation efforts only the
`RTP packet filter/router` needs to be implemented and adapted to the specific RTP stack and the application
specific API. All other parts of ZRTP are self-contained. The ZRTP library includes an SRTP implementation, however,
an application may use its own SRTP implementation as well.

### Data flow, packet filtering and routing

The main tasks of the `RTP packet filter/router` are:
- check incoming data and route ZRTP specific packets to the ZRTP implementation
- get ZRTP packets from ZRTP and send it via RTP to the receiver (the other client)
- handle callbacks from ZRTP, for example to get the negotiated keys, information about the encryption, the
  short authentication string (SAS)
- maintain the security state, thus check if all keys are available and if SRTP is active or not
- get data from the application, route to SRTP for encryption (if SRTP is active) and send it to the receiver
- receive packets from RTP stack and route them to SRTP for decryption (if SRTP is active) and forward the plain
  data to the application

In addition the `RTP packet filter/router` implements interfaces which the application uses to setup and control
ZRTP operations, for example to enable ZRTP for the media connection, and to get information about the state. The
application should implement some UI elements to inform the user about the security state, the SAS and if the
the key negotiation was successful or not.
