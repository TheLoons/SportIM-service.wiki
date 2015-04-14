The point API allows you to manipulate the scoring in an ultimate frisbee game. After getting a [session ID](Session API), send that in a 'session' header, in addition to your usual 'token' header with your authentication token for the following calls:

### Add points
To add a point, make a POST call to:

    ultimate/point/{eventID}

With a JSON body of:

    {
        "teamID": 1,
        "thrower":"john@doe.com",
        "receiver":"jane@doe.com",
        "opposingTeamID": 2
    }

The backend with tally up points thrown, points received, and points against for you. The possible responses are:

**Success**: You've successfully posted a point!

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
            "message": "Unable to save goal"
        }
    }