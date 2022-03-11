On your ACA instance grab the connection_id to the Trinsic mobile client which you can generate using the wiki post that describes this. If you need to look it up then go to Connection > GET Connection and enter the unique alias you created for the connection.

Trinsic only understands version 1.0 of the credential request. So on your ACA instance go to Issue Credential v1.0 and go to send offer to just send a credential to the mobile client. This is an example based on a previously created schema and credential definition.

{
  "auto_issue": true,
  "auto_remove": true,
  "comment": "string",
  "connection_id": "78faf7fd-5e60-45c0-8b5d-8af350ec5459",
  "cred_def_id": "4bEh5pkRC6j73SVEPZU28y:3:CL:15:1",
  "credential_preview": {
    "@type": "issue-credential/1.0/credential-preview",
    "attributes": [
      {
        "name": "firstname",
        "value": "Scott"
      },{
			"name": "lastname",
			"value": "Holloway"
		}, {

			"name": "addressa",
			"value": "1700 Nightshade"
		}, {

			"name": "addressb",
			"value": "na"
		}, {

			"name": "city",
			"value": "San Antonio"
		}, {

			"name": "state",
			"value": "TX"
		}, {

			"name": "postalcode",
			"value": "78260"
		}, {

			"name": "dob",
			"value": "04201974"
		}, {

			"name": "sex",
			"value": "Male"
		}
    ]
  },
  "trace": true
}

If you have a 200 then your in business. If you get another error like 500 then check your json. You can validate your json by going to jsonlint.com.

On your Trinsic mobile wallet you should have a notification of a new credential. If it looks good then accept it. If not then you can try it again.