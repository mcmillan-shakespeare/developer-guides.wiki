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

# Authentication

This API utilizes Bearer Token authentication to secure access. A bearer token is a unique identifier that is passed in the Authorization header of each API request. 

 

**How to Obtain a Bearer Token**: 

 

* **Contact Support**: Potential tenants should contact our support team to request a subscription key. 

* **Provide Information**: Provide necessary information such as company name, contact details, and intended use of the API. 

* **Technical Review**: Our team will review the request and conduct any necessary checks. 

* **Generate Subscription Key**: Upon approval, a unique subscription key will be generated and securely shared with the tenant. 



# Endpoints

The below API endpoints are designed to return detailed results of Novated Lease pricing based on various input parameters & assumptions.
Links will take you to our API Gateway where more detail of each endpoint is available, as well as allowing you to try and consume the APIs.

## CalculatePresumptiveEstimate

[POST CalculatePresumptiveEstimate](https://api-uat-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Calculator-Version-1&operation=post-calculatepresumptiveestimate)

This Endpoint calculates the pricing, tax savings & various other outcomes for a Novated Lease for a given vehicle value. It is a highly presumptive endpoint to enable fast throughput and simplicity of use, designed for showing pricing & savings inline next to vehicle listings.

The endpoint makes assumptions for Kms Driven per Annum, Annual Salary & Lease Term that are specific to partner needs.

## CalculateSpecificEstimate

[GET CalculateSpecificEstimate](https://api-uat-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Calculator-Version-1&operation=get-nlcalculator-calculatespecificestimate-nvic-nvic-vehiclevalue-vehicleval)


This Endpoint calculates the pricing, tax savings & various other outcomes for a Novated Lease for a given vehicle (via NVIC). Various parameters are provided to allow for maximum input of values to the calculation. This endpoint designed to be used with a calculator UI.

## CalculateSpecificEstimateWithVehicleSegmentAndFuel

[GET CalculateSpecificEstimateWithVehicleSegmentAndFuel](https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Calculator-Version-1&operation=get-calculatespecificestimatewithvehiclesegmentandfuel-vehiclevalue-vehiclev)


This Endpoint calculates the pricing, tax savings & various other outcomes for a **Novated Lease for a given vehicle** with **vehicle segment and fuel type** and not having NVIC. Various parameters are provided to allow for maximum input of values to the calculation. This endpoint designed to be used with a calculator UI.

## CalculateBulkEstimateWithVehicleSegmentAndFuel

[POST CalculateBulkEstimateWithVehicleSegmentAndFuel](https://api-dev-portal.grs.mmsg.com.au/api-details#api=Novated-Lease-Calculator-Version-1&operation=post-calculatebulkestimatewithvehiclesegmentandfuel)


This Endpoint calculates the pricing, tax savings & various other outcomes for a **Novated Lease for multiple vehicles** on **vehicle segment and fuel type** and not having NVIC. Various parameters are provided to allow for maximum input of values to the calculation. This endpoint designed to be used with a calculator UI.

# Example UI

![](https://www.oly.com.au/media_16ca895305fcfcaa4d856e71fd210790f67eeef38.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_18c530e75193a00c181c757d749af91c5c3b21eb0.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_19db9c917b66aaec550df1e9ea36fc3681dcb1497.png?width=275&format=webply&optimize=medium)
![](https://www.oly.com.au/media_153eaba886f08318f9b0e7c0166f866b560f9562b.png?width=275&format=webply&optimize=medium)

