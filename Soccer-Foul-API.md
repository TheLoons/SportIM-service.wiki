The foul API allows you to record and retrieve fouls committed during an event. After getting a [session ID](https://github.com/TheLoons/SportIM-service/wiki/Soccer-Session-API), send that in a 'session' header, in addition to your usual 'token' header with your authentication token for the following calls:

### Add fouls
To add a foul (including red or yellow cards), make a POST call to:

    soccer/foul/{eventID}

With a JSON body of:

    {
        "player":"john@doe.com"
    }

And optional "red" and "yellow" fields. For example, the following is also valid:

    {
        "player":"john@doe.com",
        "yellow":"true"
    }

The possible responses are:

**Success**: You've successfully posted a foul and/or card!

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