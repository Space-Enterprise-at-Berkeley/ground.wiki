# User Guide
This page details how to setup and use the dashboard. This is, of course, important for developers as well, but this page is meant for anyone who needs to use the dashboard, not just those working on it.


## Setup
Note: if you are using an M1 Mac, some of these instructions are slightly different. Reference the [README](https://github.com/Space-Enterprise-at-Berkeley/ground/blob/v2/README.md) for more detailed instructions.
1. Install [Node.js](https://nodejs.org/en/download/)
2. Clone this git repository. `git clone https://github.com/Space-Enterprise-at-Berkeley/ground.git`
3. Move into the `ground` directory. `cd ground`
4. Ensure you are on the `v2` branch. `git checkout v2`
5. Install dependencies. `npm i`
6. Move into the `ground/telemetry` directory. `cd telemetry`
7. Install React dependencies. `npm i`
8. Return to the `ground` directory. `cd`
9. Rebuild Electron libraries. `npx electron-rebuild`

You should now have a functional dashboard. If things went wrong, debug them.


## Running
1. Return to the `ground/telemetry` directory. `cd telemetry`
2. Start the React server. `npm run start`
3. Create a new terminal, and navigate to the `ground` directory. `cd ground`
4. Identify your desired port, config file, and windows. The port is typically 420 + the last two digits of your IP address. For example, IP 10.0.0.169 would use port 42069. By default, the config file is `config.jsonc`.
5. Start the dashboard. Leave `[...window IDs]` blank to open all configured windows. `npm run start [port] [config file] [...window IDs]`