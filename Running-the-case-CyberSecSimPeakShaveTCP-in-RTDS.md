This case is similar to the case where we used the UDP transport layer protocol. In this case, we used TCP only for the communication between DERs and the Aggregator, since we are planning to disrupt this communication inside the simulated NS-3 network using cyber attacks. However, when running TCP it was difficult to use a single IP address for both reception and transmission. Therefore, we reduced the case to have only two DERs. Each one of these DERs has one IP to listen to incoming connections and the other for initiating a connection. Similarly, we have two IPs for the Aggregator-DER1 interface and Aggregator-DER2 interface.
This case is run using the script provided. In the script we set the P and Q load and P and Q generation as shown in the below table.

| Node name | P Load | P Generation | Q Load   | Q Generation |
|-----------|--------|--------------|----------|--------------|
| DER 1	    | 6.0 MW | 	3.0 MW      | 4.5 MVar |  3.0 MVar    |
| DER 2	    | 6.0 MW |	3.0 MW      | 4.5 MVar |  3.0 MVar    |

The P load at the Distribution transformer is maintained at 2.4 MW and 1.8 MVar using load shedding and increased generation at the DERs. The DSO send the correction signal to Aggregator to reduce the P load by 3.6 MW and Q load by 1.2 MVar. Each DER is assumed to be able to reduce the load by 80% and increase the generation by 20%. The other details are the same as the case having the UDP transport layer protocol. 

