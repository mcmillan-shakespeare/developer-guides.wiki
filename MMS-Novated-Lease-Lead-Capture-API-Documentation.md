# Purpose

This API streamlines the submission of Novated Lease Leads directly into MMS's Dynamic 365 CRM, facilitating seamless integration for partners like car manufacturers and dealerships.

# Common Use Cases:
* **Form**: Commonly used when potential customer is interested to get a quote for a novated lease and deployed via form on a website/mobile app for an end user.



# Authentication

* **Bearer Token**: Generated using the client credential flow with `client-id`, `client-secret`, `resource`, `scope`, and `audience`. Include in the Authorization header as `Bearer <token>`.
* **Subscription Key**: Provided by MMS. Include in the `OCP-Apim-Subscription-Key` header.
# Endpoint
`POST /leads`

# Request Parameters
|Parameter|Type|Description|Required|Validation|Sample Value|
|---------|----|-----------|--------|----------|------------|
|firstName|String|First name of the lead|Yes|No special characters or numeric data|"John"|
|lastName|String|Last name of the lead|Yes|No special characters or numeric data|"Doe"|
|email|String|Email address of the lead|Yes|Valid email format|"john.doe@example.com"|
|mobileNumber|String|Mobile number of the lead|Yes|Australian standard format|"0412345678"|
|employerName|String|Employer name of the lead|Yes|-|"ACME Corporation"|
|state|String|State of residence of the lead|Yes|-|"VIC"|
|salary|Integer|Annual salary of the lead|Yes|Greater than 0 and minimum $20,000|50000|
|vehicleModel|String|Vehicle model of interest|No|-|"Toyota Camry"|
|comments|String|Additional comments or notes|No|-|"Interested in novated lease options"|


# Sample Request
`{`

  `"firstName": "Test",`

  `"lastName": "LN",`

  `"email": "LN@gmail.com",`

  `"mobileNumber": "0400000000",`

  `"employerName": "MMS",`

  `"state": "VIC",`

  `"salary": 200000,`

  `"vehicleModel": "Hyundai I20",`

  `"comments": "Looking for NL"`

`}`


# Sample Success Response (200 OK)

`{`

  `"hasCreatedLead": true`

`}`


# Error Responses
* **400 Bad Request**: Request format is incorrect.
* **401 Unauthorized**: Authorization failed.
* **422 Business Validation Exception**: Business validation rules failed (e.g., invalid email, salary too low).
* **500 Internal Server Error**: Unexpected server error.

# Developer Support
* **Error Handling**: Clear error messages and HTTP status codes will be provided to assist in troubleshooting.
* **Rate Limiting**: API usage may be subject to rate limits. Contact MMS support for details or to request adjustments.


# Additional Notes
* Ensure all mandatory parameters are included in the request.
* Adhere to the validation rules for each parameter.
* Refer to the Swagger UI for detailed API specifications and to test the API.
* Contact MMS support for any questions or assistance with integration.



