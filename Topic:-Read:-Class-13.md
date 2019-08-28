Read
intro to jwt
are jwts secure?

Signed Tokens: verify the integrity of claims within them, while encrypted tokens have the claims hidden from outside parties

Tokens signed with public/private key pairs also certify that only the private key holder is the one who signed it

Authorization - once a user is logged in, each subsequent request includes the JWT, allowing the user to access routes, services, resources that are permitted with that token 

Information Exchange - securely transmit information between parties, verify sender is who they say they are, and that content hasn't been tampered with 



In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:

Header
Payload
Signature

