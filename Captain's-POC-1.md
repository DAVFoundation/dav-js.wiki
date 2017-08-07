## General Requirements

* Able to answer authenticated requests for data with various levels (e.g. authenticated requests from Mission Control will have access to drone details and current details, but only requests from Drone Web UI can include the list of wallets or add wallets.)

* Can be launched in different environments, each might communicate with a different Mission Control endpoint.
In a simulation environment, all communication with Drone and some of the properties are simulated as detailed below.

* Able to calculate estimated times to fly between two sets of coordinates (taking flight, take-off, and landing times into consideration)

## Properties

The Captain keeps track of the following parameters:

1. Current state:
  1. Coordinates
  2. Heading
  3. Height
  4. Battery level
  5. If in movement, origin coordinates and target coordinates (tracks movements within missions and without)
  6. Mission status: available for missions, unavailable for missions, heading to pickup, landing at pickup, awaiting loading at pickup, taking off, flying to drop-off, landing at drop-off, awaiting unloading at drop-off, taking off from drop-off
2. Current mission details (mission ID, DAV UID of client, origin coordinates, target coordinates)
3. History of missions.
3. Wallets
4. Drone details
  1. Model
  2. Range
  3. ID
  4. Nickname (**optional**)
  5. Photo (**optional**)

## Interacts with Web UI for Drone Owners

1. Responds to requests from web UI for information:
  1. Current state
  2. Current mission details
  3. Wallet details
2. Responds to request from web UI to register/deregister itself with Mission Control (register == mark itself available for missions)

## Interacts with Mission Control

1. Able to register/deregister itself with Mission Control
2. Responds to requests from Mission Control for information (only if registered):
  1. Current mission details (origin coordinates, target coordinates)
  2. Current state
  3. Drone details
3. Reports current state to Mission control every 60 seconds, or every 1 second if in the middle of a mission.
4. Receives mission requests from Mission Control. A request includes: mission ID, pickup coords, delivery coordinates, and DAV UID of client.
5. Decides whether to respond to mission requests with a bid. A bid response contains: mission ID, estimated time to pickup, estimated delivery time, and price.
6. Receives mission confirmation from Mission Control (if won bidding). Includes: mission ID, pickup coordinates, delivery coordinates, and DAV UID of client. In response will start executing a mission.

## Executes Missions

1. From now until the end of the mission:
  1. Ask drone to record a photo every 10 seconds. Sends that photo back to Mission Control.
  2. Report current details to mission control every 1 second.
2. Instructs drone to fly to pick up location and land.
3. Once landed report status to mission control.
4. Receive confirmation that loading is complete from mission control.
5. Instructs drone to take off, fly to the drop-off location, and land.
6. Once landed report status to mission control.
7. Receive confirmation that unloading is complete from mission control.

> During any take-off and landing, take a video. While on the ground take photos at increased frequency.


## Interacts with Drone

TBD. Meanwhile, Captain will interact with Drone Mock.

## Simulation Environment

When launched in a simulation environment The Captain accepts a number of parameters (maybe as environment variables?):

* Starting position defined as one of the following (**required**):
  * Starting coordinates
  * Starting coordinates + area dimensions. Coordinates will be chosen in random in a square area around starting coordinates (e.g. if dimensions are 1000m a location will be chosen between 500m west and north of coordinates and 500m east and south of coordinates).
* Starting height (**optional**)

  If not given there's an 80% chance it will be at ground level (see: [Google Maps Elevation API
](https://developers.google.com/maps/documentation/elevation/start) for figuring out how high that is). If it isn't, it will be at a random height between 50-150 meters above ground level, and some random coordinates between 100m and 500m away are chosen as its target coordinates (this will ensure that when launching the simulation, not all drones are just sitting idle on the ground).
* Starting battery status (**optional**. Defaults to random value between 100%-85%)
* Drone details (**optional**. Defaults to random details generate by random drone generator)

### Random drone generator

This is used to generate a new drone in a simulation environment.

Returns:

* Drone UID (random UID)
* Drone manufacturer [DJV, Parakeet, Gruff, Unique, FlyHawk]
* Drone model [CargoMate, Postman, ShipIt, Air Ship]
* Speed in meters per minute (integer between 100 and 1000)
* Battery usage in percent per minute of flight (float between 0.4 and 4)

### Drone Mock

The Captain in a simulation environment does not communicate with a real drone's API but with a mock object.

Mock drone keeps track of things like battery usage (changes it over time according to its battery usage setting), coordinates, movement over time according to the mission and its speed.

## Notes

* Any numbers given above should be configurable (e.g. the chance for a drone to be in the air when launched in simulation mode)