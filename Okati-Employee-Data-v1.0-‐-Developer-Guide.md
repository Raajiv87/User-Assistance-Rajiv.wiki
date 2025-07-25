# Working with this API
The Okati Employee data API is used by vendor partners who need to read Okati employee data.

## Working With This Guide
This guide provides an overview of the methods in the API plus examples showing how to use them. The guide is divided into the following sections:
* Working with this API – A technical overview of the API and its features
* API Reference – Summary of the API methods and how to call them
* Workflows – Examples showing API method usage
* Payload Details – Descriptions of the payloads used by the API
## Technical Overview
This API searches for and retrieves Okati employee data by employee ID or by SSO/IDP identifier.
## Use Cases
This API supports the following use case that you can add to your business workflows:
* Use the `GET /employees` to search Okati employee data by employee ID.
* Use the `POST /employees/by-idp-identifier` to search Okati employee data by Single Sign-On (SSO)/(Identity Provider) IDP Identifier.
## Using the API
This is a RESTful API where you structure requests to the service with the following components:
* **Method** – The signature of an API method is comprised of an HTTP method (or verb) plus a URL pointing to the resource targeted by the request.
* **HTTP headers** – All methods require the headers described in the API Reference.
* **Request body** – Where required, format a method’s request body in JSON.

A method in the API is comprised of an HTTP method (such as GET) plus a URL that points to the resource being acted upon. The signature of a method is roughly outlined below:

`Method Signature = HTTP Method + URL of resource`\
 `{httpMethod} https://{serviceHost}/{servicePath}/{endpointPath}`

For details on configuring these components in the requests you make to the service, see the API Reference.
## Prerequisites
You must have a Fortellis Developer Network account before you can make requests to this API. Once you have an account, sign in to the [Developer Network](https://developer.fortellis.io/) and register an app that uses this API.
When you register an app, Fortellis assigns a set of authorization credentials and a Subscription ID to the app. Use these values to make requests to the API service.
> Tip: For details on getting started with the Fortellis platform and making calls to Fortellis APIs, see [Getting Started](https://docs.fortellis.io/docs/general/overview/getting-started/).
***
# API Reference
This API Reference gives an overview of the methods in the API and describes how to make requests to Okati Employee Data API.
## API Method Summary
This table outlines all the public methods in the API. The table abbreviates the method URLs. To complete each,prepend the endpoint with the API’s service URL (described below).
Method Names give unique names to each API method and are used throughout the guide. See the Workflows section for examples that show how to use these methods.
| HTTP Method + Endpoint       | Method Name / Description       |
|----------------|----------------|
| GET / employees  | /employees Retrieve the Okati employee data by employeeId  |
| POST / employees/by-idp-identifier  | /by-idp-identifier Retrieve the Okati employee data by by-idp-identifier |


> Note: The API Specification is an OpenAPI file that acts as the contract between the API Publisher and the API user. Always refer to the declarations in the API specification in API Directory as the authoritative definition of the API.
## The API Service URL
All method URLs in this API use the following service URL, which is a combination of the host followed by the organization namespace and service base path:

Test:\
`https://api.fortellis.io/Okati-test/private/Okati/v1/employees/{employeeId}`\
`https://api.fortellis.io/Okati-test/private/Okati/v1/employees/by-idp-identifier`

Production: \
`https://api.fortellis.io/Okati/private/Okati/v1/employees/{employeeId}` \
`https://api.fortellis.io/Okati/private/Okati/v1/employees/by-idp-identifier`

## Fortellis HTTP Headers
In addition to the standard set of HTTP headers used to make a REST API request, all methods in this API use the following set of headers: 
| HTTP Header      | Description       |
|----------------|----------------|
| Subscription-Id  | **REQUIRED** - A valid Subscription ID assigned to the user of the app making the request. App Publishers can retrieve the Subscription-Id values for the users of their app programmatically, and through the app’s Subscription Report on Developer Network.  |
| Authorization | **REQUIRED** - This header provides the authorization needed to make requests to the API. Call the Fortellis identity server using the client credentials flow to create an OAuth 2.0 access token. Set the value of this header to the word “Bearer” followed by a space and a valid access token. Example: "Authorization: Bearer <tokenValue>"  |
| Request-Id  | **REQUIRED** - A client-supplied universally unique identifier (UUID) string value that is unique for each request. This value is returned in the response so you can correlate the response to the request.  |
| Accept   | **For GET requests** - Indicates the content type(s) the client understands, expressed as MIME types. Set: "Accept: application/json"  |
| Content-Type  |  **For POST requests** - Indicates the media type of the resource or data being sent by the client. Set: "Content-Type: application/json"  |

## Authorizing Requests
This API requires you to pass a Fortellis OAuth access token in the Authorization header of each request made to the service. Use the Client Credentials Flow to generate a Bearer token using the credentials assigned to your Fortellis app. For more, see Authorization on Fortellis.
## Troubleshooting
Fortellis APIs issue required HTTP status and error codes as outlined in RFC 7231.
If an error occurs during processing, the service returns an errorCode and a message associated with the error. Use the following tips to help troubleshoot errors.
## HTTP Status Codes Returned
| Code| Message| Description|
|--------|---------|---------------|
| 200      | OK     | The request was successfully received and processed.|
| 204      | No Content| The request was successfully processed, but there is no content to return in the response.|
| 401       | Unauthorized| Access token is expired or invalid This error indicates there is a problem with the authorization of the API request. Check the response payload for more information.|
| 403       | Forbidden| This error indicates there is likely a problem with the authorization of the API request. Check the response payload for more information.|
| 500       | Internal Server Error| An error occurred when the API server was processing your request. Wait a bit and retry the request. If the problem persists, contact API Support as listed in API Directory.|

***
