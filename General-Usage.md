In general, prior to making any request, you need to first [login]](Login API). You may need to create a [user](User API) if you don't already have one. After logging in, send your authentication token in the `token` header of all subsequent requests.

### Typical Responses
**Success**: You have successfully completed a request. This message will often also include additional information specific to the request you made.

    {
        "status": {
            "code": 200,
            "message": ""
        }
    }

**Conflict**: There's a conflict in your request. Currently, this is only used by the session API.

    {
        "status": {
            "code": 409,
            "message": "Session already started"
        }
    }

**Not authorized**: You did not provide an authentication token in the 'token' header, or you do not have the privileges necessary to perform the request you made.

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
            "message": "Unable to complete request"
        }
    }