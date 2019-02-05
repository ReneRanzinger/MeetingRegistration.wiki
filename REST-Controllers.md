Below is the detailed documentation for RESTFul Web services.

Admin Web services:

1. **login web service**

Using spring-boot's inbuild login endpoint and using UsernamePasswordAuthenticationFilter class to generate a unique token for successful authentication and verify that token before every web service calls.

**Endpoint**: /login

**Request**:

{
"username": "admin",
"password":"password"
}

**Response**: Null

**Headers**:

Authorization → Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZG1pbiIsImV4cCI6MTU0OTQwODc4NH0.-vb1XQX_nQI6qEK43WzmuzrualIswM7U9PPNFIexvX6e3UUbU-KhEsNiQk6V4frRZfDLhN8akHj51s7ut2qt3w

This authorization token will be sent with every successive web service call for authentication.

Client Web services

1. 