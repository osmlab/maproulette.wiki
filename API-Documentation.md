## Client API

This API is used by the web front end. 

You need to be logged in for all API calls except the first one. 

***

`GET /api/client/challenges` 

Get challenges, either one at a time, or as a list.

Parameters (all are optional):

* `contains=lon|lat` Return only challenges whose bounding polygon contains the point `(lon, lat)`. This will not return any 'global' challenges (that do not have bounding polygons defined).
* `difficulty=[1|2|3]` Return only challenges that are of a certain difficulty level, where 1 = easy, 2 = medium and 3 = hard.

***

`GET /api/client/challenges/<slug>` 

Metadata on a challenge identified by `slug`

***

`GET /api/client/challenges/<slug>/stats` 

Statistics about a challenge identified by `slug`

***

`GET /api/client/challenges/<slug>/tasks`

Return tasks for the challenge identified by `slug`

Parameters (all are optional):

* `near=lon|lat` Get challenges within a certain buffer (defined as
  `NEARBUFFER` in `maproulette.cfg`) of the point `lon|lat`). Note
  that all 'distances' are in degrees

* `num=#` The number of tasks to return (defaults to 1)

* `assign={0|1}` To assign the task to a user or not. Defaults to 1
  (True)

***

`GET /api/client/challenges/<slug>/tasks/<task_id>` 

Get a specific task identified by `task_id` for the challenge
identified by `slug`
 
***

`POST /api/client/challenges/<slug>/tasks/<task_id>` 

Update the task identified by `task_id` for the challenge identified by `slug`.

## Challenge API

This API is used by Challenge providers to define and update challenges and their task queue.
