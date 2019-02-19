# Admin Web services:

## Login

Using spring-boot's inbuild login endpoint and using UsernamePasswordAuthenticationFilter class to generate a unique token for successful authentication and verify that token before every web service calls.

**Endpoint**: /login

**Request**: POST
```JSON
{
"username": "username",
"password":"password"
}
```
**Response**:

Success: Headers should include an authorization token as

Authorization → Bearer xxxxxxxxxxxx

Failure: No authorization token will be received.

This authorization token will be sent with every successive web service call for authentication.

## View all Conferences

Web service to retrieve the list of all the conferences. Only returns conference Id, conference name and registration start - end dates. 

**Endpoint**: /conference/allConferences

**Authentication**: required

**Request**: GET

**Response**:
```JSON
[
    {
        "id": 1,
        "conferenceName": "Demo Conference 1",
        "registrationStart": "Saturday, September 01 2018",
        "registrationEnd": "Monday, November 05 2018"
    },
    {
        "id": 2,
        "conferenceName": "Demo Conference 2",
        "registrationStart": "Saturday, September 01 2018",
        "registrationEnd": "Saturday, December 01 2018"
    }
]
```

## Conference Details

Web service to view detailed information regarding a conference. 

**Endpoint**: /conference/details/{conferenceId}

**Authorization**: required

**Request**: GET

**Response**:
```JSON
{
    "conferenceId": 1,
    "conferenceCode": "XABKSHRKZU",
    "conferenceName": "Demo Conference 1",
    "registrationStart": "2018-09-01T04:00:00.000+0000",
    "registrationEnd": "2018-11-06T04:59:59.000+0000",
    "abstractStart": "2018-09-01T04:00:00.000+0000",
    "abstractEnd": "2018-09-02T03:59:59.000+0000",
    "postRegistrationCode": "JSIWKCGAUR",
    "emailList": "abc@def.com",
    "confirmationEmail": "XXXXXXXXXXXXXXXXX",
    "shortTalks": false,
    "feeEntities": [
        {
            "feeId": 1,
            "name": "Standard Fee",
            "amount": 0
        }
    ],
    "promoCodes": [
        {
            "promotionCodeId": 1,
            "code": "Code 01",
            "description": "New code"
        }
    ]
}
```

## Add new Conference

Web service to add a new conference. 

**Endpoint**: /conference/addNew

**Authorization**: required

**Request**: POST
```JSON
{
	"conferenceName":"Test Conference",
	"registrationStartDate":"2018-09-01 00:00:00",
	"registrationEndDate":"2018-12-01 00:00:00",
	"abstractStartDate":"2018-09-01 00:00:00",
	"abstractEndDate":"2018-12-01 00:00:00",
	"emailList":"abc@gmail.com",
	"confirmationEmail": "Dear user, do nothing",
	"shortTalks":true
} 
```
**Response**:
```JSON
{
    "statusCode": 201,
    "message": "New Conference Added",
    "status": "success"
}
```

## Update an Existing Conference

Web service to update an existing conference.

**Endpoint**: /conference/addNew

**Authorization**: required

**Request**: PUT
```JSON
{
	"conferenceName":"Test Conference",
	"registrationStartDate":"2018-09-01 00:00:00",
	"registrationEndDate":"2018-12-01 00:00:00",
	"abstractStartDate":"2018-09-01 00:00:00",
	"abstractEndDate":"2018-12-01 00:00:00",
	"emailList":"abc@gmail.com",
	"confirmationEmail": "Dear user, do nothing",
	"shortTalks":true
} 
```
**Response**:
```JSON
{
    "statusCode": 201,
    "message": "Conference Updated",
    "status": "success"
}
```
## Adding a new Fee to a conference

Web service to add a new fee entity for an existing conference. Fee entities can only be added once the conference is successfully added and assigned a unique conference Id.

**Endpoint**: /fee/addNew/{conferenceId}

**Authorization**: required

**Request**: POST
```JSON
{
"name": "Fee 01",
"amount":100.00
}
```

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "New Fee Added",
    "status": "success"
}
```
## Update a Fee entity

Web service to update a fee entity. Fee entities are updated separately than updating a conference. 

**Endpoint**: /fee/update/{feeId}

**Authorization**: required

**Request**: PUT
```JSON
{
"name": "Fee 01",
"amount":100.00
}
```

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "Fee Updated",
    "status": "success"
}
```
## Delete a Fee entity.

