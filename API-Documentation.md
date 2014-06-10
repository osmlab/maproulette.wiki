## Client API

This API is used by the web front end. 

You need to be authenticated against the OSM OAuth interface for all API calls. 

All GET calls return JSON, or GeoJSON if the response is geo.

***
### List Challenges

`GET /api/challenges` 

Get a list of available challenges. 

Note that by default, this only returns challenges that are local to the user. Local challenges are challenges whose polygons cover less than the threshold set in the `MAX_SQ_DEGREES_FOR_LOCAL` configuration parameter, and the user's home location (as set in the OpenStreetMap user settings) lies within the challenge's polygon. See below for how to override this.

Parameters (all are optional):

* `contains=lon|lat` Return only challenges whose bounding polygon contains the point `(lon, lat)`. This will not return any 'global' challenges (that do not have bounding polygons defined).
* `difficulty=[1|2|3]` Return only challenges that are of a certain difficulty level, where 1 = easy, 2 = medium and 3 = hard.
* `all=true` Force return all challenges, regardless whether they are local or not.

#### Example response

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
### Get Challenge Details

`GET /api/challenge/<slug>`

Metadata on a challenge identified by `slug`

#### Example Response

    {
      "description": "This describes the fifth test challenge in more detail",
      "done_dlg": {
        "buttons": "",
        "text": "This area is being loaded in your editor. Did you fix it?"
      },
      "instruction": "Five score years ago, a great American, in whose....",
      "difficulty": 1,
      "active": true,
      "blurb": "This is the fifth test challenge",
      "help": "Four score and seven years ago our fathers..."
    }

***
### Get Challenge Statistics

`GET /api/challenge/<slug>/stats` 

Statistics about a challenge identified by `slug`

#### Example Response

    {
      "available": 99,
      "total": 100
    }

***
### Get Challenge Polygon

`GET /api/challenge/<slug>/polygon` 

Get the polygon for the challenge identified by `slug`. The polygon identifies the spatial extent of the challenge. Returns the entire world unless the challenge provider supplied a different extent.

#### Example Response

    {
      "type": "Polygon",
      "coordinates": [
        [
          [
            -87.0,
             20.0
          ],
           [
            -87.0,
             21.0
          ],
           [
            -88.0,
             21.0
          ],
           [
            -88.0,
             20.0
          ],
           [
            -87.0,
             20.0
          ]
        ]
      ]
    }


***
### Get a random task for a challenge

`GET /api/challenge/<slug>/task`

Return a (random) task and its basic information for the challenge identified by `slug`

Parameters (all are optional):

* `near=lon|lat` Get challenges within a certain buffer (defined as
  `NEARBUFFER` in `maproulette.cfg`) of the point `lon|lat`). Note
  that all 'distances' are in degrees

* `assign={0|1}` To assign the task to a user or not. Defaults to 1
  (True)

#### Example Response

    {
      "text": "never forget that can be have devotion shall portion the of that which It as",
      "id": "23d3c477-4918-47f3-b298-bea84ce55844",
      "location": "-87.1990711924|20.2659097328"
    }


***
### Get basic information for a specific task

`GET /api/challenge/<slug>/task/<task_identifier>` 

Get a task and its detailed information identified by `task_identifier` for the challenge
identified by `slug`

#### Example Response

    {
      "text": "never forget that can be have devotion shall portion the of that which It as",
      "id": "23d3c477-4918-47f3-b298-bea84ce55844",
      "location": "-87.1990711924|20.2659097328"
    }

***
### Update a task

`POST /api/challenge/<slug>/task/<task_identifier>` 

Update the task identified by `task_id` for the challenge identified by `slug`.

### Example

    {
     'identifier': 123456,
     }

***
### Get the geometries for a task

`GET /api/challenge/<slug>/task/<task_identifier>/geometries` 

Get the geometries and their properties involved with the task identified by `task_identifier` for the challenge identified by `slug`. 

