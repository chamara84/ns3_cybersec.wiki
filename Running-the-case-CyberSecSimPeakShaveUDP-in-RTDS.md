In this section, we describe the steps involved in running this case in the RTDS simulator.  The sample case can be made available to those interested. This case uses the GTNET SKT-Multi firmware. Therefore, the SKT 1.19 firmware must be installed. 

## Changes needed in the Draft
  We first discuss the changes needed in the GTNET card used by the RTU and the DSO. Here we used 2 channels. One used by the RTU and the other used by the DSO. For this communication, we did not use the NS-3 network as an intermediate hop. This communication was directly between the two GTNET channels where RTU is the client and the DSO is the server. This is not a limitation. We can use the NS-3 for this communication as well. We did this to lessen the complexity of the NS-3 simulation. Each of the channels of the GTNET card needs an assigned IP. These can be set at the Config file editor in the RSCAD main window. Let us assume that the IP address of the RTU is 172.24.9.1 and that of DSO is 172.24.9.2. Then, the remote address of the RTU should be set to the IP address of the DSO which is 172.24.9.2. The DSO is sending correction signal to the Aggregator. Therefore, the remote IP of DSO is set to the IP address of the Aggregator. 

Now let us look at the changes needed in the GTNET card used by the DERs and the aggregator. First the IP addresses should be set for the DERs. Let us assume we use the IPs 172.24.9.10-172.24.9.13 for the DERs. In order to be able to process this control scenario in the script we used five IP addresses for the Aggregator. Four of these are used for the communication with each DER and the other for the communication with the DSO. Had we did all this processing using a C++ code inside the aggregator node in NS-3 we could eliminate the need for all of these IPs since the aggregator node processing is no longer carried out using a script. The other way of doing this is aggregating all the DER flexibility darLet us assume the aggregator use 172.24.9.14 for the communication with DER1 (let us call it Aggregator-DER1), 172.24.9.15 for Aggregator-DER2, 172.24.9.16 for Aggregator-DER3, 172.24.9.17 for Aggregator-DER4 and 172.24.9.18 for Aggregator-DSO. Then let us assume that the IP address of the ingress interface of the machine running NS-3 is 172.24.2.101 and that of the egress interface is 172.24.2.102.

Since we need to send the traffic between the DERs and the Aggregator through the simulated network, we set the remote IPs of the DERs and Aggregator as follows:
*	DER1  remote IP 172.24.2.101
*	DER2 remote IP 172.24.2.101
*	DER3 remote IP 172.24.2.101
*	DER4 remote IP 172.24.2.101
*	Aggregator-DER1 remote IP 172.24.2.101
*	Aggregator-DER2 remote IP 172.24.2.101
*	Aggregator-DER3 remote IP 172.24.2.101
*	Aggregator-DER4 remote IP 172.24.2.101


The other parameters set in the GTNET multi are the variables received and transmitted. These are specified in the “From GTNET-SKT-x ” and “To GTNET-SKT-x” settings respectively. The ingress node is capable of finding out which DER or Aggregator it should forward the packet. This is made possible by including the DER index and the Aggregator index in the data sent over the GTNET card.
 
## Running the case in Runtime
This case is run using the script provided. In the script we set the P and Q load and P and Q generation as shown in the below table.

|Node name | P Load | P Generation| Q Load  | Q Generation |
|----------|--------|-------------|---------|--------------|
|  DER 1   | 4.5 MW |	3.0 MW	  |4.0 MVar |	3.0 MVar   |
|  DER 2   | 4.5 MW |	3.0 MW	  |4.0 MVar |	3.0 MVar   |
|  DER 3   | 4.5 MW |	3.0 MW	  |4.0 MVar |	3.0 MW     |
|  DER 4   | 4.5 MW |	3.0 MW	  |4.0 MVar |	3.0 MVar   |

The P load at the Distribution transformer is maintained at 4.8MW and 3.6 MVar, using load shedding and increased generation at the DERs. The DSO send the correction signal to Aggregator to reduce the P load by 1.2 MW and Q load by 0.4 MVar. Each DER is assumed to be able to reduce the load by 80% and increase the generation by 20%. DERs send this information to the Aggregator. Then the aggregator calculates the set points and send them to the DERs. As mentioned before these calculations are carried out in the script. To repeat the process to get the average values we reset the values of the loads and generation of the DERs to the initial value after the script go through the loop twice in the RSCAD script. Furthermore, we pick DERs in random order in each iteration to use their flexibility. Therefore, every DER is able to sell their flexibility with equal opportunity. The time the transformer remain overloaded is indicated on the meter, timeOverloadPlot2, in runtime. 
