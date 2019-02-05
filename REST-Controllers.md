Below is the detailed documentation for RESTFul Web services.

# Admin Web services:

## 1. Login web service

Using spring-boot's inbuild login endpoint and using UsernamePasswordAuthenticationFilter class to generate a unique token for successful authentication and verify that token before every web service calls.

**Endpoint**: /login

**Request**:
```json
{
"username": "admin",
"password":"password"
}
```
**Response**:

Success: Headers should include an authorization token as

Authorization → Bearer xxxxxxxxxxxx

Failure: No authorization token will be received.

This authorization token will be sent with every successive web service call for authentication.

Client Web services

1. 