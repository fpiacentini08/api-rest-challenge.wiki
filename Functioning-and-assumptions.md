This api has been created based on the requirements from a challenge.

The api has been implemented using SpringBoot 3.0.4 and Java 17.

The api has a [Rate Limiting](https://github.com/fpiacentini08/api-rest-challenge/wiki/Rate-limit) feature included. 

The api exposes two endpoints:

## POST /challenge

This endpoint receives two numbers as input.

Then the api consumes an external webserver to get a percentage in response.

Then the api will use that percentage to add the two numbers and then apply the percentage increase and return the result.

For example, if the api receives 5 and 5 and the percentage is 10%, then the result will be: 

```
(5 + 5) * 110% = 11 
```

Example curl:

```
Request:
curl --location 'http://localhost:8080/challenge' \
--header 'Content-Type: application/json' \
--data '{
    "firstNumber" : 5,
    "secondNumber" : 5
}'

Response:
200 OK
{"value":11}
```

The service has a cache in memory to save the last percentage coming from external webserver and uses that value to make calculations for 30 minutes.

After 30 minutes, the api will consume the external service again and will update the cached percentage with the new value.

If no response comes from the external service, the last cached value will still be used.

If no cached value at all, the service will fail with 503. Example:

```
Response status: 503 SERVICE_UNAVAILABLE
{
    "timestamp": "2023-03-14T23:59:16.130819026",
    "message": "The request cannot be processed right now because no percentage is available to execute the calculations. Please, try again later."
}
```

The request and the response of every successful call to the POST /challenge api will be saved in a database in an async manner.

This data is stored in a postgres 15.2 database.

- The service will not accept incoming negative numbers to add.
- The percentage to be applied to the add calculation will be an integer between 0 and 100.

# GET /challenge

This endpoint returns the history of every successful api call made to POST /challenge.

The endpoint receives two parameters: 

- PageSize: an integer number greater than zero and less or equal to 1000.
- PageNumber: a positive integer number or zero

The consumer can use these parameters to paginate the responses.

Example curl:
```
Request:
curl --location 'http://localhost:8080/challenge?pageNumber=0&pageSize=20'

Response:
Status code 200 OK

{
    "content": [
        {
            "id": "1",
            "data": "{\"request\":{\"firstNumber\":33,\"secondNumber\":4},\"response\":{\"value\":54.02}}",
            "createdAt": "2023-03-15T00:03:42.649261"
        },
        {
            "id": "2",
            "data": "{\"request\":{\"firstNumber\":33,\"secondNumber\":4},\"response\":{\"value\":54.02}}",
            "createdAt": "2023-03-15T00:03:43.542777"
        },
        {
            "id": "3",
            "data": "{\"request\":{\"firstNumber\":33,\"secondNumber\":7},\"response\":{\"value\":58.4}}",
            "createdAt": "2023-03-15T00:03:47.955021"
        }
    ],
    "totalElements": 3,
    "pageNumber": 0,
    "pageSize": 20
}
```