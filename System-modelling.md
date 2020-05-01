The scenario is modelled in two parts. The first part is the power system model in the RTDS. The second is the communication network model in the NS-3. We are providing the details of these two models in the next two subsections. The power system model is shown in Figure 1.

![Figure 1 Power system model](images/PowerSystem.png)
Figure1:Power system model

## RTDS simulation system model
Here, we are modelling a power system having four DERs. Each DER is represented with a Dynamic source and a Dynamic load. Then the grid transmission is modelled as a power source of 4kV. The Distribution transformer steps it down to 120V. The power factor was assumed to be 0.8 and we needed to keep the load of the distribution transformer at 6MVA. This load level is measured in real time using the P & Q meter model in the RSCAD.

![](images/PowerSystemSimModel.png)
Figure 2 Power system simulation model

## NS-3 Communication Network Simulation model
 ![Network simulation model](images/DER_CyberSec_reduced_less details.png)
Figure 3 Network simulation model

We model all the network components using the Node type in the NS-3 network simulator. Then all the connections between nodes other than the DERs, the Attacker and the Switch in the Smart Grid1 are modelled as point-to-point links. The connection between DERS, Attacker and the Switch are modelled as a CSMA link. CSMA link is the closest possible connection type to the Ethernet connection in the NS-3. This Ethernet type connection is required to carryout the Man-In-The-Middle attacks using ARP spoofing. Router R1 acts as the gateway for the DERs to reach the Aggregator 1.We used the UDP sockets as the transport layer protocol for the communication. As one can see in Figure 3, the nodes DER1, DER2, DER3, DER4, Aggregator1, DSO and the RTU Grid1 exists in both NS-3 and the RTDS simulator. This is because the data is actually generated and consumed at the RTDS Simulator. NS-3 is just there to make the packets under go simulated network conditions before they reenter the RTDS simulator. We have made some modification to the original NS-3 version 3.29 so that it is able to carry out attacks such as ARP spoofing, TCP SYN flood, Capturing the packet at IP level and making modifications. These modification are explained in the Section 7 and the source code can be made available for those who are interested. In the Networking simulation conducted, we have used the emulated networking interface of NS-3.

## Interfacing RTDS with NS-3
The NS-3 simulator need to run on a Linux machine, which has two or more network interface cards. The network connectivity between the RTDS and this Linux machine is achieved through the GTNET card of the RTDS simulator. The connection setup is shown in Figure 4.
 
![Interface RTDS with NS3](images/Interface_RTDS_NS3.png)
Figure 4 Interfacing the RTDS with NS-3
 
Here, as shown on Figure 4, the simulated nodes Ingress and egress are directly connected to each of the Ethernet ports on the machines. These nodes acts as the entry and exit points to and from the simulated network. For an example if we want the data to traverse from DER1 to the Aggregator, the flow of data happens in the following order:
1.	The Data is calculated at the RTDS simulator
2.	GTNET interface corresponding to DER1 sends data to the Ingress interface
3.	Ingress node forwards the data to the simulated DER1 Node
4.	The data travers the network and gets to the simulated Aggregator node 
5.	Simulated aggregator node sends the data to the Egress node
6.	Egress node forwards the data to the GTNET interface corresponding to the Aggregator node at RTDS simulator.
The other communication between the nodes happen in a similar fashion. 

## Peak shaving application 
In this application all the calculations are performed using a script running in the RSCAD. The data flows of this application are as follows:

1.	The control system reads measurement data from Remote Terminal Units (RTU) in the field (e.g. in substations) and delivers the data to the distribution management system (DMS). 
2.	A state estimator in the DMS calculates power flow estimates for all grid assets. If any of the assets are loaded above the limit, the DMS calculates the inverted difference as a reference signal. 
3.	The DMS sends a reference signal to one or several aggregators. In the case where several Aggregators are jointly providing the service, the signal will be split and be sent to all contracted aggregators corresponding to each aggregator’s proportional share in the installed capacity or service commitment. 
4.	The aggregators requests flexibility information from all DER units in its portfolio. 
5.	The DER units respond with a flexibility prognosis. 
6.	The aggregator performs an internal optimization of its portfolio, in order to be able to deliver the service in the cheapest and most optimal way. 
7.	The aggregator sends set-points to all connected units and requests flexibility updates. 
8.	The DER units respond with an updated flexibility prognosis. 
9.	Smart meters at the DER owner provide measurements to the DSO. 

In the simulation case, we simulate a system with a single Aggregator. The following calculations are carried out using the runtime script in the RTDS simulator:

1. Calculation of the reference signal in step 2
   * Here we collect the information of the current loading by reading a meter in runtime in the script
   * Then we calculate the level of overloading using a set threshold in the script 
2. Calculation of the flexibility for each DER at step 5
   * Here, we use a set percentage for the increment in power output and load reduction
3. Calculation of the set-points at the aggregator in step 6


## Running Denial of Service (DoS) and Man-In-The-Middle attacks (MITM)
We developed some capability into NS-3 to run attacks such as DoS and Man-In-The-Middle. The DoS attack can result in the server going unresponsive to the legitimate traffic. Furthermore, the receive queues of the nodes are limited in size. Therefore the legitimate traffic might get completely dropped or get delayed. In the case of MITM, the attacker changes the packets with a malicious intent in mind. In our simulated scenario, the DoS attacks on the Aggregator resulted in the distribution transformer being overloaded for an extended period of time. In the case of MITM attack, we assumed a scenario where the attacker work in favor of DER1. Therefore, the attacker made changes to the flexibility information of the other DERs such that the do not have any flexibility. This resulted in DER1 unfairly getting to sell all of its flexibility and earning the maximum. 
### DoS attacks in NS-3
The construction of DoS attacks in NS-3 differs based on the transport layer protocol used. For the UDP transport layer, the DoS attack is just one or many nodes sending a lot of bogus UDP traffic at a given port of the server, which is listening on that port. This makes the server overwhelmed with the traffic. In the case of TCP transport layer, DoS attacks are created by sending many SYN packets with bogus source IPs. The SYN packet is the first packet sent to establish a TCP session. Then the server allocates resources and send the SYN ACK packet. However, since the SYN packet has a bogus source IP there is no one to accept the SYN ACK. Then the server keeps this session open for a given time and then close it. When there are a larger number of packets like this, the server can go out of resources for the legitimate traffic. This type of DoS attack is called a SYN flood attack. 
### MITM attacks in NS-3
In the testing carried out, we used ARP spoofing in order to carry out MITM attacks. In order for the ARP spoofing to work, both the attacker and the victim should be in the same sub-net. ARP protocol maps the IP addresses to the Medium access control (MAC) address. When a node needs to send a packet to an IP address which is in its own sub-net it requests the MAC address of the node which bears the given IP address. This request is called the ARP request. This request is broadcasted in the sub-net. Then the node bearing that IP replies with the MAC address. This is called the ARP reply. This mapping between the MAC address and the IP address is stored in the ARP table of this node. These entries have a time of expiry. 
In the case of ARP spoofing, the attacker listens to these ARP requests and replies with its own MAC address. Then the victim sends the data packets to the attacker without knowing that this is a malicious user. Then the attacker can either extract information before sending it to the intended user or it can modify or drop that packet. Another way of achieving the same result is sending unsolicited ARP replies or ARP requests. Figure 5 shows the first scenario.

![ARP spoofing](images/ARP-spoofing.png) 
Figure 5 ARP spoofing
