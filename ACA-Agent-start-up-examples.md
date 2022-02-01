Client example (holds wallets and creds)

aca-py start -l member --inbound-transport http 0.0.0.0 9892 --outbound-transport http -e "http://192.168.1.1:9892" --wallet-type indy --wallet-name "my_1_wallet" --wallet-key "somekey" --ledger-pool-name "bbutestnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9893 --admin-api-key "somekeyforapi" --auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-file "/var/log/acapy/client.log" --auto-ping-connection --log-level info

Author example (author's schemas and cred defs)

aca-py start -l author --inbound-transport http 0.0.0.0 9890 --outbound-transport http -e "http://192.168.1.1:9890" --wallet-type indy --wallet-name "my_wallet" --wallet-key "akey" --ledger-pool-name "bbutestnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9891 --admin-api-key "anapiky" --endorser-public-did "some_public_did" --endorser-protocol-role "author" --auto-request-endorsement --auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-file "/var/log/acapy/author.log" --auto-ping-connection --log-level info --endorser-alias endorser --plugin acapy_plugin_toolbox \
    --connections-invite --invite-label "Author" \
        --invite-metadata-json '{"group": "admin"}'

Endorser example (endorses author's requests and assigns credentials)

aca-py start -l endorser_usaa --inbound-transport http 0.0.0.0 9894 --outbound-transport http -e "http://192.168.1.1:9894" --wallet-type indy --wallet-name "my_wallet" --wallet-key "somekey" --ledger-pool-name "bbutestnet" --genesis-file "/usr/local/etc/bedrock/gen" --admin 0.0.0.0 9895 --admin-api-key "someapikey" --auto-accept-invites --auto-accept-requests --auto-respond-messages --auto-store-credential --log-file "/var/log/acapy/endorser.log" --auto-ping-connection --log-level info --endorser-protocol-role "endorser" --plugin acapy_plugin_toolbox \
    --connections-invite --invite-label "Endorser" \
        --invite-metadata-json '{"group": "admin"}'