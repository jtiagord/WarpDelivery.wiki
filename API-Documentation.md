# Index
[Store Endpoints](#store-endpoints)


[Warper Endpoints](#warper-endpoints)

# Store Endpoints

These are the store endpoints, you need to be authenticated as a store to use the endpoints below.  
To be authenticated as a store you need to have "key={apikey}" on the autorization header

## GET /stores/deliveries

Gets the deliveries from authenticated store

### Response example


```
[
    {
        "deliveryId": "fbacbf5451e243d2bfeac153429c9aaf",
        "storeId": "915cb26c245949589deb4dc6d5d86c71",
        "state": "LOOKING_FOR_WARPER",
        "clientPhone": "918231821",
        "purchaseDate": 1628533406197,
        "deliverLatitude": 38.74008721436314,
        "deliverLongitude": -9.115295982914596,
        "deliverAddress": "rua das hortigas",
        "type": "SMALL"
    },
    {
        "deliveryId": "af4073d672dd45e9ad1719552bbce203",
        "storeId": "915cb26c245949589deb4dc6d5d86c71",
        "state": "Delivered",
        "clientPhone": "918231821",
        "purchaseDate": 1628533435370,
        "deliverLatitude": 38.74008721436314,
        "deliverLongitude": -9.115295982914596,
        "deliverAddress": "rua das hortigas",
        "type": "SMALL"
    }
]
```




## POST /stores/requestDelivery

Requests a delivery

### Parameters

| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|----------------------------------------------------|
| userphone     | string       |body       |The phone number of the client                      |
| deliverySize  | string       |body       |The size of the delivery (SMALL,MEDIUM,LARGE)       |
| location      | location     |body       |The coordinates of the delivery location            |
| address       | string       |body       |The address of the delivery location                |


### Request body example

```
{
    "userPhone" : "918231821",
    "deliverySize" : "SMALL",
    "address" : "rua das hortigas",
    "deliveryLocation" : {
        "latitude" : 38.74008721436314, 
        "longitude" :  -9.115295982914596
    }
}
```
### Response example

Status : 201 CREATED
```
{
    "deliveryId": "4c54616f4a3643428b902ef901725eae"
}
```

Status: 400 BAD REQUEST
```
{
    "errorMessage": "The distance from delivery and the store are too large"
}
```

## POST /stores/

Adds a new store, this is an admin resource and requires an admin token to be provided

### Parameters

| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|----------------------------------------------------|
| name          | string       |body       |The store name                                      |
| postalcode    | string       |body       |The postal code                                     |
| address       | string       |body       |The store address                                   |
| location      | location     |body       |The store location                                  |


### Request body example

```
{
    "name" : "Continente",
    "postalcode" : "2725-042",
    "address" : "Example street",
    "location" : {
        "latitude" : 38.74008721436314, 
        "longitude" :  -9.115295982914596
    }
}
```
### Response example

Status : 201 CREATED
```
{
    "apiKey": "adcb54fa64144aec95f1fd00d1f18ff2",
    "storeId": "f4a844d841d341749cdf035220829bf4"
}
```

Status: 400 BAD REQUEST

Bad or missing parameters

Status: 401 BAD REQUEST

Invalid or missing admin token

## POST /stores/{deliveryId}/handleDelivery
Tells the WarpDelivery system the delivery has been handled and given to a warper

### Parameters

| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|----------------------------------------------------|
| deliveryId    | string       |path       |The Id of the handled delivery                      |

### Response example

Status : 200 OK
The delivery has been handled correctly

Status : 404 NOT FOUND
The Store has no delivery with the given Id

Status : 400 BAD REQUEST
There was no active warper assigned to the given delivery

## POST /stores/{deliveryId}/cancelDelivery
Tells the WarpDelivery system the delivery has been canceled by the warper

### Parameters

| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|----------------------------------------------------|
| deliveryId    | string       |path       |The Id of the handled delivery                      |

### Response example

Status : 200 OK
The delivery has been handled correctly

Status : 404 NOT FOUND
The Store has no delivery with the given Id

Status : 400 BAD REQUEST
There delivery was already picked up and can't be cancelled

# Warper Endpoints

This are the warper endpoints, you need to be authenticated as a warper to use the endpoints below.  
To be authenticated as a warper you need to have request a JWT Token through the [/warpers/login](example.com) endpoint and use it on the autorization header as "Bearer {token}"

## GET /warpers/

Gets the authenticated warper information
### Response example

Status : 200 OK
```
{
    "username": "warper1",
    "firstname": "Fernando",
    "lastname": "ultimo",
    "phonenumber": "913636580",
    "email": "warper1@hotmail.com",
    "vehicles": [
        {
            "type": "medium",
            "registration": "12341"
        },
        {
            "type": "large",
            "registration": "aaaaa"
        }
    ]
}
```

## GET /warpers/deliveries
Gets the authenticated warper list of deliveries


| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|----------------------------------------------------|
| limit         | integer      |query      |The max number of elements to be requested(max: 100)|
| offset        | integer      |query      |The offset                                          |

### Response example

Status : 200 OK
```
[
    {
        "deliveryId": "00d9bdc3cfc3410da0fbc867af2cedaa",
        "warper": {
            "firstname": "Fernando",
            "lastname": "ultimo",
            "phonenumber": "913636580",
            "email": "warper1@hotmail.com"
        },
        "store": {
            "name": "continente",
            "postalcode": "rua do continente",
            "address": "rua do continente"
        },
        "state": "DELIVERING",
        "purchaseDate": 1629469249167,
        "deliverDate": null,
        "deliverAddress": "rua das hortigas",
        "clientPhone": "918231821",
        "type": "SMALL"
    },
    {
        "deliveryId": "722e266ffbc1425fa40d859ff16cbcb6",
        "warper": {
            "firstname": "Fernando",
            "lastname": "ultimo",
            "phonenumber": "913636580",
            "email": "warper1@hotmail.com"
        },
        "store": {
            "name": "continente",
            "postalcode": "rua do continente",
            "address": "rua do continente"
        },
        "state": "DELIVERED",
        "purchaseDate": 1630621992396,
        "deliverDate": null,
        "deliverAddress": "rua das hortigas",
        "clientPhone": "918231821",
        "type": "SMALL"
    }
]
```


## GET /warpers/vehicles

Gets the vehicles from the authenticated warper

### Response example


```
[
    {
        "username": "warper1",
        "type": "small",
        "registration": "AB-12-13"
    },
    {
        "username": "warper1",
        "type": "medium",
        "registration": "AB-12-14"
    }
]

```

## PUT /warpers/

Changes the non null information about the authenticated warper

| Name          | Type         |In         | Description                                        |
|---------------|--------------|-----------|--------------------------------------------------- |
| firstname     | string       |body       |The first name to be changed(optional)              |
| lastname      | string       |body       |The last name to be changed(optional)               |
| phonenumber   | string       |body       |The phonenumber to be changed(optional)             |
| email         | string       |body       |The email to be changed(optional)                   |
| password      | string       |body       |The password to be changed(optional)                |


### Response example

200 OK

## PUT /warpers/vehicles

Adds a vehicle to the authenticated warper

| Name          | Type         |In         | Description                                                                  |
|---------------|--------------|-----------|------------------------------------------------------------------------------|
| type          | string       |body       |The vehicle type (SMALL, MEDIUM, LARGE)                                       |
| registration  | string       |body       |The vehicle registration or description(if registration not aplicable)        |


### Response example

200 OK

400 BAD REQUEST 
If  invalid vehicle type

## DELETE /warpers/vehicles/{registration}

Deletes the vehicle with the given registration

| Name          | Type         |In         | Description                                                                  |
|---------------|--------------|-----------|------------------------------------------------------------------------------|
| registration  | string       |path       |The Registration of the vehicle                                               |


## POST /warpers/setActive

Tells the WarpDelivery System the Warper is active to receive deliveries

| Name              | Type         |In         | Description                                                               |
|-------------------|--------------|-----------|---------------------------------------------------------------------------|
| vehicle           | string       |body       |The vehicle registration which the warper will use                         |
| location          | location     |body       |The initial location of the warper                                         |
| notificationToken | string       |body       |The Notification Token from Firebase Cloud Messaging(optional)             |


### Request body example

```
{
    "vehicle" : "ab-bb-cc",
    "location" : {
        "latitude" : 32.705544771249215, 
        "longitude" :  -9.158995514842802
    },
    "notificationToken" : "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}

```

### Response Example

Status : 200 OK

## POST /warpers/confirmDelivery
Tells the WarpDelivery System the delivery has been delivered 

### Response Example

Status : 200 OK

Status : 400 BAD REQUEST
If the warper is currently delivering any delivery

## POST /warpers/location

Updates the location of the active warper

| Name              | Type         |In         | Description                                   |
|-------------------|--------------|-----------|------------------------------------------     |
| latitude          | double       |body       |The latitude of the warper                     |
| longitude         | double       |body       |The longitude of the warper                    |


### Request body example

```
{
  "latitude" : 32.705544771249215, 
  "longitude" :  -9.158995514842802
}

```

### Response Example

Status : 200 OK

## POST /warpers/revokeDelivery
Tells the WarpDelivery System to revoke the delivery
### Response Example

Status : 200 OK

Status : 400 BAD REQUEST
If the warper if the delivery has already been handed to the warper by the store

## PUT /warpers/SetInactive
Tells the WarpDelivery System to set the warper as inactive
### Response Example

Status : 200 OK

#Delivery Endpoints
These are endpoints related to deliveries

## GET /deliveries
Returns all the deliveries, can only be used by admins and requires an admin token

| Name              | Type         |In         | Description                                   |
|-------------------|--------------|-----------|------------------------------------------     |
| limit             |integer       |query      |The number of deliveries to retrieve (10 by default)|
| offset            |integer       |query      |Number of deliveries to skip (default is 0 by default)|

### Response Example
Status: 200 OK
```
[
    {
        "deliveryId": "a7bcdc793363415e8331f5ae35e05869",
        "storeId": "dce32cd4653042b0870672f5680af1ac",
        "state": "DELIVERED",
        "clientPhone": "968488765",
        "purchaseDate": 1629931911020,
        "deliverDate": 1629932031020,
        "deliverLatitude": 37.550886150928335,
        "deliverLongitude": -122.04632826266494,
        "deliverAddress": "rua das hortigas",
        "type": "MEDIUM"
    },
    ...
]
```

Status: 401 Unauthorized
Invalid or missing authorization token

## GET /deliveries/{deliveryId}
Returns the info for a single delivery

| Name              | Type         |In         | Description                                   |
|-------------------|--------------|-----------|------------------------------------------     |
| deliveryId        |string        |path       |The delivery id                                |

### Response Example

Status: 200 OK
```
{
	"deliveryId": "a7bcdc793363415e8331f5ae35e05869",
	"storeId": "dce32cd4653042b0870672f5680af1ac",
	"state": "DELIVERED",
	"clientPhone": "968488765",
	"purchaseDate": 1629931911020,
	"deliverDate": 1629932031020,
	"deliverLatitude": 37.550886150928335,
	"deliverLongitude": -122.04632826266494,
	"deliverAddress": "rua das hortigas",
	"type": "MEDIUM"
},

Status: 404 Not Found
{
    "errorMessage": "The delivery: 123 doesn't exist"
}