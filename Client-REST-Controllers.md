# Client Web services

Client web services do not require authorization.

## Conference Info/Status

Web service to get conference information with the status code, showing the status of the conference registration schedule. If no conference exists with given conference code, an entity not found exception is thrown. 

* statusCode = -1       i.e. registration for following conference is over.
* statusCode = 0	i.e. registration for following conference is online.
* statusCode = 1	i.e. registration for following conference is not started.

**Endpoint 1**: /registration/info/{conference_code}
**Endpoint 2**: /registration/info/{conference_code}/{post_reg_code}

**Authentication**: required

**Request**: GET

**Response**: 
```JSON
{
    "conferenceCode": "XABKSHRKZU",
    "registrationStart": "Saturday, September 01 2018",
    "registrationEnd": "Monday, November 05 2018",
    "abstractStart": "Saturday, September 01 2018",
    "abstractEnd": "Saturday, September 01 2018",
    "statusCode": -1,
    "fees": [
        {
            "name": "Standard Fee",
            "amount": 0
        }
    ]
}
```

## Register

Web service to enable client/participant registrations. It receives a new participant object, perform checks for validity of conference, unique registrations and valid promo codes. If everything is valid it registers the new participant into the database and sends the participant a confirmation email.



## Abstract Info/Status


## Abstract Submission