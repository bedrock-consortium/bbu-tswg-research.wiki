On your Aries Cloud Agent server you will need to go to Connection > /connections/create-invitation and click try it out.

In the JSON box you will specify the port that the client is on (not the port the administrative API is on) and a uniquie name for your ACA instance that the Trinsic wallet user will understand. For example:

`{
  "my_label": "Company_ACA_Instance",
  "service_endpoint": "http://167.24.233.23:9894"
}`

You can add a unique alias that you can use as a reference for the communication to help you remember to find this connection ID. Also select the auto_accept the connection as 'True'.

This will generate a URL that you can then use to create a QR code that the client can use to connect:

`{
  "connection_id": "da2aa3cf-85c7-499c-af76-35841cba4e3f",
  "invitation": {
    "@type": "did:sov:BzCbsNYhMrjHiqZDTUASHg;spec/connections/1.0/invitation",
    "@id": "a50198e4-35bd-41dd-b1d5-f0ce51b0deb7",
    "recipientKeys": [
      "57EZSZzwfsgGf9S9jet3T3YwRPr3FCJAF9tubQXsV9s"
    ],
    "label": "Company_ACA_Instance",
    "serviceEndpoint": "http://167.24.233.23:9894"
  },
  "invitation_url": "http://167.24.233.23:9894?c_i=eyJAdHlwZSI6ICJkaWQ6c292OkJ6Q2JzTlloTXJqSGlxWkRUVUFTSGc7c3BlYy9jb25uZWN0aW9ucy8xLjAvaW52aXRhdGlvbiIsICJAaWQiOiAiYTUwMTk4ZTQtMzViZC00MWRkLWIxZDUtZjBjZTUxYjBkZWI3IiwgInJlY2lwaWVudEtleXMiOiBbIjU3RVpTWnp3ZnNnR2Y5UzlqZXQzVDNZd1JQcjNGQ0pBRjl0dWJRWHNWOXMiXSwgImxhYmVsIjogIkNvbXBhbnlfQUNBX0luc3RhbmNlIiwgInNlcnZpY2VFbmRwb2ludCI6ICJodHRwOi8vMTY3LjI0LjIzMy4yMzo5ODk0In0=",
  "alias": "Company_ACA_Instance"
}`

Make note of the connection_id. This is what you will use to connect with this client (mobile_wallet) anytime in the future. Enter the invitation_url into your favorite QR code generator and open the Trinsic Mobile Wallet.

In the Trinsic mobile wallet click "SCAN CODE" and point it at the QR code. It may fail occasionally so you can try it again. Make sure that you are using a non-RFC 1918 (not private) IP space unless your mobile client is on the same network as your ACA agent. Otherwise it will time out and never connect.