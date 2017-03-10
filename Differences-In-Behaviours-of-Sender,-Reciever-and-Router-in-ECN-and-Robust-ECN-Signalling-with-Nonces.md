# Rules of ECN: 
### Sender

* For a TCP connection using ECN, new data packets are transmitted with an ECT codepoint set, ECT(0) or ECT(1), in the IP header.
* If the sender receives an ECN-Echo (ECE) ACK packet (that is,an ACK packet with the ECN-Echo flag set in the TCP header), then the sender knows that congestion was encountered in the network on the path from the sender to the Receiver
* The indication of congestion should be treated just as a congestion loss in non-ECN-Capable TCP. That is, the TCP sender halves the congestion window "cwnd" and reduces the slow start threshold "ssthresh".TCP should not react to congestion indications more than once every window of data.
* TCP should not react to congestion indications more than once every window of Data (i.e., once every round-trip time). That is, the TCP sender's congestion window should be reduced only once in response to a series of dropped and/or CE packets from a single window of data.
* When an ECN-Capable TCP sender reduces its congestion window the TCP Sender sets the CWR flag in the TCP header of the first new data packet sent after the window reduction.
* When the TCP data sender is ready to set the CWR bit after reducing the congestion window, it should set the CWR bit only on the first new data packet that it transmits.

2) Receiver

* When TCP receives a CE data packet at the destination end-system, the TCP data receiver sets the ECN-Echo flag in the TCP header of the subsequent ACK packet.
* To provide robustness against the possibility of a dropped ACK packet carrying an ECN-Echo flag, the TCP receiver sets the ECN-Echo flag in a series of ACK packets sent subsequently. The TCP receiver uses the CWR flag received from the TCP sender to determine when to stop setting the ECN-Echo flag. ECN - Echo flag.
* After the receipt of the CWR packet, acknowledgments for subsequent non-CE data packets do not have the ECN-Echo flag set.If another CE packet is received by the receiver, the receiver would once a gain send ACK packets with the ECN-Echo flag set.


3) Routers
* ECN-capable routers treat the ECT(0) and ECT(1) codepoints as equivalent.Senders are free to use either the ECT(0) or the ECT(1) codepoint toindicate ECT, on a packet-by-packet basis.
* For a router, the CE codepoint (binary code 11) of an ECN-Capable packet should only be set if the router would otherwise have dropped the packet as an indication of congestion to the end nodes. 
* When the router's buffer is not yet full and the router is prepared to drop a packet to inform end nodes of yet full and the router is prepared to drop a packet to inform end nodes of incipient congestion, the router should first check to see if the ECT codepoint is set (i.e., binary code 10 or 01) in that packet's IP header. If so, then instead of dropping the packet, the router may instead set the CE codepoint in the IP header.


Rules for Robust ECN:

1) Sender Behavior
To place a one bit nonce value on every ECN-capable IP packet, the sender uses the two ECT codepoints as follows: ECT(0) represents a nonce of 0, and ECT(1) a nonce of 1. As in ECN, retransmissions are not ECN capable, so carry no nonce. The sender maintains a mapping from each packet's end sequence number to the expected nonce sum in the acknowledgement bearing that sequence number.


2) Router Behavior
Routers behave as specified in ECN [RFC 3168]. When a router drops or marks a packet to signal congestion, the original value of the nonce, in ECT(0) or ECT(1), is removed. Once the nonce is removed, the dishonest receiver cannot acknowledge this packet without successfully guessing the value of the original nonce.

The TCP receiver maintains and updates the nonce sum whenever an in-order packet arrives with a new ECN nonce. The receiver returns the current nonce sum in each TCP acknowledgement. As packets are removed from the queue (of received packets) to be
As packets are removed from the queue (of received packets) to be acknowledged, the nonce is recovered from the IP header. The nonce is added to the current nonce sum and the acknowledgement sequence number is advanced for this packet. Receiver behavior is otherwise unchanged from ECN [RFC3168].

3) Receiver Behavior
The TCP receiver maintains and updates the nonce sum whenever an in-order packet arrives with a new ECN nonce. The receiver returns the current nonce sum in each TCP acknowledgement. As packets are removed from the queue (of received packets) to be
The Robust ECN Protocol As packets are removed from the queue (of received packets) to be acknowledged, the nonce is recovered from the IP header. The
nonce is added to the current nonce sum and the acknowledgement sequence number is advanced for this packet. Receiver behavior is otherwise unchanged from ECN [RFC3168].

