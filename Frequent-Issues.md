These are some of the frequent issues that I noticed in development and usage.


#### err [TypeError: Cannot use 'in' operator to search for '_id' in blah]

This usually happens if you are trying to `POST` to a resource and you do not have the right `Content-Type` header set from your client. Make sure that the `Content-type` header is set to `application/json`.

I usually use some kind of `Chrome plugin` to send in requests to test my API resource and observe the behavior and i completely forget setting up the right headers. May be with tooling and other stuff, i am now accustomed to `magic` happening all the time :).
