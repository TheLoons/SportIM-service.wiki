The shot API allows you to save non-scoring shots. After getting a [session ID](Soccer Session API), send that in a 'session' header, in addition to your usual 'token' header with your authentication token for the following calls:

### Add shot
To add a shot, make a POST call to:

    soccer/shot/{eventID}

With a JSON body of:

    {
        "player":"john@doe.com",
        "teamID":1
        "goalkeeper":"jim@doe.com",
        "goalieTeamID":2,
        "onGoal":true
    }

If the shot is not on goal, you can set onGoal to false and eliminate the `goalkeeper` and `goalieTeamID` fields. The backend with tally up shots, shots on goal, and saves (for the goalkeepers) for you. The possible responses are:

**Success**: You've successfully posted a shot!

    {
        "status": {
            "code": 200,
            "message": ""
        }
    }

**Not authorized**: Either your session ID is invalid or your authentication token is invalid.

    {
        "status": {
            "code": 401,
            "message": "Not authorized"
        }
    }

**Malformed request**: Make sure you have the required fields listed above.

    {
        "status": {
            "code": 400,
            "message": "Malformed request"
        }
    }


**Internal server error**: Something's gone wrong on the server side. Try again later and contact the server administrator.

    {
        "status": {
            "code": 500,
            "message": "Unable to save shot"
        }
    }