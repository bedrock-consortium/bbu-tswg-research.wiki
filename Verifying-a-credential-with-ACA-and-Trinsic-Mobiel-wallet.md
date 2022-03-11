On your ACA instance get the connection_id to your Trisnic wallet by going to Connection > GET connections and find the connection using the unique alias you used before.

On your ACA instance go to Present Proof v1.0 and go to send-request. You can see this as an example of what to ask for:

`{
  "comment": "string",
  "connection_id": "78faf7fd-5e60-45c0-8b5d-8af350ec5459",
  "proof_request": {
    "name": "Proof request",
    "non_revoked": {
      "to": 1636105797
    },
    "nonce": "1234567890",
    "requested_attributes": {
      "additionalProp1": {
        "name": "member"
      }
    },
"requested_predicates": {
			
		},
    "version": "1.0"
  },
  "trace": false
}`

You can probably remove the non-revoked and nonce. On your Trinsic wallet you will see the request for the proof and it should be able to find the credentials that match the request. You can decide what to allow them see by clicking edit by each of the individual items. If they are ok to see it then you don't need to edit it. Click accept to send it or reject to kill it. 

After the Trinsic wallet has completed the transaction you can then verify the proof on the ACA instance by going to GET Present Proof records and searching for the record using the connection id. You will see the values they approved and will not see the ones they rejected to send.