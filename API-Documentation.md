# Index
Clients
Warpers
Deliveries

# Client Endpoints

## GET /client

Returns all clients

### Response example


```
[
    {
        "username": "user1",
        "firstname": "user",
        "lastname": "one",
        "phonenumber": "965240932",
        "email": "user1@gmail.com",
        "password": "asdada",
        "addresses": [
			{
				"clientUsername": "user1",
				"postalCode": "7350-023",
				"address": "addresst11est"
			}
		]
    },
    {
        "username": "user2",
        "firstname": "user",
        "lastname": "two",
        "phonenumber": "968238732",
        "email": "user2@gmail.com",
        "password": "pw123",
        "addresses": [
			{
				"clientUsername": "user2",
				"postalCode": "2470-031",
				"address": "address2test"
			}
		]
    }
]
```




## GET /client/{username}

Returns a client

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
	"phonenumber": "965240932",
	"email": "user1@gmail.com",
	"password": "asdada",
    "addresses": [
        {
            "clientUsername": "user1",
            "postalCode": "7350-023",
            "address": "addresst11est"
        }
    ]
}
```
User doesn't exist
```
Status: 404
Body:
{
    "detail": "The user: user8 doesn't exist",
    "type": "/probs/resource-doesnt-exists"
} 
```

## GET /client/{username}/addresses

Returns a client's adresses

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |

### Response example


```
[
    {
        "clientUsername": "user1",
        "postalCode": "73703",
        "address": "addresst11est"
    ,}
    ...
]
```

## GET /client/{username}/addresses/{id}

Returns a client's address

### Parameters

| Name          | Type          |In         |
|---------------|---------------|-----------|
| username      | string        |path       |
| id		    | integer     	|path       |

### Response example


```
{
    "clientUsername": "user1",
    "postalCode": "7370-031",
    "address": "address test"
}
```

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