Web service to delete a fee entity. A fee entity can only be deleted if no participants have already registered using this fee entity.

**Endpoint**: /fee/delete/{feeId}

**Authorization**: required

**Request**: DELETE

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "Fee Delete Successfully",
    "status": "success"
}
```

## Adding a new promo code

Web service to add a new promo code entity for a conference. Prior to adding a new promo code the conference must be successfully added and assigned a unique conference Id.

**Endpoint**: /promo/addNew/{conferenceId}

**Authorization**: required

**Request**: POST
```JSON
{
"code": "Code 01",
"description":"New code"
}
```

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "New promo code added",
    "status": "success"
}
```

## Update a promo code entity

Web service to update an existing promo code entity. Each promo code entity is updated separately and in isolation with conference update.

**Endpoint**: /promo/update/{promoCodeId}

**Authorization**: required

**Request**: PUT
```JSON
{
"code": "Code 01",
"description":"New code"
}
```

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "Promo code updated",
    "status": "success"
}
```

## Delete a promo code

Web service to delete a promo code entity. Unlike Fee entity, promo code entity does not require to check if any participant has registered with this promo code or not because it does not violate any foreign ket consistency rules of the database.

**Endpoint**: /promo/delete/{promoCodeId}

**Authorization**: required

**Request**: DELETE

**Response**:
```JSON
{
    "statusCode": 201,
    "message": "Promo Code Deleted Successfully",
    "status": "success"
}
```

## Get all participants list for a conference

Web service to view all the registered participants for a conference.

**Endpoint**: /participant/allParticipants/{conferenceId}

**Authorization**: required

**Request**: GET

**Response**: 
```JSON
[
    {
        "participantId": 550011,
        "title": "Mr.",
        "firstName": "V",
        "middleName": "",
        "lastName": "J",
        "department": "CS",
        "institution": "UGA",
        "email": "abc@gmail.com",
        "address": "",
        "phone": "",
        "profession": "Stundet",
        "promotionCode": "",
        "fee": {
            "feeId": 1,
            "name": "Standard Fee",
            "amount": 0
        },
        "comment": "",
        "registrationTime": "2018-09-17T18:49:27.723+0000",
        "payed": false,
        "abstractTitle": null,
        "abstrct": null,
        "diet": "",
        "abstractFileName": null,
        "considerTalk": false
    },
    {
        "participantId": 550013,
        "title": "Mr.",
        "firstName": "A",
        "middleName": "",
        "lastName": "B",
        "department": "Chemistry",
        "institution": "UGA",
        "email": "def@gmail.com",
        "address": "Athens",
        "phone": "7627280000",
        "profession": "Scientist",
        "promotionCode": "",
        "fee": {
            "feeId": 1,
            "name": "Standard Fee",
            "amount": 0
        },
        "comment": "No comment",
        "registrationTime": "2018-10-19T17:52:29.567+0000",
        "payed": false,
        "abstractTitle": null,
        "abstrct": null,
        "diet": "Vegan",
        "abstractFileName": null,
        "considerTalk": false
    }
]
```

## Update fee information for a participant

Web service to update fee information for a participant.

**Endpoint**: /participant/update/{participantId}

**Authorization**: required

**Request**: PUT
```JSON
{
    "status": "true"
}
```

**Repsonse**: 
```JSON
{
    "statusCode": 201,
    "message": "Participant Deleted Successfully",
    "status": "success"
}
```

## Delete a participant

Web service to delete a participant.

**Endpoint**: /participant/delete/{participantId}

**Authorization**: required

**Request**: DELETE

**Repsonse**: 
```JSON
{
    "statusCode": 201,
    "message": "Participant Deleted Successfully",
    "status": "success"
}
```

## Download all participants.

Webservice to download all the participants for a conference into Microsoft Excel file and save it to local mac or pc.

**Endpoint**: /participant/download/{conference_code}

**Authorization**: required

**Request**: GET

**Response**: Excel file to be saved as or downloaded to your local system.

## Download Abstract files.

Web service to download the abstract for each participant.

**Endpoint**: /participant/downloadAbstract/{participantId}

**Authorization**: required

**Request**: GET

**Response**: ResponseEntity with status ok and attachment of abstact file.