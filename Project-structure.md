## Directories
* `data/` This will be included in a different repo
  * `graphics/` All png graphics.
* `src/` All non-unittest source
  * `game/` Actual game logic. Mostly things that happen on the server.
  * `network/` Networking code
    * `server/` The server
    * `protocol/` The messages that can be send over the network.
  * `types/` Any structs of things represented in game.
  * `utils/` Utility functions like loggers, 
  * `window/` The game window
    * `gui/` Menu's, etc.
    * `renderer/` The thing that renders everything.
* `test/` The unit tests. This follows the same directory structure as the `src/` part.

## Build system
* We use GNU make
* It must compile under linux.
* All file names are lower case.