 ### Names and Methods


* Use ONLY nouns. For instance if you want to provide a service for searching the coins database avoid naming the endpoint like this : /searchCoins or /findCoins or /getAllCoins etc. A simple **/coins** resource is enough so when clients send a GET request that resource they will expect to get a list of all available coins. Similarly if you want to add a new coin to the database avoid using names like : /addCoin or /saveCoin or /insertCointToDatabase . You can just use the resource you already have for fetching coins and instead of a GET request, just send a POST request or a PUT request for updating a coin.
* What about getting a single coin. The suggested best practice is to use an endpoint providing a resource parameter so for instance if clients want to get the coin with id 20 then a GET request to **/coins/20** should be enough. Let’s see another more complex case. Let’s say that that you want to allow clients to add images for each coin. A quick but dirty solution would be : /addCoinImage or /addNewImageToCoin etc. A slightly better approach would look like /coins/addImage but like I said just throw away any verbs. So we can step on the resource we provided for getting data of a specific coin and allow clients to add an image by sending a POST request to this endpoint : /coins/20/images. So far so good. But every rose has its thorn. Let’s assume that we want to allow some super-users to delete coins from the system. Based on what we discussed until now a simple DELETE call to the **/coins/{id}** resource would be enough. But can you imagine how problematic would be that approach if the {id} is just a sequence number of the table “COINS” ? Someone could start sending DELETE requests to that resource by increasing the id number each time causing our system to eventually lose all data. My point is that using identifiers as resource parameters is fine as long as these identifiers are impossible or too hard to be guessed. So if you identify an entity with a serial number just forget this implementation. What I suggest is, instead of passing the coin identifier as a resource parameter, send a DELETE request to the /coins resource and include in the request body (let’s say as a json document) enough parameters to uniquely identify the entity object you want to delete.
* Use domain specific names as much as possible. If your domain has an entity of Coin Collectors then just use the word collectors instead of users or accounts when designing the API. Try to avoid too generic names that don’t mean anything or are controversial to the clients. Follow the same principles for query parameters as well. It’s also strongly advised to keep the names of query parameters as short as they get, but still meaningful. For instance if you want to query coins that was issued in a specific year a very nice choice for the query param could be : issueYear where as the following names are too large or might confuse clients : year (not clear), yearOfFirstIssue (useless extra information) 

* Use plurals for naming your REST services. This is another hot topic among the REST designers to choose between plural or singular nouns for naming the services.

Best Practice:

`/farmers`

`/farmers/{farmer_id}`

`/crops`

`/crops/{crop_id}`

Not Recommended:

`/farmer`

`/farmer/{farmer_id}`

Note: Though I mention using plural is the good practice, for some reason if you stick to using the singular, then follow the same for all the services. Don’t mix up using plurals and singulars. That is why I am not saying anything as bad practice, I just saying that is not recommended. Please decide yourself which is good for your application.

### Error handling and Responses

When dealing with errors and responses my experience shown that it’s much easier for clients to expect the same json response structure every time they send a request, no matter if the outcome is successful or not. For instance let’s say that you want to add a new coin sending a POST request to the resource /coins. A successful response might contain the following json document

`{     "meta":{`
      `"code":200`
   `},`
   `"data":{      "coinId":"a7sad-123kk-223"   }`
`}`


and an error response something like this :


`{     "meta":{`
      `"code":60001,      "error":"Can not add coin",      "info":"Missing one ore more required fields"`
   `},`
   `"data":{   }`
`}`


Notice that for both possible outcomes (error, success), the json response document has the same basic structure. There are two basic elements:meta and data. The former contains information about the result and in case of error includes a specific error code, a message (“error”) describing what went wrong and a more detailed explanation (“cause”) of the root cause of the failure. The latter (optionally) contains any data returned from the service. For instance in the example above, when adding a new coin is successful the service returns back the unique auto-generated identifier for that coin. In case of error, typically this element should be empty. The gain of this approach is that clients always expect a standard return for all services of the same API. Moreover we can pass additional information when something is not completed successfully. Clients can use (at least) the error attribute to show it as a message to the end user and use the info attribute for logging purposes. Alternatively they can handle the responses based on the error code as long as they know the meaning of each number. Please bear in mind that these error codes are not http statuses. You should still return the correct http status upon each request (i.e. 400 , 401 etc. )

Before we discuss the subtopic of documentation I’d like to point out another important thing you need to have in mind. Assume that we don’t allow the deletion of coins coins but a client tries to send a DELETE request at the /coins/{id} resource. Normally it will get back a 405 http error from the web container. I find very useful to filter all these responses and return again the same json document. So in the case of the above error we could return  


`{     "meta":{`
      `"code":405,      "error":"Method not allowed for the /coins/{id} resource",      "info":"Method DELETE is not allowed for that resource. Available methods : GET, POST, OPTIONS"`
   `},`
   `"data":{   }`
`}`



Good article to handle exception in Rest APIs : <http://www.baeldung.com/global-error-handler-in-a-spring-rest-api>

