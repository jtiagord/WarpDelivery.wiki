# Index
Store Endpoints [link](#store-endpoints)

# Store Endpoints

This are the store endpoints, you need to be authenticated as a store to use the endpoints below.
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
```
Status: 400 BAD REQUEST
{
    "errorMessage": "The distance from delivery and the store are too large"
}
```
The delivery location and the store location are too far away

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




## DELETE /client/{username}/addresses/{id}

Deletes a client's address

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |
| id		    | integer     	|path       |

### Response example

Deleted
```
200 OK
```

Resource doesn't exist
```
404 NOT FOUND
```

## GET /client/{username}/deliveries

Returns all client deliveries

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |

### Response example


```
[
    {
        "deliveryId": 1,
        "clientUsername": "user1",
        "warperUsername": "warper1",
        "state": "Entregue",
        "purchaseDate": "2021-06-06T02:13:23.784+00:00",
        "deliveryDate": 2021-06-06T02:50:23.784+00:00,
        "rating": 1,
        "price": 0.02,
        "reward": 0.05,
        "type": "medio",
        "transitions": [
            {
                "transitionDate": "2021-06-06T02:27:53.111+00:00",
                "previousState": "Entregue",
                "nextState": "Em processamento"
            },
            {
                "transitionDate": "2021-06-06T02:28:01.814+00:00",
                "previousState": "Em processamento",
                "nextState": "Entregue"
            }
        ]
    },
	...
]
```

## GET /client/{username}/deliveries/{deliveryid}

Returns all client deliveries

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username	    | string	    |path       |
| deliveryid    | integer       |path       |

### Response example


```
[
    {
        "deliveryId": 1,
        "clientUsername": "user1",
        "warperUsername": "warper1",
        "state": "Entregue",
        "purchaseDate": "2021-06-06T02:13:23.784+00:00",
        "deliveryDate": 2021-06-06T02:50:23.784+00:00,
        "rating": 1,
        "price": 0.02,
        "reward": 0.05,
        "type": "medio",
        "transitions": [
            {
                "transitionDate": "2021-06-06T02:27:53.111+00:00",
                "previousState": "Entregue",
                "nextState": "Em processamento"
            },
            {
                "transitionDate": "2021-06-06T02:28:01.814+00:00",
                "previousState": "Em processamento",
                "nextState": "Entregue"
            }
        ]
    },
    ...
]	
```

## GET /client/{username}/deliveries/{deliveryid}/transitions

Returns all state transitions in a delivery

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username	    | string	    |path       |
| deliveryid    | integer       |path       |

### Response example


```
{	
	{
		"transitionDate": "2021-06-06T02:27:53.111+00:00",
		"previousState": "Entregue",
		"nextState": "Em processamento"
	},
	{
		"transitionDate": "2021-06-06T02:28:01.814+00:00",
		"previousState": "Em processamento",
		"nextState": "Entregue"
	}	
}	
```

## POST /client/{username}/deliveries/{deliveryid}

Gives a rating and reward to a delivery

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username   	| string      	|path       |
| deliveryid    | integer       |path       |

### Response example

OK
```
"200 CREATED"
```

## POST /client

Adds a new client 

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |body       |
| firstname   	| string        |body      	|
| lastname  	| string        |body      	|
| phoneNumber  	| string        |body    	|
| password 		| string        |body       |
| email 		| string        |body      	|


### Response example

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request //TODO:
```

## POST /client/{username}/addresses

Adds a new address to a client

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| postalCode    | string        |body       |
| address    	| string        |body      	|


### Response example

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request //TODO:
```

# WARPER
## GET /warper

Returns all warpers

### Response example


```
[
    {
        "username": "user1",
        "firstname": "user",
        "lastname": "one",
        "phonenumber": "928404972",
        "email": "user1@gmail.com",
        "password": "pw",
        "state": "active",
        "vehicles": [
            {
                "username": "user1",
                "vehicleType": "ligeiro passageiros",
                "vehicleRegistration": "25-AJ-18"
            }
        ]
    },
    ...
]
```

# GET /warper/{username}

Returns a warper

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |

### Response example


```
{
	"username": "user1",
	"firstname": "user",
	"lastname": "one",
	"phonenumber": "928404972",
	"email": "user1@gmail.com",
	"password": "pw",
	"state": "active",
	"vehicles": [
		{
			"username": "user1",
			"vehicleType": "ligeiro passageiros",
			"vehicleRegistration": "25-AJ-18"
		}
	]
}
```

# GET /warper/{username}/vehicles

Returns a warper's vehicles

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |

### Response example


```
[
    {
        "username": "user1",
        "vehicleType": "lig. passageiros",
        "vehicleRegistration": "23-AJ-18"
    }
    ...
]
```

# GET /warper/{username}/vehicles/{vehicleRegistation}


//TODO


# DELETE /warper/{username}

Removes a warper

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |

### Response example

OK
```
Status: 200 OK
```

## POST /warper

Adds a new warper

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |body       |
| firstname   	| string        |body      	|
| lastname  	| string        |body      	|
| phoneNumber  	| string        |body    	|
| password 		| string        |body       |
| email 		| string        |body      	|


### Response example

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request //TODO:
```

## POST /client/{username}/vehicles

Adds a new address to a client

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username	    | string        |path      	|
| type    		| string        |body      	|
| registration  | string        |body      	|

## POST /client/{username}/vehicles/{registration}

Deletes a vehicle

### Parameters

| Name                 | Type          |In          |
|----------------------|---------------|------------|
| username	           | string        |path      	|
| registration  	   | string        |path     	|

### Response example

Resource deleted
```
Status: 200 OK
```


Resource not found
```
Status: 404 NOT FOUND
```

# DELIVERIES

# GET /deliveries

Returns all deliveries

### Response example


```
[
    {
        "deliveryId": 1,
        "clientUsername": "user1",
        "warperUsername": "warper1",
        "state": "Entregue",
        "purchaseDate": "2021-06-06T02:13:23.784+00:00",
        "deliveryDate": 2021-06-06T02:50:23.784+00:00,
        "rating": 1,
        "price": 0.02,
        "reward": 0.05,
        "type": "medio",
        "transitions": [
            {
                "transitionDate": "2021-06-06T02:27:53.111+00:00",
                "previousState": "Entregue",
                "nextState": "Em processamento"
            },
            {
                "transitionDate": "2021-06-06T02:28:01.814+00:00",
                "previousState": "Em processamento",
                "nextState": "Entregue"
            }
        ]
    },
    ...
]
```

# GET /deliveries/{deliveryid}

Returns a delivery

### Parameters

| Name                 | Type          |In          |
|----------------------|---------------|------------|
| deliveryid           | string        |path      	|

### Response example


```
{
    "deliveryId": 1,
    "clientUsername": "user1",
    "warperUsername": "warper1",
    "state": "Entregue",
    "purchaseDate": "2021-06-06T02:13:23.784+00:00",
    "deliveryDate": 2021-06-06T02:50:23.784+00:00,
    "rating": 1,
    "price": 0.02,
    "reward": 0.05,
    "type": "medio",
    "transitions": [
        {
            "transitionDate": "2021-06-06T02:27:53.111+00:00",
            "previousState": "Entregue",
            "nextState": "Em processamento"
        },
        {
            "transitionDate": "2021-06-06T02:28:01.814+00:00",
            "previousState": "Em processamento",
            "nextState": "Entregue"
        }
    ]
}
```

# POST /deliveries/{deliveryid}/state

Updates delivery state

### Parameters

| Name                 | Type          |In          |
|----------------------|---------------|------------|
| deliveryid           | string        |path      	|
| newState             | string        |body      	|

### Response example

OK

```
200 OK
```

Delivery not found
```
404 NOT FOUND
```

# Store

# POST /addDelivery //TEMPORARY

Adds a new delivery

### Types

```
Location{
    latitude: double
    longiture: double
}
```

### Parameters

| Name                 | Type          |In          |
|----------------------|---------------|------------|
| storeId              | integer       |body     	|
| storeLocation        | Location      |body      	|
| deliverySize         | string        |body      	|
| deliveryLocation     | Location      |body      	|

```
``

### Response example

OK

```
200 OK
```

Bad parameters
```
400 BAD REQUEST //TODO:
```
