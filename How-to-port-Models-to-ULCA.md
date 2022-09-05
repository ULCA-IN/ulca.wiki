# How to port Models to ULCA 

## Objective
To document steps and processes involved in porting a model onto the ULCA platform. Models belonging to - Translation, ASR, OCR, TTS can be ported on ULCA provided the guidelines mentioned in this document are met.

## Steps to submit a Model to ULCA
* Model must be publicly accessible
* The Model that is meant to be submitted to ULCA, must be accessible from outside the environment of its hosting through REST calls. ULCA will be accessing the hosted Model through REST APIs due to which it is recommended that the owners of Model maintain a well-defined API throttling policy on their end as well. 
* Whenever the Model is migrated to a different environment or if there is any change in the  API endpoint,  a new version of the same model must be submitted on ULCA.
* Once the API is made publically available, the Model must accept requests and respond back as per the contract defined by ULCA in the [ULCA API contract](https://raw.githubusercontent.com/ULCA-IN/ulca/master/specs/model-schema.yml)
* This contract will be followed by all the Models made available on ULCA, so as to maintain a well-defined way of communication and exception handling.

`Good practices:`
* API exposed to ULCA should be backed by API throttling feature
* The API must have a well defined logic for error and exceptional handling, ULCA will be dependent on the error responses from the API.
Logging enabled to API hits.


## Submit Model to ULCA
* A model can be submitted to be onboarded to ULCA via APIs which ULCA has exposed, these APIs are backed by RBAC, due to which the submitter must be a registered user on the ULCA platform.
* Model submission can also be done via the ULCA portal, however the user has to be signed in for making any submission..
* A JSON of this format - [Model JSON format](https://github.com/ULCA-IN/ulca/blob/master/specs/model-schema.yml) has to be created with all the necessary information regarding the model. The JSON file hence formed will be the input to ULCA.
* Sample Model JSONs are available here - [Model JSON examples](https://github.com/ULCA-IN/ulca/tree/master/specs/examples/model)
* Once the Model is submitted, ULCA runs a series of validations on the submitted model, to see if the inference endpoint is reachable and also check if the request/response are aligned with the contract. If all the checks pass, Model will be accepted and will be live on ULCA for the consumption of all users.
* The Model can be viewed in the ‘Model’ -> ‘My Contribution’ section of the App once you login. The same will also be visible on the ‘Explore Models’ screen of the App along with all other Models available on ULCA. 
* On the ‘Explore Model’ page, please click on your Model card and verify the details. ULCA also provides a ‘Try Me’ option on Models for the users to try out the Model in real time, please verify if the Model is working fine through the ‘Try Model’ tab.
* If all of these checks pass, the Model is now available on ULCA and can now be benchmarked using different benchmarking techniques available on ULCA. 


## Benchmarking a Model 
* Benchmarks can be run on a Model using the existing Benchmark Datasets on the ULCA platform. These datasets are carefully curated per dataset type to ensure that they can be used as Golden Data for any benchmarking process.
* ULCA provides a ‘Run Benchmark’ feature against every Model, where the user must choose the Benchmark Dataset and the Metric using which the Model has to be benchmarked. Once the benchmarking process is over, If the process is successful, the Model can be ‘Published’ on ULCA with the scores of the benchmarking process.
* Note that, A Model can be benchmarked just once for a given Benchmark Dataset + Metric combination.
* The Models thus published post benchmarking will be available on the Leader Board where the model will be placed based on the performance of the Model during benchmarking.
* Lets say, you’re not satisfied with the benchmark scores, you always have the provision to unpublish the Model and submit a newer version of the Model with required updates and repeat the process.
* The old Model that's unpublished will remain dormant in the system, The new one will be live on the Leader Board.



## Useful References
`Demo videos:` https://www.youtube.com/watch?v=6MS--C3V6Fw&list=PLLMnmzzUOBiKvAX9Kc23YjqEDjHT5FYJg


`ULCA Intro Page: `
https://bhashini.gov.in/ulca
 
`Explore Models Page: `
https://bhashini.gov.in/ulca/model/explore-models
 
`GitHub Page:`
https://github.com/ULCA-IN/ulca