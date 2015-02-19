The time API must be used if you wish to track minutes played for your players.

### Location
    {API_root}/soccer/time

### Starting a game
To start a game make a POST call to the following, where {eventID} is the ID of the event you want to start:

    soccer/time/start/{eventID}

Include the following JSON in your POST body, where `timestamp` is a UTC timestamp:

    {
        "teamID": 1,
        "starters": [ "player1@test.com", "player2@test.com" ],
        "teamID2": 2,
        "starters2": [ "player3@test.com", "player4@test.com" ],
        "timestamp":"2015-01-01T00:00:00Z"
    }

Make sure to include a 'token' header with your authentication token and a 'session' header with your session token. If successful, you will receive:

**Success**: You have successfully recorded the start of the event.

    {
        "status": {
            "code": 200,
            "message": ""
        }
    }

### Ending the half
To end the first half, send a POST to `soccer/time/halfend/{eventID}` with the POST body:

    {
        "timestamp":"2015-01-01T00:00:00Z"
    }

### Starting the next half
To start the second half, send a POST to `soccer/time/halfstart/{eventID}` with the POST body:

    {
        "timestamp":"2015-01-01T00:00:00Z"
    }

### Ending the game
To end the game, send a POST to `soccer/time/end/{eventID}` with the POST body:

    {
        "timestamp":"2015-01-01T00:00:00Z"
    }

### Subbing players
To sub players, POST to `soccer/time/sub/{eventID}` with the POST body:

    {
        "teamID": 1,
        "subOn": "player1@test.com",
        "subOff": "player2@test.com",
        "timestamp": "2015-01-01T00:00:00Z"
    }