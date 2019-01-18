### TCP Protocol
##### Audiience: Code Fellows 301 students

[TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) is a transmission layer protocol specified in 1974 by the IEEE 

#### TCP protocol is meant to ensure the following:
- all data is sent (no missing data)
- consistent speed of transfer (i.e. not broken up)
- data is re-assembled in order (not jumbled up)

These are all seemingly obvious requirements for sending and receiving data. And it turns out people have made a protocol for helping ensure that this happens: TCP.

#### The way in which it does this is:
- split your data into multiple pieces called packets 
- label each packet with a number
- give each packet a deadline for being received
- Re-send packets that are not acknowledged by the receiver
- Re-send other packets that the receiver asks for. This can be due to loss of data or corrupted data.
- The receiver re-assembles the data and delivers it to the user

The actual transmission of data is handled via `internet protocol` or `IP`. Thus the closely tied `TCP/IP`.

Some other transmission layer protocols:
- QUIC 
- UDP
- DCCP
- SCTP
- RSVP