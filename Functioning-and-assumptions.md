This api has been created based on the requirements from a challenge.

The api has been implemented using SpringBoot 3.0.4 and Java 17.

The api exposes two endpoints:

- POST /challenge

This endpoint receives two numbers as input.

Then the api consumes an external webserver to get a percentage in response.

Then the api will use that percentage to add the two numbers and then apply the percentage increase.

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

- The service will not accept incoming negative numbers to add.
- The percentage to be applied to the add calculation will be an integer between 0 and 100.
