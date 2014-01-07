## Client API

This API is used by the web front end. 

You need to be authenticated against the OSM OAuth interface for all API calls. 

All GET calls return JSON, or GeoJSON if the response is geo.

***

`GET /api/challenges` 

Get a list of available challenges. 

Note that by default, this only returns challenges that are local to the user. Local challenges are challenges whose polygons cover less than the threshold set in the `MAX_SQ_DEGREES_FOR_LOCAL` configuration parameter, and the user's home location (as set in the OpenStreetMap user settings) lies within the challenge's polygon. See below for how to override this.

Parameters (all are optional):

* `contains=lon|lat` Return only challenges whose bounding polygon contains the point `(lon, lat)`. This will not return any 'global' challenges (that do not have bounding polygons defined).
* `difficulty=[1|2|3]` Return only challenges that are of a certain difficulty level, where 1 = easy, 2 = medium and 3 = hard.
* `all=true` Force return all challenges, regardless whether they are local or not.

### Example response

    [
      {
        "difficulty": 3,
         "slug": "test1",
         "islocal": false,
         "title": "Test Challenge 1"
      },
       {
        "difficulty": 1,
         "slug": "test2",
         "islocal": false,
         "title": "Test Challenge 2"
      },
    ]

***

`GET /api/challenge/<slug>`

Metadata on a challenge identified by `slug`

***

`GET /api/challenge/<slug>/stats` 

Statistics about a challenge identified by `slug`

***

`GET /api/challenge/<slug>/polygon` 

Get the polygon for the challenge identified by `slug`. The polygon identifies the spatial extent of the challenge. Returns the entire world unless the challenge provider supplied a different extent.

***

`GET /api/challenges/<slug>/task`

Return a (random) task for the challenge identified by `slug`

Parameters (all are optional):

* `near=lon|lat` Get challenges within a certain buffer (defined as
  `NEARBUFFER` in `maproulette.cfg`) of the point `lon|lat`). Note
  that all 'distances' are in degrees

* `assign={0|1}` To assign the task to a user or not. Defaults to 1
  (True)

***

`GET /api/challenge/<slug>/task/<task_identifier>` 

Get a specific task identified by `task_identifier` for the challenge
identified by `slug`
 
***

`POST /api/challenge/<slug>/task/<task_identifier>` 

Update the task identified by `task_id` for the challenge identified by `slug`.

FIXME what is the payload?

***

`GET /api/challenge/<slug>/task/<task_identifier>/geometries` 

Get the geometries involved with the task identified by `task_identifier` for the challenge
identified by `slug`. 

## Challenge API

This API is used by Challenge providers to define and update challenges and their task queue.
