# Admin Web services:

## 1. Login

Using spring-boot's inbuild login endpoint and using UsernamePasswordAuthenticationFilter class to generate a unique token for successful authentication and verify that token before every web service calls.

**Endpoint**: /login

**Request**:
```JSON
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

## 2. View all Conferences

Web service to retrieve list of all the conferences. Only returns conference Id, conference name and registration start - end dates. 

**Endpoint**: /conference/allconferences

**Authentication**: required

**Request**: No JSON request object required

**Response**:
```JSON
[
    {
        "id": 1,
        "conferenceName": "SFG - GlycoBioInformatics satellite meeting",
        "registrationStart": "Saturday, September 01 2018",
        "registrationEnd": "Monday, November 05 2018"
    },
    {
        "id": 2,
        "conferenceName": "Test Conference",
        "registrationStart": "Saturday, September 01 2018",
        "registrationEnd": "Saturday, December 01 2018"
    }
]

```