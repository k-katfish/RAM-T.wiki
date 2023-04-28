# The Official RAM-T API Documentation

All API access is at `http(s)://server.com/api/` .

For example, to access location data, the url is `http://server.com/api/location` .

Important note: A location has a list of rooms. Rooms don't know what their location is. 

***

## Locations

The API for getting/setting/updating location data.

| What | URL | Type | Data Sent/Expected | Data Returned |
| --- | --- | --- | --- | --- |
| Get all available locations | /location | GET | | A JSON object of all locations as specified in the wiki. |
| Get a particular location | /location/{id} | GET | location id | A JSON object of the requested location. |
| Create a new location | /location | POST | A JSON object of a new location. | 200 |

## Room

The API for getting/setting/updating room data.

| What | URL | Type | Data Sent/Expected | Data Returned |
| --- | --- | --- | --- | --- |
| Get every single available room | /room | GET | | A JSON Object of all rooms. |
| Get a particular room | /room/{id} | GET | room id | A JSON object of the requested room. |
| Create a new room | /room | POST | A JSON Object of a new room | 200 |

## room & location

ignore this section - nvm

| What | URL | Type | Data Sent/Expected | Data Returned |
| --- | --- | --- | --- | --- |
| REM - nope Get all rooms at a particular location | ~~/location/{id}/room~~ | GET | A JSON Object of all rooms at location {id} |
| REM - nope Get a particular room at a particular location | ~~/location/{id}/room/{id}~~ | GET | A JSON Object of the requested room at the requested location |

## Reservations

oh... someday...