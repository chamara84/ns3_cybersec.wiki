NS-3.29 is an open source network simulator. Therefore, it does not have built in support to run cyber attacks. However, it has all the necessary infrastructure to carryout some network level cyber attacks such as DoS attacks and MITM attacks. In this section, we discuss the additions we included in NS-3.29.

## Writing an Application to Create a TCP server and Client
 Although there are examples in the NS-3.29 on UDP client and server, there is no example on the TCP client and server communication. Here, we describe how an application involving TCP Client and server can be developed. A general guide on how to create new applications can be found in https://www.nsnam.org/wiki/HOWTO_make_and_use_a_new_application. In our current application, we are creating an application called MyApp which can accept, process and send TCP packets. The source code can be found in /examples/rtds-dos-simulation_TCP_BiDir.cc.  The three way hand shake involved in a client sending a packet is handled automatically by the TcpSocketFactory. The only part we have to worry about is the acceptance of a packet in the server side. Every application has to implement three functions by default. 
 
1. The Setup function
2. The StartApplication function
3. The StopApplication function


In the Setup function, we initialize the class variables. In the StartApplication function we run all the functions that are needed for the application to do its job. These functions continue to run until the function StopApplication is called. These two functions are called by the event scheduler when we set the start time and the stop time for the application at the caller. In addition to these functions, we have the following functions for the TCP application to process the packet data.
1.	HandleAcceptRequest function
2.	HandleAccept function
3.	HandlePeerClose function
4.	HandlePeerError function
5.	HandleClose function
6.	PrintTraffic function
7.	pktProcessingIngressNode
8.	pktProcessingEgressNode
9.	pktProcessingAggregatorNode
10.	giveParsingString

### HandleAcceptRequest
This function is called when the TCP server gets a SYN request. Usually we do not need to do anything since the TCP protocol handles it. 
### HandleAccept
This function is called after the three way hand shake is done and we need to call the function to process the packet inside this function using callbacks. Furthermore, we can make the server drop the connection if the number of sessions are above a certain threshold. 
### HandlePeerClose
This function is called when the client send the FIN packet to close the socket connection.
### HandlePeerError
This function is called when the client is in an error situation. We close the socket at the server at this situation. 
### HandleClose
This function is called when the server closes the connection.

###	PrintTraffic
This is one of the functions that processes the TCP data. This function is used to forward the data as it is the simulated Aggregator node in the NS-3 simulation or the actual DER IP at the RTDS simulator.

###	pktProcessingIngressNode
This function processes TCP data at the ingress node. The main requirement of this function is to figure out the simulated node to forward the data. This is achieved by processing the first three integers in the packet data. The first one is the message type, the send is the index number of the DER or the aggregator the message was initialized, and the third is the index number of the DER or the Aggregator the message is destined to. If the Message type is eight, the message carries the flexibility information. Then the second integer is the ID of the DER and the last integer is the ID of the Aggregator. If the message type is 7, the message carries the setPoints. The second integer is the Aggregator index and the third is the DER index the setPoints are destined to.

###	pktProcessingEgressNode
This function forward the data to the correct GTNET IP the packets are destined. If the message type is 7, these messages are sent to the correct DER GTNET IP based on the third integer entry in the packet. If the message type is 8, it is forwarded to the correct Aggregator GTNET IP based on the third integer in the packet. 

###	pktProcessingAggregatorNode
This function forwards the setPoints to the correct simulated DER based on the second integer in the packet. 

###  giveParsingString
This function returns a string array of the information presented in each 4 byte block of the data area of the SKT application based on the message type.

##	Writing an Application to Create a TCP SYN flood attack
The source code for this SYN flood attack can be found in /src/applications/model/tcp-syn-flood.cc. Here we provide a brief explanation on how the code works. As explained earlier, in  SYN flood attacks the client send TCP session initialization messages using fabricated source IPs. As any NS-3 application, this application has the tree functions that initiate, start and stop the application. The respective functions are: Setup, StartApplication and StopApplication. In the Setup function, we initialize the NS-3 node the application is installed, the IP of the victim, the actual IP of the node, the TCP port that is exploited and the time between two consecutive SYN packets. In the StartApplication function, we create the socket and schedule an event to call the SendSyn function. The SendSyn function is the function that uses the socket to send the SYN packets. Then we have the StopApplication function which deallocates the socket and clear the data. 
In the SendSyn function, we generate a bogus source IP and create the TCP header and the IPv4 header and send the packet to the IP address of the victim.   

##	Writing an Application to change TCP and UDP packets on the Wire
These modifications enabled MITM type of attacks. The source code for this application can be found in /src/applications/model/attack-app.cc. In the Setup function, we initialize the NS-3 node the application runs in, the network device, the IPv4 interface, the actual IP address of the node interface, the victims IP address and the victims MAC address. In the StartApplication function, we use the device receive callback function to get the packets on the wire. We set the callback to the function NonPromiscReceiveFromDevice. Then when ever a packet is received in that device this function gets called. In this stop application function, we stop this application. 
Inside the NonPromiscReceiveFromDevice function we call the ReceiveFromDevice function. Here, we remove the headers and modify the data such that only DER1 has flexibility. 

##   Modifications made in arp-l3-protocol to enable ARP spoofing
The source code that implement the ARP protocol is in /src/internet/model/arp-l3-protocol. This code in ns-3.29 does not accept unsolicited ARP replies. Therefore we modified the code to accept a flag m_spoofARP which enables the device to reply to any ARP request with its own MAC address.
