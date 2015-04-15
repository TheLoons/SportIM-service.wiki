### Location
    {API_ROOT}/rest/user

### Creating a user  
To create a user, POST the user JSON to rest/user with the following JSON:

    {  
      "firstName": "Tony",  
      "lastName": "Stark",  
      "login": "ironman@stark.com",  
      "phone": "8018675309", 
      "password": "password"  
    }  

Assuming no other errors, you will receive a JSON response back, indicating the user was created with a status of 200.  

### Retrieving a user, once created
To retrieve a user, simply GET, with authentication token in header "token", to rest/user/{login}. This will return a JSON back with:

    {  
    "status": {  
      "code": 200,  
      "message": "" 
      }, 
      "user": {    
        "firstName": "Tony",  
        "lastName": "Stark",  
        "login": "ironman@stark.com",  
        "phone": "8018675309"  
      }
    }


### Editing user, and setting alert preferences
To edit a user, and set alert preferences, after initial creation, simply use the following JSON to PUT to rest/user/alert/  

JSON example for PUT:

    {  
    "firstName": "Tony",  
    "lastName": "Stark",  
    "login": "ironman@stark.com",  
    "phone": "8018675309",  
    "gameAlert": 1,  
    "practiceAlert": 2,  
    "meetingAlert": 3,  
    "otherAlert": 4,  
    "receiveEmail": 1,  
    "receiveText": 1  
    }

GET
@Path("/alert")  
(@QueryParam("login") final String login, @HeaderParam("token") final String token)  
PUT  
@Path("/alert")  
(@HeaderParam("token") final String token)  