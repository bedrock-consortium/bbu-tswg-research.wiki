**1. If we stand up a node and then have to move it in our cloud at some point, the IP would change. But the genesis file would still list our old IP forever, right? I'm wondering if this is an issue that Sovrin or Indicio has solved somehow.**


Yes the genesis file will list the old IP, so until the genesis file is changed, the node will not be able to help with a clients initial connection to the network.

A few ways to work around this issue:
1.  Genesis nodes could be chosen that are more certain that their IP's will not change.  Other nodes with less certainty could be added later.  The network itself, once it is up and running, sees all nodes as the same and there is no special technical reason to select Genesis nodes except to choose those that will not have their IP addresses changing so that you don't have to do one of the following other options.
2. A Network reset to remove and restart all of the ledgers would be a way to restart with brand new genesis files. For the testnets that I have been responsible for, the "threat'  is to do this quarterly, but has actually only happened 1 time (for BuilderNet).
3. Refresh the "genesis file" to be the full pool ledger at the time when enough IP addresses in the genesis files have changed to warrant the update.  (This is what Sovrin did when removing several genesis Nodes from their StagingNet).

**2. What are the roles of Trustees and what their part in creating the initial Genesis file?**

   Individuals with the TRUSTEE role are the governing administrators of the network.  They write additional Steward DID's to the ledger (genesis Stewards will be written at instantiation), they write Endorser DID's, they approve/sign the upgrade transactions, they are also the only ones who can make governance changes on the network as needed, etc.  A governing board should approve the set of initial TRUSTEE's (at least 3) then those genesis TRUSTEE's will need to include their DID's and Verkeys in the initial spreadsheet that will become the initial "domain" genesis file (along with the Steward DID's from the other sheet).

If you think it's valuable enough, I would like to spend some time in the Wednesday meeting this week going over some of the issues we have been discussing.  For example, it would be great to come to a consensus on which "build" the BBU will be using so that I can begin helping some of those that have requested my assistance individually.   I would also like to chat about "containerization" requirements.  Some of the documents strongly imply the importance of that, but I think your committee can override that in the short term if you would like to. I am also happy to review the steps in my network creation document and answer any questions that arise from that. (Like the TRUSTEE one from above).  


#!/bin/bash

aca-py start -l member --inbound-transport http 0.0.0.0 9892 --outbound-transport http -e "http://192.168.56.101:9892" --wallet-type indy --wallet-name "memwallet" --wallet-key "testkey" --ledger-pool-name "bbut
estnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9893 --admin-api-key "8edrocktest" --auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-file "/va
r/log/acapy/client.log" --auto-ping-connection --log-level info
nholloway@bi02-linux:~$ more /usr/local/bin/bedrock/author_aca_start.sh
#!/bin/bash

aca-py start -l author --inbound-transport http 0.0.0.0 9890 --outbound-transport http -e "http://192.168.101.56:9890" --wallet-type indy --wallet-name "my_wallet" --wallet-key "testkey" --ledger-pool-name "bbut
estnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9891 --admin-api-key "8edrocktest" --endorser-public-did "4bEh5pkRC6j73SVEPZU28y" --endorser-protocol-role "author" --auto-request-endorsement
--auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-file "/var/log/acapy/author.log" --auto-ping-connection --log-level info --endorser-alias endorser --plugin acap
y_plugin_toolbox \
    --connections-invite --invite-label "Author" \
        --invite-metadata-json '{"group": "admin"}'


nholloway@bi02-linux:~$ more /usr/local/bin/bedrock/endorser_aca_start.sh
#!/bin/bash

aca-py start -l endorser_usaa --inbound-transport http 0.0.0.0 9894 --outbound-transport http -e "http://192.168.56.101:9894" --wallet-type indy --wallet-name "my_wallet" --wallet-key "testkey" --ledger-pool-nam
e "bbutestnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9895 --admin-api-key "8edrocktest" --auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-fi
le "/var/log/acapy/endorser.log" --auto-ping-connection --log-level info --endorser-protocol-role "endorser" --plugin acapy_plugin_toolbox \
    --connections-invite --invite-label "Endorser_USAA" \
        --invite-metadata-json '{"group": "admin"}'