#### Example Response

    {
      "type": "FeatureCollection",
      "features": [
        {
          "geometry": {
            "type": "Point",
            "coordinates": [
              -87.199071192396,
              20.26590973278159
            ]
          },
          "type": "Feature",
          "id": null,
          "properties": {
            "selected": true,
            "osmid": 326623386
          }
        },
        {
          "geometry": {
            "type": "LineString",
            "coordinates": [
              [
                -87.199071192396,
                20.26590973278159
              ],
              [
                -87.19496891502735,
                20.272784574293198
              ]
            ]
          },
          "type": "Feature",
          "id": null,
          "properties": {
            "selected": true,
            "osmid": 761469003
          }
        }
      ]
    }

## Challenge Administration API

This API is used by Challenge providers to update their challenges and their task queue.

***
### Bulk List Task Statuses 

`GET /api/admin/challenge/<slug>/tasks` 

Gets the current status for all Tasks in the Challenge identified by `slug`

Common statuses are:
* **created** - The task is created. This is set by default when a new task is created, no need to set it explicitly. _This status can only be set from within MapRoulette_
* **fixed** - The task has been fixed by a MapRoulette user. _This status can only be set from within MapRoulette_
* **falsepositive** - The task has been marked as a false positive by a MapRoulette user. _This status can only be set from within MapRoulette_
* **skipped** - The task has been skipped (looked at, but not fixed) by a MapRoulette user. _This status can only be set from within MapRoulette_
* **deleted** - The task is deleted because the problem disappeared outside of MapRoulette. 

#### Example Response

    [
      {
         "status":"created",
         "identifier":"fc295c3e-c717-4f3f-9bed-478f3ca91822"
      },
      {
         "status":"created",
         "identifier":"abd15516-3067-48e0-b250-aedbbd864a84"
      },
      {
         "status":"created",
         "identifier":"a1fe42a1-4d34-4577-a163-3f44e6041087"
      },
      {
         "status":"created",
         "identifier":"e8e9615d-7e28-4241-bab0-4383beca423e"
      }
    ]


*** 
### Create or update challenge

`PUT /api/admin/challenge/<slug>`

Creates or updates challenge.

#### Payload

Here is an example:

    {
      "title": "Repair Motorways",
      "description": "Repair all motorways",
      "blurb": "For this challenge, the idea is to repair all motorways",
      "help": "Repair the motorway where it is broken as indicated on the map",
      "instruction": "Look at the map for broken pieces of way. Go into you editor and repair them as needed",
      "active": true,
      "difficulty": 2
    }

It is usually a bad idea to make a challenge active upon creating it, because it will not yet have any tasks. A typical challenge creation cycle would be:

1. Post the challenge creation, omitting `"active": true`
2. Post some tasks to the challenge
3. Post an update to the challenge, setting `active` to `true`. 

If you update, supply only the properties you want to change. For example, if you want to deactivate a challenge, do:

    {
      "active": false
    }


#### Properties

* **title** - the Challenge title in plain text _required_
* **geometry** - the task geometry (NOT YET IMPLEMENTED) _optional_
* **description** - longer challenge description in plain text _optional_
* **blurb** - a short blurb about this challenge in plain text _optional_
* **help** - a brief help text in plain text _optional_
* **instruction** - longer challenge instruction, can be HTML _optional_
* **active** - Is the challenge active or not? (true or false, defaults to false on creation) _optional_
* **difficulty** - Difficulty level (1: easy, 2: normal, 3: expert) _optional_

***
### Create or update a task 

`PUT /api/admin/challenge/<slug>/task/<task_identifier>` 

Updates the properties of a single task, or creates it if it does not exist

#### Payload

The payload for this endpoint is a JSON representation of the new or updated task with its (updated) properties.

The  properties that can be set on a task are: 

* **geometries** - the task geometries as GeoJSON. If the task geometries represent OSM objects, the OSM id should be in the geometry's `osmid` property.
* **instruction** - The instruction text that is displayed when the task is loaded. Usually, this is set at Challenge level, but it can be overridden for individual tasks. 
* **status** - The task status.


For an **existing task**, there are no required properties, so in theory you could supply {} and the task would just be touched.

