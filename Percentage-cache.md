The api includes the feature to cache the external service response in memory.

The first time the calculation endpoint is invoked, it will make an api call to the external service to get the percentage.

Then it will cache the value in memory for up to 30 minutes.

After this time is elapsed, the api will query the external service again for the updated percentage.

If the api call to the external service fails, up to two consecutive retries will be performed. 

If this still fails, the cached value will be used even though more than 30 minutes have passed.

If no cached value is present, then the api will respond an error.