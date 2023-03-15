The api includes the feature to cache the external service response in memory.

The first time the calculation endpoint is invoked, it will make an api call to the external service to get the percentage.

Then it will cache the value in memory for up to 30 minutes. This value can be updated by modifying [this parameter](https://github.com/fpiacentini08/api-rest-challenge/blob/89fae8f349b04a3d080e9be0c67fdfd8943d084d/src/main/resources/application-default.properties#L1).

After this time is elapsed, the api will query the external service again for the updated percentage.

If the api call to the external service fails, up to two consecutive retries will be performed. 

If this still fails, the cached value will be used even though more than 30 minutes have passed.

If no cached value is present, then the api will respond an error like the following:

```
Response status: 503 SERVICE_UNAVAILABLE
{
    "timestamp": "2023-03-14T23:59:16.130819026",
    "message": "The request cannot be processed right now because no percentage is available to execute the calculations. Please, try again later."
}
```