For a **new task**, task geometries must be supplied, the rest is optional. The task geometries consist of the geometry itself, and optionally the OpenStreetMap ID of the object, if it corresponds to an OSM object. The geometry must be supplied as a nested GeoJSON serialization.

If you want to update a large number of tasks at once, please consider using the bulk task upload endpoint (see below).

#### Examples

This would be a typical payload for a new task being created, including a custom instruction:

    { 
      "instruction" : "This is a hard task!",
      "geometries" : {
        "type": "FeatureCollection",
        "features": [
          { "type": "Feature",
            "geometry": 
            { "type": "Point", 
              "coordinates": [-41.4710170873565, 31.235521774136]
            },
            "properties": {"osmid": 12345}
          },
          { "type": "Feature",
            "geometry": 
            { "type": "LineString", 
              "coordinates": [[-88.72199, 30.39396], [-88.72135, 30.39395], [-88.72125, 30.3939]]
            },
            "properties": {"osmid": 23456}
          }
        ]
      }
    }

This would be the payload for closing a task because the problem no longer exists:

    { 
      "status" : "deleted"
    }

***
### Update multiple tasks at once 

`PUT /api/admin/challenge/<slug>/tasks` 

Updates the properties of one or more tasks, or creates them if they do not exist.

#### Payload

The payload is an array of JSON objects. Each JSON object represents a task that you want to upload. The JSON object is comprised of three keys: 'geometries', 'identifier', and 'instruction'. 

The 'geometries' key contains a [GeoJSON Feature Collection](http://geojson.org/geojson-spec.html#examples) object that is comprised of various geometries (points, linestrings, polygons). Each geometry of the GeoJSON Feature Collection contains properties that are associated with the specific task. The 'identifier' key contains a unique string that MapRoulette can use to identify the uploaded task. The 'instruction' key contains the instruction you want included with your uploaded task. 

Below is an example of a JSON payload that is acceptable by MapRoulette

#### Example

    [
        {
            "geometries": {
                "features": [
                    {
                        "geometry": {
                            "coordinates": [
                                [
                                    -82.46102,
                                    27.94211
                                ],
                                [
                                    -82.46191,
                                    27.94032
                                ],
                                [
                                    -82.46102,
                                    27.94173
                                ],
                                [
                                    -82.46102,
                                    27.94164
                                ]
                            ],
                            "type": "LineString"
                        },
                        "id": null,
                        "properties": {
                            "osmid": 10982458
                        },
                        "type": "Feature"
                    },
                    {
                        "geometry": {
                            "coordinates": [
                                -82.461465,
                                27.941024
                            ],
                            "type": "Point"
                        },
                        "id": null,
                        "properties": {},
                        "type": "Feature"
                    }
                ],
                "type": "FeatureCollection"
            },
            "identifier": "-245422134830019020515072624911431000923134125997",
            "instruction": "1. [Zorro first = 5.4 degrees, second = 29.1 degrees]: 109824580003:109824580004:109824580005 (10982458,10982458,10982458)"
        },
        {
            "geometries": {
                "features": [
                    {
                        "geometry": {
                            "coordinates": [
                                [
                                    -82.15821,
                                    36.59216
                                ],
                                [
                                    -82.15896,
                                    36.59273
                                ],
                                [
                                    -82.15876,
                                    36.59271
                                ],
                                [
                                    -82.15911,
                                    36.59294
                                ]
                            ],
                            "type": "LineString"
                        },
                        "id": null,
                        "properties": {
                            "osmid": 19628476
                        },
                        "type": "Feature"
                    },
                    {
                        "geometry": {
                            "coordinates": [
                                -82.15886,
                                36.59272
                            ],
                            "type": "Point"
                        },
                        "id": null,
                        "properties": {},
                        "type": "Feature"
                    }
                ],
                "type": "FeatureCollection"
            },
            "identifier": "-417552606960620657971358843856641634245254110348",
            "instruction": "2. [Zorro first = 36.3 degrees, second = 32.2 degrees]: 196284740002:196111360001:196284760001 (19628474,19611136,19628476)"
        }
    ]