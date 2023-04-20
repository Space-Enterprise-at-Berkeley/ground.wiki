# File Structure
This is an incomplete list of all of the files in the dashboard as well as their general purpose. There is also plenty of unused code, which this page will not mention. If a file is not listed here, it is most likely unused in the current version of dashboard and will likely be removed in the future, or just not something ever worth touching.

`ground`
* `config` - Contains config files
* `electron` - Contains files for receiving, processing, and sending packets
  * `Boards` - Contains definitions for each board type
  * `App.js` - Networking and processing packets
  * `InfluxDB.js` - Interfacing with Influx
  * `Interpolation.js` - Parsers for parsing values out of packets
  * `Packet.js` - A constructor for outgoing packets
  * `Preprocessors.js` - [Preprocessor](https://github.com/Space-Enterprise-at-Berkeley/ground/wiki/Preprocessors) definitions
  * `UdpPort.js` - Sending and receiving packets
  * `configParser.js` - Parse the config files to generate a complete config
  * `main.js` - Manages Electron windows
* `telemetry` - Contains the React site that is the dashboard
  * `public/static/3d-models/LAD4.gltf` - 3D model of a rocket used for orientation displays
  * `src` - Contains source code...
    * 