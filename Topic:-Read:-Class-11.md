Read
Read securing passwords
Read basic auth
Read intro to jwt
Read OWASP auth cheatsheet

In an HTTP transaction, authentication provides a user name and password. In basic HTTP a request has an Authorization header. 

Typically an authorization header reads like: Authorization: Basic <base64 encoded credentials>
The base64 credentials are an encoded id and password joined by a colon. 

This does not provide confidentiality protection, and can be decoded as it is not encrypted or hashed. Basic Authentication is typically used in conjunction with HTTPS to help provide confidentiality. 

JWT (JSON Web Token) is an encryption service that securely transmits information between parties as a JSON object. This information is verified and trusted as it is digitally signed. They can be secret or as a public/private key pair. 

