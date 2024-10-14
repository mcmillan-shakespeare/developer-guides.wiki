# Business Context

The Novated Lease Calculator API is a powerful tool designed to enhance the customer experience for car manufacturers and dealerships. By seamlessly integrating this API into your platform, you can provide potential customers with a valuable resource for understanding the financial benefits and potential savings associated with acquiring a car through a novated lease. 

This API empowers your customers to: 

* **Make informed decisions**: Gain a clear understanding of lease payments, tax benefits, and overall savings. 

* **Explore different vehicle options**: Compare lease costs across various models and configurations. 

* **Personalize your lease**: Tailor lease terms to their specific needs and budget. 

## Common Use Cases
* **Car Manufacturer Websites**: Integration into official car manufacturer websites to provide potential customers with a convenient way to estimate lease payments and savings. 

* **Dealership Websites**: Integration into dealership websites to attract and engage customers with a personalized lease calculator. 

* **Mobile Applications**: Integration into mobile apps for car manufacturers or dealerships to offer on-the-go lease calculations. 

* **Third-Party Platforms**: Integration with automotive marketplaces or comparison platforms to provide a comprehensive lease calculator experience. 

## Example UI

![](https://www.oly.com.au/media_16ca895305fcfcaa4d856e71fd210790f67eeef38.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_18c530e75193a00c181c757d749af91c5c3b21eb0.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_19db9c917b66aaec550df1e9ea36fc3681dcb1497.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_153eaba886f08318f9b0e7c0166f866b560f9562b.png?width=275&format=webply&optimize=medium)

# Authentication

This API utilizes Bearer Token authentication to secure access. A bearer token is a unique identifier that is passed in the Authorization header of each API request. 

 

**How to Obtain a Bearer Token**: 

 

* **Contact Support**: Potential tenants should contact our support team to request a subscription key. 

* **Provide Information**: Provide necessary information such as company name, contact details, and intended use of the API. 

* **Technical Review**: Our team will review the request and conduct any necessary checks. 

* **Generate Subscription Key**: Upon approval, a unique subscription key will be generated and securely shared with the tenant. 



# Endpoints

The below APIs are designed to return detailed results of Novated Lease pricing based on various input parameters & assumptions.

## Novated Lease Calculation - Results Explained

Put detail on the resulting values here, over and above the YAML.

## GET CalculatePresumptiveEstimate

https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Lead-Version-1&operation=post-leadcapture

This Endpoint calculates the pricing, tax savings & various other outcomes for a Novated Lease for a given vehicle value. It is a highly presumptive endpoint to enable fast throughput and simplicity of use, designed for being displayed next to vehicle pricing.

It assumes the following:
* Kms Driven per Annum = 15,000
etc


## REMOVE ONCE YAML UPDATED Request Parameters
|Parameter|Type|Description|Required|Validation|Sample Value|
|---------|----|-----------|--------|----------|------------|
|List of EstimateInput|Complex|List of EstimateInput to allow bulk estimates|At least one instance|List not empty. Every specified item needs to be a valid instance||


## REMOVE ONCE YAML UPDATED EstimateInput
|Parameter|Type|Description|Required|Validation|Sample Value|
|---------|----|-----------|--------|----------|------------|
|vehicleValue|Integer|The value of the vehicle. If not provided, it will be calculated internally by MMS using vehicle variant and vehicle model parameters |Yes|Must be between $10,000 and $250,000|“20000”|
|vehicleType|Enum|The fuel type of the vehicle. |Yes|Must be one of these values: Standard ICE, Luxury ICE, Standard Electric, Luxury Electric| Standard ICE
|State|Enum|The state where vehicle is located. |No|If supplied, must be one of these values: ACT, NSW, NT, QLD, SA, TAS, VIC, WA, otherwise default value configured for partner| NSW
|kmsPerAnnum|Integer|The estimated kilometres driven per year.|No|If supplied, must be greater than 0, if not supplied defaults to 15000|"10000"|
|leaseTermInMonths|Integer|The duration of the lease in months.|No|If supplied, must be greater than 0, if not supplied defaults to 60 months|"60"|
|annualSalary|Integer|The annual salary of the potential customer.|No|If supplied, must be between $20,000 and $300,000, if not supplied defaults to 90000|"100000"|

## GET CalculateSpecificEstimate


https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Lead-Version-1&operation=post-leadcapture


## REMOVE ONCE YAML UPDATEDRequest Parameters

|Parameter|Type|Description|Required|Validation|Sample Value|
|---------|----|-----------|--------|----------|------------|
|NVIC|string|The Glass's guide unique identifier.|Yes| Must be a valid NVIC|"10000"|
|vehicleValue|Integer|The value of the vehicle. If not provided, it will be calculated internally by MMS using vehicle variant and vehicle model parameters |Yes|Must be between $10,000 and $250,000|“20000”|
|kmsPerAnnum|Integer|The estimated kilometres driven per year.|Yes|Must be greater than 0|"10000"|
|leaseTermInMonths|Integer|The duration of the lease in months.|Yes|Must be greater than 0|"60"|
|annualSalary|Integer|The annual salary of the potential customer.|Yes|Must be between $20,000 and $300,000|"100000"|


