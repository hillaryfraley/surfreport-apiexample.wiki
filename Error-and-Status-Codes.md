For every request, Surf Report returns one of the [HTTP error or status codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) listed here.

Code| Message | Description
:---: | --- | ---
200 | OK | Successful request.
400 | Bad Request | Invalid request or request cannot be processed. Includes an error message that explains more about the problem.  
401 | Unauthorized | Missing, expired, or invalid authentication credentials.
403 | Forbidden | Missing or invalid authorization credentials.
404 | Not Found | Specified {beachID} not available for request. A list of available beaches is at `http://example.com/surfreport/beaches_available`.
429| Too Many Requests | Reached rate limit.
500| Internal Server Error | Problem with server. Please notify the Surf Report development team.
503 | Service Unavailable | Surf Report is down for maintenance. Please try again later.

####Error and Status Code Format Example
Surf Report error and status codes are delivered in JSON format.

For example:  

`{"errors":[{"message":"Rate limit reached. Please try again later.","code":429}]}`
