In order to track statistics for an event, you must first obtain a session lock and ID. Once obtained, you must send the session ID in the 'session' header of all subsequent statistics tracking requests, in addition to your 'token' header containing the user authentication token.

To obtain a session ID, see the [Session API](Session API) at path /rest/session/{eventID}.

After receiving a session ID for your event, you can add points, fouls, and passes by visiting the following APIs:

- [Point](Ultimate Frisbee Point API)
- [Foul](Ultimate Frisbee Foul API)
- [Pass](Passing API)
- [Aggregation](Aggregation API)

Once you have completed your statistics tracking, **finalize** your results by making a `POST` to:

    ultimate/finalize/{eventID}

To retrieve statistics once recorded, use the [aggregation API](Aggregation API).

### Deleting statistics

To delete an event's statistics, make a `DELETE` call on:

    rest/stats/event/{eventID}