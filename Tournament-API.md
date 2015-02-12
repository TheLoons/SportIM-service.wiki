### Location
    {API_ROOT}/rest/tournament

### Creating a tournament
To create tournament, POST the tournament JSON to rest/tournament, including your authentication token in the 'token' header:

    {
        "tournamentName":"The Loons Tournament",
        "desc":"An awesome tournament for water fowl",
        "leagueId":1
    }

You will receive a JSON response including the ID of your new tournament.

### Updating a tournament
To update a team's details, simply PUT to the rest/tournament/{tournamentID} with your updated JSON.

### Viewing a tournament
To get a tournament detail, send a GET to:

    rest/tournament/{tournamentID}

You will receive a response similar to:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "tournament": {
            "id": 11,
            "tournamentName": "The Loons Tournament",
            "desc":"An awesome tournament for water fowl",
            "leagueId":1
        }
    }

### Deleting a tournament
To delete a tournament, call DELETE on:

    rest/tournament/{tournamentID}