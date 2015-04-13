In order to track statistics for an event, you must first obtain a session lock and ID. Once obtained, you must send the session ID in the 'session' header of all subsequent statistics tracking requests, in addition to your 'token' header containing the user authentication token.

To obtain a session ID, see the [Session API](https://github.com/TheLoons/SportIM-service/wiki/Soccer-Session-API) at path /soccer/session/{eventID}.

After receiving a session ID for your event, you can start/end the game, add goals, fouls, and passes by visiting the following APIs:

- [Session](Soccer Session API)
- [Time](Soccer Time API)
- [Goal](Soccer Goal API)
- [Foul](Soccer Foul API)
- [Pass](Soccer Passing API)
- [Aggregation](Soccer Aggregation API)

To retrieve statistics once recorded, use the [aggregation API](Soccer Aggregation API).

### Deleting statistics

To delete an event's statistics, make a `DELETE` call on:

    soccer/stats/event/{eventID}