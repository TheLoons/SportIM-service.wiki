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