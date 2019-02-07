# Client Web services

Client web services do not require authorization.

## Conference Info/Status

Web service to get conference information with the status code, showing the status of the conference registration schedule. If no conference exists with given conference code, an entity not found exception is thrown. 

* statusCode = -1       i.e. registration for following conference is over.
* statusCode = 0	i.e. registration for following conference is online.
* statusCode = 1	i.e. registration for following conference is not started.

**Endpoint 1**: /registration/info/{conference_code}
**Endpoint 2**: /registration/info/{conference_code}/{post_reg_code}

**Authorization**: not required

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

**Endpoint**: /registration/register

**Authorization**: not required

**Request**: POST
```JSON
{
	"conferenceCode":"XABKSHRKZU",
	"title":"Mr.",
	"firstName" : "A",
	"middleName": "B",
	"lastName":"C",
	"department" : "Chemistry",
	"institution" : "UGA",
	"email": "abc@gmail.com",
	"address":"Athens",
	"phone": "7627280000",
	"profession":"Scientist",
	"fee": 
        {
            "name": "Standard Fee",
            "amount": 1000.0
        },
	"promotionCode":"",
	"comment":"Some comment",
	"diet":"Vegan"
}
```

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "**-- Confirmation Text from email --**",
    "status": "success"
}
```

## Abstract Info/Status

Web service to get information conference information with the status code, showing the status of the abstract submission schedule. If no conference exists with given conference code, an entity not found exception is thrown. 

*  statusCode = -1      i.e. abstract submission for following conference is over.
*  statusCode = 0	i.e. abstract submission for following conference is online.
*  statusCode = 1	i.e. abstract submission for following conference is not started.

**Endpoint**: /abstract/info/{conference_code}

**Authorization**: not required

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

## Abstract Submission

Web service to accept the multipart form-data and perform the validation for an existing participant. If there exists a participant with a confirmation number and email address then save the abstract file submitted with the form data else throws an entity not found exception.

**Endpoint**: /abstract/add

**Authorization**: not required

**Request**: POST

consumes: multipart/form-data

```JavaScript
var formData = new FormData();
    formData.append("confirmationNumber",$("#confirmation_number").val());
    formData.append("email",$("#email").val());
    formData.append("abstractTitle",$("#abstract_title").val());
    formData.append("file",document.getElementById('browseButton').files[0]);
    formData.append("considerTalk",$("#short_talk").val());
```

**Response**:
{
    "statusCode": 201,
    "message": "Abstract successfully added",
    "status": "success"
}