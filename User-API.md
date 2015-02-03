JSON example for PUT:

{  
        "firstName": "Tony",  
        "lastName": "Stark",  
        "login": "ironman@stark.com",  
        "phone": "8018675309",  
        "gameAlert": 1,  
        "practiceAlert": 2,  
        "meetingAlert": 3,  
        "otherAlert": 4  
}

GET / PUT  
@Path("/alert/{login}")  
(@PathParam("login") final String login, @HeaderParam("token") final String token)  