### Location
    {API_root}/rest/login

### Special notes
This API is designed to _only_ be used over an SSL connection as it uses basic authentication.

### Logging in
To log in as a user, POST to:

    rest/login

And send a body with:

    {
        "login":"john@doe.com",
        "password":"pass"
    }

You will receive one of three responses, all in JSON format:

**Success**: You have successfully logged in. Provide this token in a 'token' header of subsequent requests.

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "token": "fsdfjs8fdjklw90fj9w0qdj="
    }

**Invalid login**: You've sent an invalid username or password.

    {
        "status": {
            "code": 401,
            "message": "Bad username or password"
        }
    }

**Internal Server Error**: Something's gone wrong on the server side. Try again later and contact the server administrator.

    {
        "status": {
            "code": 500,
            "message": "Unable to start session"
        }
    }