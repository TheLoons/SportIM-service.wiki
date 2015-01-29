The goal API allows you to manipulate the scoring in a game. After getting a [session ID](https://github.com/TheLoons/SportIM-service/wiki/Soccer-Session-API), send that in a 'session' header, in addition to your usual 'token' header with your authentication token for the following calls:

### Add goals
To add a goal, make a POST call to:

    soccer/goal/{eventID}

With a JSON body of:

    {
        "player":"john@doe.com",
        "assist":"jane@doe.com",
        "goalkeeper":"jim@doe.com"
    }

The backend with tally up goals, assists, and goals against (for the goalkeepers) for you. The possible responses are:

**Success**: You've successfully posted a goal!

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
            "code": 401,
            "message": "Malformed request"
        }
    }


**Internal server error**: Something's gone wrong on the server side. Try again later and contact the server administrator.

    {
        "status": {
            "code": 500,
            "message": "Unable to start session"
        }
    }