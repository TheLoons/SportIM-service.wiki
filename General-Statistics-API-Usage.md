To use any statistics tracking API, you must first reserve a [session token](Session API) for the event you wish to track. All statistics gathered can be retrieved via the [aggregation](Aggregation API) and [passing](Passing API) APIs.

To obtain a list of supported sports, make a `GET` request to:

    rest/sports