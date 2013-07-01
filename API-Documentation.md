## Client API

This API is used by the web front end. 

You need to be logged in for all API calls except the first one. 

`GET /api/challenges` 

Get challenges, either one at a time, or as a list.

***

`GET /api/challenges/<challenge_id>/meta` 

Metadata on a challenge identified by `challenge_id`

***

`GET /api/challenges/<challenge_id>/stats` 

Statistics about a challenge identified by `challenge_id`

***

`GET /api/challenges/<challenge_id>/tasks/<task_id>` 

Get a specific task identified by `task_id` for the challenge identified by `challenge_id`

Parameters:

* `near=lon|lat` _optional_ Get a challenge within a certain buffer (defined as `NEARBUFFER` in `maproulette.cfg`) of the point `(lon, lat)`. Note that all 'distances' are in degrees.

***

`PUT /api/challenges/<challenge_id>/tasks/<task_id>` 

Update the task identified by `task_id` for the challenge identified by `challenge_id`

***

`GET /api/user/preferences` 

Get user preferences

***

`PUT /api/user/preferences/<key>` - 

Update user preference identified by `key`

## Challenge API

This API is used by Challenge providers to define and update challenges and their task queue.