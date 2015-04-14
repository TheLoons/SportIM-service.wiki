### Location
    {API_root}/rest/stat
    {API_root}/rest/pass

### Getting event statistics
To get the statistics for an event (excluding passes), use:

    rest/stats/event/{eventID}

Make sure to include a 'token' header with your authentication token. You will receive one of four responses responses, all in JSON format (note the "type" field telling you which sport has been returned):

**Success**: You have successfully retrieved the event statistics.

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "eventStats": {
            "type": "SOCCER",
            "totalGoals": 3,
            "totalShots": 10,
            "totalShotsOnGoal": 7,
            "teamStats": [
                {
                    "teamID": 1,
                    "goals": 2,
                    "goalsAgainst": 1,
                    "shots": 6,
                    "shotsOnGoal": 5,
                    "fouls": 5,
                    "yellow": 0,
                    "red": 0,
                    "playerStats": [
                        {
                            "login": "john@doe.com",
                            "goals": 1,
                            "goalsAgainst": 0,
                            "shots": 2,
                            "shotsOnGoal": 1,
                            "fouls": 2,
                            "yellow": 0,
                            "red": 0,
                            "minutes": 90
                        },
                        ...
                    ]
                },
                ...
            ]
        }
    }

**Not authorized**: You did not provide an authentication token in the 'token' header, or you do not have the privileges necessary to view this event.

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
            "message": "Unable to retrieve statistics"
        }
    }

### Getting team statistics
For getting overall team statistics, you can use:

    rest/stats/team/{teamID}

A successful result will look like:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "teamStats": {
            "type": "SOCCER",
            "teamID": 1,
            "goals": 25,
            "goalsAgainst": 13,
            "shots": 32,
            "shotsOnGoal": 28,
            "fouls": 15,
            "yellow": 5,
            "red": 2
        }
    }

### Getting player statistics
For getting overall player statistics, you can use:

    rest/stats/player?login=<login>

A successful result will look like (note that a player may have multiple sports' statistics returned):

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "playerStats": [
            {
                "type": "SOCCER",
                "login": "john@doe.com",
                "goals": 10,
                "goalsAgainst": 0,
                "shots": 32,
                "shotsOnGoal": 28,
                "fouls": 15,
                "yellow": 5,
                "red": 2,
               "minutes": 90
            }
        ]
    }

To limit the player statistics results to that player's stats for a given team, use:

    rest/stats/player?login=<login>&teamID=<teamID>

### Getting league statistics

For getting overall league statistics, you can use:

    rest/stats/league/{leagueID}

You will get results back in the form:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "leagueStats": {
            "type": "SOCCER",
            "leagueID": 112,
            "topScoringTeam": 81,
            "topTeamScore": 12,
            "goals": 23,
            "shots": 39,
            "shotsOnGoal": 30,
            "fouls": 43,
            "yellow": 15,
            "red": 3,
            "teamStats": [
                {
                    "teamID": 81,
                    "goals": 12,
                    "goalsAgainst": 5,
                    "shots": 17,
                    "shotsOnGoal": 14,
                    "fouls": 24,
                    "yellow": 7,
                    "red": 2,
                    "saves": 3
                },
                {
                    "teamID": 91,
                    "goals": 11,
                    "goalsAgainst": 6,
                    "shots": 22,
                    "shotsOnGoal": 16,
                    "fouls": 19,
                    "yellow": 8,
                    "red": 1,
                    "saves": 0
                }
            ]
        }
    }

### Passing Statistics
To get passing statistics for a player, team, or event, call `GET` on `rest/pass` with one of the following `GET` parameters set:

* player=\<login\>
* teamID=\<teamID\>
* eventID=\<eventID\>

**Player results**
Player results come back in the form:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "playerPasses": {
            "player": "jake@doe.com",
            "totalPassesMade": 4,
            "totalPassesReceived": 2,
            "passesMade": {
                "john@doe.com": 4,
                "jim@doe.com": 6
            },
            "passesReceived": {
                "jane@doe.com": 2
            }
        }
    }

**Team results**
Team results come back in the form:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "teamPasses": {
            "teamID": 1,
            "totalPasses": 0,
            "passes": [
                {
                    "to": "john@doe.com",
                    "from": "jane@doe.com",
                    "count": 2
                },
                {
                    "to": "jake@doe.com",
                    "from": "jane@doe.com",
                    "count": 2
                }
            ]
        }
    }

**Event results**
Event passing results come back in the form of:

    {
        "status": {
            "code": 200,
            "message": ""
        },
        "eventPasses": [
            {
                "teamID": 2,
                "totalPasses": 5,
                "passes": [
                    {
                        "to": "rimando@test.com",
                        "from": "beckerbomb@test.com",
                        "count": 5
                    }
                ]
            },
            {
                "teamID": 1,
                "totalPasses": 6,
                "passes": [
                    {
                        "to": "jane@doe.com",
                        "from": "john@doe.com",
                        "count": 2
                    },
                    {
                        "to": "jake@doe.com",
                        "from": "jane@doe.com",
                        "count": 4
                    }
                ]
            }
        ]
    }

### Ultimate Frisbee Statistics Format

The above examples have shown the format for soccer statistics. Below are a few examples of ultimate frisbee statistics.

**Team**:
    {
        "status": {
            "code": 200,
            "message": ""
        },
        "teamStats": {
            "type": "ULTIMATE_FRISBEE",
            "teamID": 310,
            "pointsFor": 2,
            "pointsAgainst": 1,
            "fouls": 1
        }
    }

**League**:
    {
        "status": {
            "code": 200,
            "message": ""
        },
        "leagueStats": {
            "type": "ULTIMATE_FRISBEE",
            "leagueID": 115,
            "topScoringTeam": 310,
            "topTeamScore": 2,
            "teamStats": [
                {
                    "type": "ULTIMATE_FRISBEE",
                    "teamID": 310,
                    "pointsFor": 2,
                    "pointsAgainst": 1,
                    "fouls": 1
                },
                {
                    "type": "ULTIMATE_FRISBEE",
                    "teamID": 311,
                    "pointsFor": 1,
                    "pointsAgainst": 2,
                    "fouls": 1
                }
            ],
            "points": 3,
            "fouls": 2
        }
    }

**Player**:
    {
        "status": {
            "code": 200,
            "message": ""
        },
        "playerStats": [
            {
                "type": "ULTIMATE_FRISBEE",
                "login": "rimando@rslsportim.com",
                "pointsThrown": 2,
                "pointsReceived": 0,
                "fouls": 0
            }
        ]
    }