### Documentation

The most common way to document REST APIs is to produce documentation that lists the API endpoints, and describes the list of operations allowed on each endpoint. There are plenty of tools that allow you to do this in an automated way.

Here is some of the tools that may help you to document your REST services:


[DFR Docs](http://drfdocs.com/)


[Swagger](http://swagger.io/)


[Apiary](https://apiary.io/)



### Version Your API

Any software will evolve over the period of time. This might require a different version for every major changes to the API. When it comes to the REST API version, it is one of the most debated topic among the REST developers community.

There are two common types of versioning for REST API:

 * URI Versions
 * Media Type Versions 

 * URI Version

A simple example how a URI version would look like:

`````http://host/v2/farmers`````

`````http://host/v1/farmers`````


The following are the main drawbacks of versioning using URI:

It breaks the existing URIs, all the clients has to update to the new URI
It increases the amount of URI versions to manage, this will increase the HTTP caching size of the client to store multiple versions of URI. By adding more number of duplicate URI would affect the percentage of cache hits and it may slow down the performance of your application.
It is highly inflexible, we can not simply change the single resource or small subset of resources.

 * Media Type Version

This approach send the version details in the header of each request. When we do change the media type and language of the URI, we will go through content negotiation based on the header. This approach is the most preferred option for the REST API versioning.
Instead sending the generic media types like application/json, these would be versioned.
Example Header Information

`````GET /account/5555 HTTP/1.1`````

`````Accept: application/vnd.farmers.v1+json`````

`````HTTP/1.1 200 OK`````

`````Content-Type: application/vnd.farmers.v1+json`````


In the media type versioning approach, client has the option of choosing the which version to request from the server. This approach looks better than URI version approach, but the complexity arise in caching the requests with different version that are passed through the header. In simple words, when client caches based on the URI, it is simple, But, caching with key as media type adds complexity.


### Use HTTP Methods

Mapping operations to HTTP methods is easy when you know the characteristics of all the HTTP methods. One of the previous section in this tutorial I have insisted using the HTTP methods for operations instead of writing the different naming service for each operations. This section primarily deals with behavior of  each HTTP methods.

The following are the two characteristics that has to be determined before using a HTTP method:

 ``````Safety ``````: A HTTP method is considered as safe when invoking that method does not change the state of the resource. For example, when you are retrieving a data using the GET method, this is safe because this method does not update the data to back end.
 ``````Idempotent ``````: When you get the same response how many times you invoke the same resource, it is known as idempotent. For example, when you try to update a same data to back end, the response will be same for every request made with same data.
Not all the methods are safe or idempotent. Here is the list of methods that can be used for REST API calls and what are the methods safe and idempotent.


Here is the quick summary of each method and when to use them:

``````GET ``````: This method is safe and idempotent. It is always used for retrieving the information and doesn’t have any side effects.

``````POST ``````: This method is neither safe nor idempotent. This method is most widely used for creating the resources.

``````PUT ``````: This method is idempotent. That is the reason instead POST one can use this method for updating the resources. Avoid using POST for updating the resources.

``````DELETE ``````: As the name implies, this method is used for deleting the resources. But, this method is not idempotent for all the requests.

``````OPTIONS ``````: This method is not used for any resource manipulation. But, it is useful when client doesn’t know the various methods supported for a resource, using this method client can retrieve the various representation of a resource.

``````HEAD ``````: This method used for querying a resource in the server. It is very similar to GET method, but HEAD has to send request and get the response only in the header. As per HTTP specification, this method should not use body for request and response.


### Effectively Use HTTP Codes

Also Read : List of HTTP Status Codes and Explanation
HTTP defines various status codes for indicating different meaning to the client. Your REST API could effectively use all the available HTTP codes to help the client route the response accordingly. Here is the list of HTTP status codes for your reference:

``````200 OK`````` – This is response to successful GET, PUT, PATCH or DELETE. This code also be used for a POST that doesn’t result in a creation.

``````201 Created`````` – This status code is response to a POST that results in a creation.

``````204 No Content`````` – This is a response to a successful request that won’t be returning a body (like a DELETE request)

``````304 Not Modified`````` – Use this status code when HTTP caching headers are in play

``````400 Bad Request`````` – This status code indicates that the request is malformed, such as if the body does not parse

``````401 Unauthorized`````` – When no or invalid authentication details are provided. Also useful to trigger an auth popup if the API is used from a browser

``````403 Forbidden`````` – When authentication succeeded but authenticated user doesn’t have access to the resource

``````404 Not Found`````` – When a non-existent resource is requested

``````405 Method Not Allowed ``````– When an HTTP method is being requested that isn’t allowed for the authenticated user

``````410 Gone`````` – This status code indicates that the resource at this end point is no longer available. Useful as a blanket response for old API versions

``````415 Unsupported Media Type`````` – If incorrect content type was provided as part of the request

``````422 Unprocessable Entity`````` – Used for validation errors

``````429 Too Many Requests`````` – When a request is rejected due to rate limiting

