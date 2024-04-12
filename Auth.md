## **1. Overview:**
Authentication in our API is based on the OAuth 2 protocol. OAuth 2 is an industry-standard protocol that allows applications to obtain limited access to resources on a server on behalf of the resource owner without sharing their credentials.

## **2. Supported Authentication Methods:**
Our API supports the Client Credentials flow of OAuth 2. This flow is used when the client application needs to access its own resources rather than accessing resources on behalf of an end user.

## **3. How to Obtain Authentication Credentials:**
Clients can obtain authentication credentials by sending a request to the endpoint `/oauth2/v4/client_credentials/get_token` with the following body:

`{
"clientId": "string",
"clientSecret": "string",
"userId": "string",
"userPassword": "string"
}`


The `clientId` and `clientSecret` will be provided directly to the client by our platform. Users must use their existing credentials (user id and user password) assigned to them during the registration process as administrators.

## **4. Authentication Process:**
To authenticate using the Client Credentials flow of OAuth 2, clients must follow these steps:

1. Obtain the `clientId` and `clientSecret` from our platform.
2. Include the `clientId`, `clientSecret`, `userId`, and `userPassword` in the body of the request to the [oauth2/v4/client_credentials/get_token](https://obus.prixuserp.cl) endpoint.
3. The server will validate the credentials and respond with an access token if authentication is successful.

## **5. Security Considerations:**
- **Protecting Credentials:** Ensure that both client and user credentials are handled securely and stored properly on the client side.
- **Use of HTTPS:** Always use HTTPS connections for all requests to encrypt communication between the client and server and protect credentials during transmission.
