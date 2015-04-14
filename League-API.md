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

### Adding a league table
You can add a tournament to a league as a league table (or season schedule). Once added, you can get the results of the tournament from the appropriate sport plugin as a league standings table. To add a tournament as a league table POST to `rest/league/{id}/table` where `{id}` is the league ID with a body containing the tournament ID (as always, remember to include your authentication token):
    
    {
      "tournamentId": 1,
      "desc": "Season Schedule 2015"
    }

### Getting the results of a league table
To get the current results for a table, call GET on `rest/league/{leagueID}/table/{tableID}` where {leagueID} is the league ID and {tableID} is the tournament ID for the table. You will get results in the form (this example is for a soccer league):

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "tournamentResults": [
            {
                "teamID": 91,
                "rank": 1,
                "wins": 1,
                "losses": 0,
                "ties": 0,
                "goalsFor": 2,
                "goalsAgainst": 0,
                "points": 3
            },
           {
                "teamID": 292,
                "rank": 2,
                "wins": 0,
                "losses": 0,
                "ties": 0,
                "goalsFor": 0,
                "goalsAgainst": 0,
                "points": 0
            },
        ]
    }

### Getting a list of tables for a league
To get a list of all tables for a league, call GET on `rest/league/{id}/table` where `{id}` is the league ID (as always, remember to include your authentication token). You will get results in the form:

    {
      "status": {
                  "code": 200,
                  "message": ""
                },
      "tables": [
                  {
                    "tournamentId": 1,
                    "desc": "Season Schedule 2015"
                  },
                  {
                    "tournamentId": 2,
                    "desc": "Season Schedule 2016"
                  }
                ]
    }