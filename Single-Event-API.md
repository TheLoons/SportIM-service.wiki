### Location
    {API_root}/rest/event

### Creating an event
To create an event, POST your event JSON to rest/event, and make sure to include your [token](Login API) in the 'token' header.

    {
        "title":"test event",
        "start":"2014-12-04T00:00:00Z",
        "end":"2014-12-04T02:00:00Z",
        "teamIDs":[1,2],
        "playerIDs":["fake@test.com"],
        "tournamentID":2
    }

Player IDs, team IDs, and the tournament ID are optional. If included, they must be IDs of existing players, teams, or a tournament.

You will receive one of four responses, all in JSON format:

**Success**: You have successfully created an event. The "id" field includes the ID of your newly created event.

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "id":1
    }

**Not authorized**: You did not provide an authentication token in the 'token' header, or you do not have the privileges necessary to create an event.

    {
        "status": {
            "code": 401,
            "message": "Not authorized"
        }
    }

**Bad request**: Your request was malformed.

    {
        "status": {
            "code": 400,
            "message": "Details here"
        }
    }

**Internal Server Error**: Something's gone wrong on the server side. Try again later and contact the server administrator.

    {
        "status": {
            "code": 500,
            "message": "Unable to create event."
        }
    }