These are some of the frequent issues that we noticed in development and usage.


#### err [TypeError: Cannot use 'in' operator to search for '_id' in blah]

This usually happens if you are trying to `POST` to a resource and you do not have the right `Content-Type` header set from your client. Make sure that the `Content-type` header is set to `application/json`.

