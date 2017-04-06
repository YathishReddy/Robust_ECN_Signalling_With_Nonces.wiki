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

### Week 4 :  (March 15 - 21, 2017)