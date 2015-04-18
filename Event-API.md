### Location
    {API_root}/rest/event
    {API_root}/rest/events

### Creating an event
To create an event, POST your event JSON to rest/event, and make sure to include your [token](Login API) in the 'token' header.

    {
        "title":"test event",
        "start":"2015-4-04T00:00:00Z",
        "end":"2015-4-04T02:00:00Z",
        "teamIDs":[11,101],
        "playerIDs":["rimando@stark.com"],
        "tournamentID":11,
        "location": "The usual place",
        "type": "Meeting"
    }

[Player IDs](User API), [team IDs](Team API), and the [tournament ID](Tournament API) are optional. If included, they must be IDs of existing players, teams, or a tournament.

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

### Getting event information
To get event details, call GET on the following URL with your authentication token in the 'token' header:

    rest/event/{eventID}

If all goes well, you will receive a JSON response like the following:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "event": {
            "title": "Practice",
            "owner": "john@doe.com",
            "start": "2015-02-06T13:00:00.000Z",
            "end": "2015-02-06T17:00:00.000Z",
            "teams": [
                {
                    "id": 81,
                    "name": "Real Salt Lake",
                    "owner": "john@test.com"
                },
                {
                    "id": 91,
                    "name": "Seattle Sounders",
                    "owner": "john@test.com"
                }
            ],
            "players": [],
            "id": 101,
            "editable": true,
            "sport":"SOCCER"
        }
    }

### Updating an event
To update an existing event, PUT to rest/event/{eventID} with the same JSON used in the POST with any updates you'd like to make.

### Getting batch overview information
To get a batch of event information for a date range, call GET using:

    rest/events?start=2015-01-01T00:00:00Z&end=2016-01-01T00:00:00Z

The date strings for the start and end parameters are expected to be in UTC time formatted strings (in the UTC timezone).

### Creating a batch of events
To create multiple events at once, POST a JSON array of events as specified in **Creating an event** to:

    rest/events

### Deleting an event
To delete an event, call DELETE on:

    rest/event/{eventID}