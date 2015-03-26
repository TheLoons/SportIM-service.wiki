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

### Creating a Bracket Tournament

To create a bracket tournament, first post the tournament as described above. Then, batch post all of the tournament events with the returned tournament ID. When posting these events, you must also specify an `id` and `nextEventID` field on each event. The `nextEventID` field references the `id` field of the event that follows in the bracket.

For example, in the diagram below, the event with `id` 1 would have `nextEventID` 5:

![](https://github.com/TheLoons/SportIM-service/blob/master/wiki/images/bracket.png)

When you retrieve any of these events, the `nextEventID` field will be filled with the correct event ID from the database.