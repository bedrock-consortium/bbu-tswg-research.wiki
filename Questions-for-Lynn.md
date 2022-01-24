**1. If we stand up a node and then have to move it in our cloud at some point, the IP would change. But the genesis file would still list our old IP forever, right? I'm wondering if this is an issue that Sovrin or Indicio has solved somehow.**


Yes the genesis file will list the old IP, so until the genesis file is changed, the node will not be able to help with a clients initial connection to the network.

A few ways to work around this issue:
1.  Genesis nodes could be chosen that are more certain that their IP's will not change.  Other nodes with less certainty could be added later.  The network itself, once it is up and running, sees all nodes as the same and there is no special technical reason to select Genesis nodes except to choose those that will not have their IP addresses changing so that you don't have to do one of the following other options.
2. A Network reset to remove and restart all of the ledgers would be a way to restart with brand new genesis files. For the testnets that I have been responsible for, the "threat'  is to do this quarterly, but has actually only happened 1 time (for BuilderNet).
3. Refresh the "genesis file" to be the full pool ledger at the time when enough IP addresses in the genesis files have changed to warrant the update.  (This is what Sovrin did when removing several genesis Nodes from their StagingNet).

**2. What are the roles of Trustees and what their part in creating the initial Genesis file?**

   Individuals with the TRUSTEE role are the governing administrators of the network.  They write additional Steward DID's to the ledger (genesis Stewards will be written at instantiation), they write Endorser DID's, they approve/sign the upgrade transactions, they are also the only ones who can make governance changes on the network as needed, etc.  A governing board should approve the set of initial TRUSTEE's (at least 3) then those genesis TRUSTEE's will need to include their DID's and Verkeys in the initial spreadsheet that will become the initial "domain" genesis file (along with the Steward DID's from the other sheet).

If you think it's valuable enough, I would like to spend some time in the Wednesday meeting this week going over some of the issues we have been discussing.  For example, it would be great to come to a consensus on which "build" the BBU will be using so that I can begin helping some of those that have requested my assistance individually.   I would also like to chat about "containerization" requirements.  Some of the documents strongly imply the importance of that, but I think your committee can override that in the short term if you would like to. I am also happy to review the steps in my network creation document and answer any questions that arise from that. (Like the TRUSTEE one from above).  

ledger node target=9xBE6XVL9iq7rH4sdpJu4t6o8yDDqNgU1fDR3XGUR6qm node_ip=167.24.233.22 node_port=9701 client_ip=167.24.233.22 client_port=9702 alias=usaabbudev02 services=VALIDATOR blskey=2CiaHMQSQ5vW1saFCRSs35FPhitbK13isw2pd22kFKXz5xV2vEafjMqG17WxMNNPeTPNGL6M5c4Nss6SyvgyrMABgC42e9cwTEfmcUanwDmJCxQTC6wcpYtPMLBUvp1dUZCTpy5P9tHGA6zFoeuPn1Drq4ZAT8Yit6McFJdxKwYrCQ7 blspop=R3fXdMXRvxeLSSr44Ebx584RA1GVjBA7frw1fLthEWmRBk8osy7x4WGLfY3XYsfkyXFzFTusjY7Satc3v1CZKUJE5uazo63GmsxTrGfCzcpTFYZaRSLUeEWAi9u4kJrModSfiZZFQm5gT6CQyhQ4nMnryPnPYG1YofPHHWLEsaaKUb

ledger node target=4zLXjTSy75jzdtpVZNq3SRH6qc3yStv4DEnfKZjx5nk9 node_ip=167.24.233.23 node_port=9701 client_ip=167.24.233.23 client_port=9702 alias=usaabbudev03 services=VALIDATOR blskey=4Hszm3PrDLxyK9sZuiSd917iTgDFukgT3BRG5LyaoRPBitcbN4rCzhFPRyFJdLkVFBojTXYT8E65ZiRj2uVNpdUB4u28zJinQ4f5N71AQEzHMb9iSQ3CFucMDsa27s72Pi2Sotu8RzPkeSV9o5BaJQPhqowB7aJKm1jZJiAR7UCHvJw blspop=RDGKQNmjMH77PV7uCZRECJNJGhHyGkfdrjCCgXsZQiYWxisTiS9x31aFwGLWWTtseuL9poU7rz81hbWzXwHCBSeNK4rPcmJsPYJ6EeSdo9Csei5Nizr7xQ8zcWVsPCgeyzyosDR7AaqP2qBGnQVAEr3Xn7dqWNgYHmMpeui18vE3RH


