# Cache Data

ameters\*\*



The server-side module acts as a bridge between FiveM's base events and ps\_lib client events, ensuring proper event flow and security.

#### baseevents:enteringVehicle

Server receives this event from FiveM and forwards to client as `ps_lib:enteringVehicle`.

**Parameters:**

* `vehicle` (entity): Vehicle entity handle
* `seat` (number): Seat index being entered
* `model` (string): Vehicle model name
* `netId` (number): Network entity ID

#### baseevents:enteredVehicle

Server receives this event from FiveM and forwards to client as `ps_lib:enteredVehicle`.

**Parameters:**

* `vehicle` (entity): Vehicle entity handle
* `seat` (number): Seat index entered
* `model` (string): Vehicle model name
* `netId` (number): Network entity ID

#### baseevents:leftVehicle

Server receives this event from FiveM and forwards to client as `ps_lib:leftVehicle`.

**Parameters:**

* `vehicle` (entity): Vehicle entity handle that was exited
* `seat` (number): Seat index that was occupied
* `model` (string): Vehicle model name
* `netId` (number): Network entity ID

#### baseevents:enteringAborted

Server receives this event from FiveM and forwards to client as `ps_lib:enteringAborted`.

**No parameters**

#### baseevents:onPlayerDied

Server receives this event from FiveM and forwards to client as `ps_lib:onPlayerDied`.

**Parameters:**

* `killedBy` (entity): Entity that killed the player
* `pos` (vector3): Death position coordinates

#### txAdmin:events:healedPlayer

Server receives this event from txAdmin and forwards to specific client as `ps_lib:healedPlayer`.

**Parameters:**

* `eventData` (table): Contains player ID and heal information
