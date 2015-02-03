### Location
    {API_root}/soccer/session

### Starting a session
To start a session for an event make a GET call to the following, where {eventID} is the ID of the event you want to track:

    soccer/session/{eventID}

Make sure to include a 'token' header with your authentication token. You will receive one of four responses responses, all in JSON format:

**Success**: You have successfully started a session. Provide this session ID in a 'session' header of subsequent requests.

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "session": "cc9d1143-1808-4d44-ac04-93c2bb49d7ac"
    }

**Session Already Started**: Someone has already started a session for this event. If you want to reset the session and claim the session ID, see [Resetting a session](https://github.com/TheLoons/SportIM-service/wiki/Soccer-Session-API#resetting-a-session) below.

    {
        "status": {
            "code": 409,
            "message": "Session already started"
        }
    }

**Not authorized**: You did not provide an authentication token in the 'token' header, or you do not have the privileges necessary to track statistics on this event.

    {
        "status": {
            "code": 401,
            "message": "Not authorized"
        }
    }

**Internal Server Error**: Something's gone wrong on the server side. Try again later and contact the server administrator.

    {
        "status": {
            "code": 500,
            "message": "Unable to start session"
        }
    }

### Resetting a session
If a session has already been started for your event, you can re-claim it by resetting the event's session and getting a new session ID. _This will end anyone else's session on this event_. To do this, call GET on:

    soccer/session/reset/{eventID}

The possible responses follow the pattern set by the main session call above.