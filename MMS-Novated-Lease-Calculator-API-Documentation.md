# Purpose


The MMS Novated Lease Calculator API empowers car manufacturers and dealerships (partners) to seamlessly integrate a novated lease calculator into their platforms. This enables potential customers to gain a clear understanding of the financial benefits and potential savings associated with acquiring a car through a novated lease.

# Common Use Cases
* **Integrated awareness**: Display potential savings and costs on car listings pages by passing to the API vehicle price and pre-defined customer salary, lease term and kilometers per annum
* **Calculator widget**: Create interactive calculator where customers can input their own variables such as selecting a specific car, variant, salary, lease term and kilometers per annum in order to get more accurate understanding of Novated Lease based on their own personal details.




# Authentication

* **Bearer Token**: Generated using the client credential flow with `client-id`, `client-secret`, `resource`, `scope`, and `audience`. Include in the Authorization header as `Bearer <token>`.
* **Subscription Key**: Provided by MMS. Include in the `OCP-Apim-Subscription-Key` header.
# Endpoint
`POST /calculator/calculate`

# Request Parameters
|Parameter|Type|Description|Required|Validation|Sample Value|
|---------|----|-----------|--------|----------|------------|
|vehicleValue|Integer|The value of the vehicle. If not provided, it will be calculated internally by MMS using vehicle variant and vehicle model parameters |Yes|Must be between $10,000 and $250,000|“20000”|
|kmsPerAnnum|Integer|The estimated kilometres driven per year.|Yes|Must be greater than 0|"10000"|
|leaseTermInMonths|Integer|The duration of the lease in months.|Yes|Must be greater than 0|"60"|
|annualSalary|Integer|The annual salary of the potential customer.|Yes|Must be between $20,000 and $300,000|"100000"|
|vehicleVariant|String|The specific variant of the vehicle. |Yes|Cannot be empty|"N TTR BC3"|
|vehicleModel|String|The model of the vehicle. |Yes|Cannot be empty|"I20"|


# Sample Request
`{`

  `"vehicleValue": 20000,`

  `"kmsPerAnnum": 10000,`

  `"leaseTermInMonths": 60,`

  `"annualSalary": 100000,`

  `"vehicleVariant": "N TTR BC3",`

  `"vehicleModel": "I20"`

`}`
# Sample Success Response (200 OK)

`{`

    `"taxSavingsForLeaseTerm": 9187,`

    `"weeklyCost": 480,`

    `"fortnightlyCost": 960,`

    `"monthlyCost": 2080,`

    `"annualDetailWithLease": {`

        `"motorVehicleUnderNovatedLease": 0,`

        `"fbt": 0,`

        `"adminFee": 380,`

        `"netSalary": 0,`

        `"inputTaxCredit": 0,`

        `"netSalaryAfterInputtaxCredit": 0,`

        `"taxAndMedicare": 0,`

        `"netCashSalary": 0,`

        `"motorVehicle": 0,`

        `"ecm": 0,`

        `"cashSalary": 0,`

        `"netBenefit": 0`

    `},`

    `"annualDetailWithoutLease": {`

        `"motorVehicleUnderNovatedLease": 0,`

        `"fbt": 0,`

        `"adminFee": 0,`

        `"netSalary": 0,`

        `"inputTaxCredit": 0,`

        `"netSalaryAfterInputtaxCredit": 0,`

        `"taxAndMedicare": 0,`

        `"netCashSalary": 0,`

        `"motorVehicle": 0,`

        `"ecm": 0,`

        `"cashSalary": 0,`

        `"netBenefit": 0`

    `}`

`}`

# Error Responses
* **400 Bad Request**: The request is not in the desired format
* **401 Unauthorized**: The API request fails authorization
* **404 Not Found**: The requested resource was not found.
* **422 Business Validation Exception**: Business validation errors (e.g., salary out of range)
* **500 Internal Server Error**: Any other failure

# Developer Support
* **Error Handling**: Clear error messages and HTTP status codes will be provided to assist in troubleshooting.
* **Rate Limiting**: API usage may be subject to rate limits. Contact MMS support for details or to request adjustments.

# Additional Notes
* Ensure all mandatory parameters are included in the request.
* Adhere to the validation rules for each parameter.
* Refer to the Swagger UI for detailed API specifications and to test the API.
* Contact MMS support for any questions or assistance with integration.



