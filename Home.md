## Welcome to the Robust_ECN_Signalling_With_Nonces wiki!

Mentor: 

**Brief Overview**
The ECN-nonce is a simple, efficient mechanism to eliminate the potential abuse of ECN. It uses the two ECN-Capable Transport (ECT) codepoints in the ECN field of the IP header, and requires a flag in the TCP header. It is computationally efficient for both routers and hosts. 

### Week 1 : Understanding RFC 3540 Robust ECN Signalling with Nonces (February 23 - 28, 2017)


1. Walk through RFC3540 Robust ECN Signalling with Nonces.
2. The Differences between the behaviour of Sender, Receiver and Router are Explained [here](https://github.com/YathishReddy/Robust_ECN_Signallling_With_Nonces/wiki/Differences-In-Behaviours-of-Sender,-Reciever-and-Router-in-ECN-and-Robust-ECN-Signalling-with-Nonces)


### Week 2 : Read and Analysed code for TCP Explicit Congestion Notification   (March 1 - 7, 2017)

1. Discussed with mentor and got rough idea about where the changes should be done.
2. Identified the part of the code which implements ECN in ns-3
3. Understood that we have to change methods for ECN in the file /src/internet/model/tcp-socketbase.cc


### Week 3 : Getting close to NS-3 (March 8 - 14, 2017)

1. Read the documentation of ns-3 relevant to the project.
2. Went through the structure of ns-3 and its working. Understood coding style of ns-3 and related C++ features.

### Week 4 :  Started Implementing the Robust ECN with Nonces(March 15 - 21, 2017)

1. Explained the implementation scheme and discussed about the same with mentor.
2. Introduced an extra bit in TCP Header called nonce sum (NS). It was added in TCPHeader (/src/internet/model/tcp-header.h). Flags size in the TCP header were increased from u_int8 to u_int16
3. Implemented the basic changes in the following functions of TCP Socket base (/src/internet/model/tcp-socketbase.cc)

* DoConnect()
* ProcessSynSent()
* ProcessSynnRcvd()
* CompleteFork()
* DoRetransmit()

4. Following variables were introduced:
    * m_recn : To check whether Packet is RECN enabled
    * m_recn_nonce_sum_sender : To maintain the nonce sum at sender
    * m_recn_nonce_sum_receiver : To maintain the nonce sum at receiver
    * m_recn_nonce_synch : this is for synchronisation of nonce sum in case of a packet loss
    * m_recn_lastNonceSeq : for the last nonce sequence sent

### week 5: Approaching towards the details of RECN implementation(March 22 - 28, 2017)

1. Further changes in the following functions were made to meet the specifications mentioned in RFC3540
* DoForwardUp()
* ProcessEstablished()
* RecievedACK()
* SendDataPacket()
* RecievedData()
* DelAckTimeOut()
* PersistTimeOut()

2. Some errors in the earlier were rectified.

### Week 6: Nonce sum Maintenance (March 29 - April 5, 2017)

1. Used a Map structure to map the Sequence Number to Nonce Sum(variable : NonceSum)
 Following functions were modified for the same reason,
* SendDataPacket()
* CompleteFork()
2. Used a 2-D vector to store the nonce values of out of order packets.(variable : NonceOutOfOrder)
 Following functions were changed to cope with, out of order packets.
* SendEmptyPacket()
* ReceivedData()

### Week 7: Added Randomness in selection of ECT bits(April 6 - 13, 2017)

1. Read and understood the Random number generator in NS-3.
2. Variable: m_recn_uv for storing the Uniform Random Variable . ECT(0) and ECT(1) are chosen based on the random number generated.

### Week 8: Started Testing(April 14,2017 - )
1. Started Testing.
2. Added a test file. 


ToDo:

1. Complete testing, write a dedicated example and test suite for RECN



     
