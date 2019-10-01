# **JSON Web Tokens QuickSheet**

* **JSON Web Tokens (JWT)** - An open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
## **JWT USES:**
* **Authorization** - Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.
* **Information Exchange** - JWT securely transmits information between parties.
## **JWT STRUCTURE:**
* **Header** - Consists of the type of the token, which is JWT, and the signing algorithm being used, such as HMAC SHA256 or RSA.
* **Signature** - To create the signature part you have to take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that.
* **Payload** - Consists of claims, or statements about an entity (typically, the user) and additional data.
#### 3 TYPES OF CLAIMS:
* **Registered** - a set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims
* **Public** - defined at will by those using JWTs
* **Private** - custom claims created to share information between parties that agree on using them and are neither registered or public claims
## **How JWTs Work**
* The application or client requests authorization to the authorization server. This is performed through one of the different authorization flows. For example, a typical OpenID Connect compliant web application will go through the /oauth/authorize endpoint using the authorization code flow.
* When the authorization is granted, the authorization server returns an access token to the application.
* The application uses the access token to access a protected resource (like an API).
## **Why Use JWTs**
* Good choice when passed in HTML and HTTP environments because it is less verbose than XML and it's encoded size is more compact than SAML.
* Better security because JWTs can use a public/private key pair in the form of a X.509 certificate for signing.
* JSON parsers are common in most programming languages because they map directly to objects.
* Because JWT is used at Internet scale, there is ease of client-side processing of the JSON Web token on multiple platforms, especially mobile.
