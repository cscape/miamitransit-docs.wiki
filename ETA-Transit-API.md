ETASpot REST API Reference
==========================

All valid responses should return plain JSON. Ensure your code handles errors
properly in the case that another type of response is returned.

Basics
------

### API Endpoint

This varies depending on the serviced agency.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
http://trirailpublic.etaspot.net/service.php
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Authentication

A `token` parameter is sent containing an API key. For public transit data, use
the value `TESTING`. This parameter may sometimes be optional, but it’s
recommended to always add it.

### Calling Methods

Everything is sent as parameters to the endpoint. They are serialized into a
query string for GET requests.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
?service=get_vehicles&token=TESTING
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Services API
------------

Each method is called by setting the `service` parameter to the method name.

### get_vehicles

Returns a JSON object containing an array of all tracked vehicles, which may
also include vehicles not currently running.

#### Parameters

| **Name**           | **Required** | **Description**                                                                                                                                                           | **Example** |
|--------------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| includeETAData     | optional     | If set to `1`, a `minutesToNextStops` property will be added to each vehicle containing an array of trip update objects. Setting to `-1` does not return any trip updates | `-1`        |
| minutesToNextStops | optional     | If set to `1`, the `minutesToNextStops` property will have a sorted array                                                                                                 | `1`         |

#### Example Request

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
GET http://trirailpublic.etaspot.net/service.php?service=get_vehicles&includeETAData=1&orderedETAArray=1&token=TESTING
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Example Response

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
  "get_vehicles": [
    {
      "aID": "354676050503",
      "blockID": 0,
      "capacity": 100,
      "deadHead": "0",
      "direction": "South",
      "directionAbbr": "S.",
      "equipmentID": "503",
      "inService": 1,
      "lat": 25.9222,
      "lng": -80.21625,
      "load": 0,
      "minutesToNextStops": [
        {
          "blockID": 0,
          "direction": "South",
          "directionAbbr": "S.",
          "equipmentID": "503",
          "minutes": 1,
          "patternStopID": "32",
          "routeID": 1,
          "schedule": "01:20PM",
          "scheduleNumber": "P673",
          "status": "On Time",
          "statuscolor": "#39b139",
          "stopID": "14",
          "time": "01:19PM",
          "track": 1
        },
        {
          "blockID": 0,
          "direction": "South",
          "directionAbbr": "S.",
          "equipmentID": "503",
          "minutes": 31,
          "patternStopID": "36",
          "routeID": 1,
          "schedule": "01:50PM",
          "scheduleNumber": "P673",
          "status": "On Time",
          "statuscolor": "#39b139",
          "stopID": "18",
          "time": "01:49PM",
          "track": 2
        }
      ],
      "nextPatternStopID": 32,
      "nextStopETA": 800,
      "nextStopID": 14,
      "onSchedule": 0,
      "patternID": 1,
      "receiveTime": 1550945942000,
      "routeID": 1,
      "scheduleNumber": "P673",
      "trainID": 190,
      "tripID": "P673",
      "vehicleType": "Train"
    }
  ]
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### get_service_announcements

Returns a JSON object containing an array of service alerts.

#### Example Request

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
GET http://cgpublic.etaspot.net/service.php?service=get_service_announcements&token=TESTING
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#### Example Response

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
{
  "get_service_announcements": []
}
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
