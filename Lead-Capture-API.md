# Business Context

This API is used to register the details of customers that are interested in a Novated Lease provided by Oly, Maxxia or Remserv. 

# Common Use Cases
* **Customer Details Form**: Integrate this API with your relevant website/mobile app UI that captures customer details for an interested customer.

# Example UI
![](https://www.oly.com.au/media_18c530e75193a00c181c757d749af91c5c3b21eb0.png?width=2000&format=webply&optimize=medium)

# Authentication

This API utilizes Bearer Token authentication to secure access. A bearer token is a unique identifier that is passed in the Authorization header of each API request. 

 

**How to Obtain a Bearer Token**: 

 

* **Contact Support**: Potential tenants should contact our support team to request a subscription key. 

* **Provide Information**: Provide necessary information such as company name, contact details, and intended use of the API. 

* **Technical Review**: Our team will review the request and conduct any necessary checks. 

* **Generate Subscription Key**: Upon approval, a unique subscription key will be generated and securely shared with the tenant. 

Please note that to enhance security, we implement IP address whitelisting. This ensures that only authorized IP addresses can access the API. When requesting a subscription key, please provide the IP addresses that will be used to access the API. Our team will configure the API to allow access only from the specified IP addresses. 

_**Note**: If you need to update the whitelisted IP addresses, please contact our support team._

# Detailed API Reference 

[https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Lead-Version-1&operation=post-createnovatedleaselead](https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Lead-Version-1&operation=post-createnovatedleaselead)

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



