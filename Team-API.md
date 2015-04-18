### Location
    {API_ROOT}/rest/team

### Creating a team
To create team, POST the team JSON to rest/team, including your authentication token in the 'token' header:

    {
        "name":"The Loons",
        "sport":"SOCCER"
    }

You will receive a JSON response including the ID of your new team.

### Assigning team colors initially
To set the team colors initially, POST the team colors JSON to rest/team/{teamID}/colors with the following JSON format:

    {  
  	"id": 11,  
        "primaryColor": "DEADBEEF",  
        "secondaryColor": "BEADDEAD",  
        "tertiaryColor": "FFFF0000"  
    }

### Updating a team
To update a team's details, simply PUT to the rest/team/{teamID} with your updated JSON.

### Updating Team Colors
To update the team colors, simply PUT to rest/team/{teamId}/colors with the following JSON format:

    {
        "id": 11,  
        "primaryColor": "DEADBEEF",  
        "secondaryColor": "BEADDEAD",  
        "tertiaryColor": "FFFF0000"  
    }

### Adding a player to a team
To add a player to a team call:

    rest/team/{teamID}/add?login=<player_login>

### Viewing a team
To get a team's detail, send a GET to:

    rest/team/{teamID}

You will receive a response similar to:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "team": {
            "id": 11,
            "name": "The Loons",
            "owner": "ironman@stark.com",
            "players": [
                {
                    "firstName": "John",
                    "lastName": "Doe",
                    "login": "john@doe.com"
                },
                {
                    "firstName": "Tony",
                    "lastName": "Stark",
                    "login": "ironman@stark.com"
                }
            ],
            "sport":"SOCCER"
        }
    }

### Get all of the teams for your user
To get all of the teams you can edit, simply GET with your token in a 'token' header on:

    rest/team/edit 

### Get all of the teams you can view
To get all of the teams you can view, simply GET with your token in a 'token' header on:

    rest/team/view 

### Get all of the teams in a league
To get all of the teams you can view, simply GET with your token in a 'token' header on:

    rest/team?league=<leagueID> 

### Get the team colors for your team
To get the team colors for your team, simply GET with your token in a 'token' header on:

    rest/team/{id}/colors

### Deleting a team
To delete a team, call DELETE on:

    rest/team/{teamID}