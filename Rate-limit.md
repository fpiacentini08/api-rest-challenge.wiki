The provided api has a rate limit mechanism.

This has been implemented using [Bucket4j](https://github.com/bucket4j/bucket4j) which implements a [Token Bucket Algorithm](https://www.krakend.io/docs/throttling/token-bucket/) and a [OncePerRequestFilter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html).

The filter will be executed once per request before reaching the Controller layer.

The api will allow up to 3 requests per minute.

In case of exceeding the number of allowed requests, the api will respond status code 429 "Too many requests".

The number of requests allowed and the refill time in seconds can be modified by updating [these parameters](https://github.com/fpiacentini08/api-rest-challenge/blob/bbd844c45651a007586fb04a391f7e0618208378/src/main/resources/application-default.properties#L2-L3).
