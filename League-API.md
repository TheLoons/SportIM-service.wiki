### Location
    {API_ROOT}/rest/league

### Creating a league
To create league, POST the league JSON to rest/league, including your authentication token in the 'token' header:

    {
        "name":"The League of Loons",
        "sport":"soccer"
    }

You will receive a JSON response including the ID of your new league.

### Updating a league
To update a league's details, simply PUT to the rest/league/{leagueID} with your updated JSON.

### Adding a team to a league
To add a team to a league call:

    rest/league/add/{leagueId}?teamId=<teamId>

### Viewing a league
To get a league's detail, send a GET to:

    rest/league/{leagueID}

You will receive a response similar to:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "league": {
            "id": 11,
            "name": "Test League",
            "owner": "john@doe.com",
            "teams": [
                {
                    "id": 11,
                    "name": "Test Team",
                    "owner": "john@doe.com"
                },
                {
                    "id": 12,
                    "name": "Test Team 2",
                    "owner": "john@doe.com"
                }
            ],
            "sport": "soccer"
        }
    }

### Get all of the leagues for your user
To get all of the leagues you can edit, simply GET with your token in a 'token' header on:

    rest/league 

### Deleting a league
To delete a league, call DELETE on:

    rest/league/{leagueID}