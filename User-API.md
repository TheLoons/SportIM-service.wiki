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

### Getting a user, once alerts have been set
Simply send a GET request, with the token in the header, and the login as a query param: This will return a JSON response back with the format:
    {  
    "status": {  
      "code": 200,  
      "message": "" 
      }, 
      "user": {    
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
    }  

With both the GET and PUT updates, the numbers associated with the preferences for "Game", "Practice", "Meeting", and "Other", represent the amount, in hours, that the user wishes to be notified.  
  
For the "Receive Email" and "Receive Text" numbers, this is a binary way of indicating "true" (1) or "false" (0).  

### Delete a user
To delete a user, simply send a DELETE request to the path rest/user/{login}, with the appropriate header token parameter. If allowed, you will receive a response JSON back in the format:  

    { 
     "status": { 
      "code": 200,  
      "message": "" 
      }  
    }  

### Unauthorized error response
If the user is not authorized to GET/POST/PUT/DELETE the player (i.e. Not the actual player), then a response will come back looking like:  

    {  
     "status": {  
      "code": 401,  
      "message": "Not authorized"  
      }  
    }  
