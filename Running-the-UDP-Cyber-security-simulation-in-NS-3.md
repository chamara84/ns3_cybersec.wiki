We have created an example NS-3 scenario at “examples/RTDS-DoS-Simulatio/rtds-dos-simulation_UDP_BiDir.cc”. This scenario can be run by navigating to the “./ns-3-allinone/ns-3.29” folder and running the command below. However, remember that the IP addresses for DERs and Aggregators should be the ones that you set on the GTNET cards. The IP addresses for the Int1IP and the Int2IP are the IP addresses of the network interface cards of the PC running NS-3. 

* NS_LOG="Icmpv4L4Protocol":"Ipv4Protocol"  ./waf --run "rtds-dos-simulation_UDP_BiDir --stopTime=500 --DoSEnabled=false  --ArpSpoofEnabled=false --IPDER1=172.24.9.10 --IPDER2=172.24.9.11 --IPDER3=172.24.9.12 --IPDER3=172.24.9.13 --IPAggreDER1=172.24.9.14 --IPAggreDER2=172.24.9.15 --IPAggreDER3=172.24.9.16 --IPAggreDER4=172.24.9.17 --Int1IP=172.24.2.101 --Int2IP=172.24.2.102 –Int1MAC=08:00:27:48:57:c3  --Int2MAC=08:00:27:20:6d:04  –Gateway=10.0.2.1 –Subnet=2“

Now, let us break this command into parts and see what each subpart does. 
* NS_LOG="Icmpv4L4Protocol":"Ipv4Protocol" : This shows all the information on the Icmpv4 protocol and IPv4 protocol when NS-3 simulation enters the code related to those protocols
* ./waf --run "rtds-dos-simulation_UDP_BiDir: This part starts the simulation stated in the C++ code rtds-dos-simulation_UDP_BiDir.cc
* --stopTime=500 : These are the options. This option set the stop time of the simulation to be 500 seconds
* --DoSEnabled=false : When true this starts a DoS attack at 100 seconds and ending at 200 seconds.
* --ArpSpoofEnabled=false: When true this enables ARP spoofing and we set the flexibility of all the DERs except DER1 to 0.0
* --IPDERx=172.24.9.10 : Here x can be 1,2,3 or 4. This make the egress node send the data directed to DERx to this IP address.
* --IPAggreDERx=172.24.9.14: Here c can be 1,2,3 or 4. This make the egress node send to data directed to Aggregator-DERx to this IP address
* --Int1IP=172.24.2.101: This sets the IP address of the ingress node to this IP
* --Int2IP=172.24.2.102: This sets the IP address of the egress node to this IP
* --Int1MAC=08:00:27:48:57:c3: This sets the MAC address of the ingress node to the given MAC
* --Int2MAC=08:00:27:20:6d:04: This sets the MAC address of the egress node to the given MAC
* -- Gateway=172.24.0.1 : This sets the gateway of the second interface


Running this command starts the ns-3 simulation. However, before this command is run both the network interfaces in the Linux machine running NS-3 should be in the promiscuous mode. This can be run by running the following Linux command.
*sudo ifconfig <interface_name> promisc
The interfaces can be listed using the command: ifconfig -a

