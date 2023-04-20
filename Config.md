# Config
The dashboard is configured through config files. The config is written in [JSONC](https://www.npmjs.com/package/jsonc), a superset of JSON with additional features such as comments, extended with a custom syntax for importing other files. Other than the main config, which should import other configs, configs should be in the `config` folder to maintain modularity. Any changes to the config require the dashboard to be restarted since the React rerenderer will not detect them.



# Style
For style consistency, use tabs for indentation.



# Syntax
JSONC syntax is documented [elsewhere](https://www.npmjs.com/package/jsonc), and will not be covered here. However, the config files have some custom syntax features:


## Imports
Any value can be replaced by a string of the format `"$filename.jsonc"`, and that string will be replaced by the contents of the config file `config/filename.jsonc` when read by the dashboard. For example, if you have the following files:

```jsonc
// config.jsonc (root config, though you can import in any config file)
{
	"other": "$otherfile.jsonc"
}
```

```jsonc
// config/otherfile.jsonc (note that it must be in the config folder)
{
	"value": 1
}
```

Using `config.jsonc` as the root config file will result in the following compiled config:

```jsonc
{
	"other": {
		"value": 1
	}
}
```



# Format
This section will detail the format of the config using types. JSONC itself has several primitive types (`object`, `array`, `string`, `number`, `boolean`, and `null`, but this documentation will expand on that with more types. These additional types are simply primitives, usually objects, just with additional restrictions such as a set list of properties.


## Root
`object` The root of the config.

```ts
- boards ({string: Board}) // The boards that the dashboard listens for
- influxMap ({Field: string}) // Which fields should be mapped to a different name when sent to Influx
- windows ({string: Window}) // The displays available for this dashboard
- preprocessors ({Field: Preprocessor[]}) // The preprocessor registry
- burnTume (number) // Burn/flow time in ms
- mode (number) // System mode. 0 = launch, 1 = hotfire, 2 = coldflow, 3 = gasflow
- controller (string) // ID of the board used as the ground controller to handle launch and abort processes
```


## Field
`string` A field of a packet sent by a board.

Fields are in the format `"board.value"`, where `board` is a board ID and `value` is the value being listened for. For example, `"lc.lcValue1"` would listen for the value `lcValue1` (load cell channel 1) sent by the board `lc` (presumably a load cell board). Alternately, they can be in the format `"board.value@suffix"`, where `suffix` is the suffix of a preprocessor applied to the data. The preprocessor must also be registered for that field in the config.


## Color
`array` An array of three numbers that represent the RGB value of a color.
```ts
0. (number) // The red value (0-255)
1. (number) // The green value (0-255)
2. (number) // The blue value (0-255)
```


## Board
`object` The definition for a board. This refers to a specific instance of a board, not a board type.
```ts
- type (string) // The board type, used to determine its packet mapping. Current supported types are "ac", "tc", "lc", "pt", "ereg", and "flightV4"
- address (string) // The IP address of the board
```


## Preprocessor
`object` A preprocessor definition used to process data before displaying it.
```ts
- suffix (string) // The suffix to be applied to the field to create the name for the processed version of the field
- func (string) // The preprocessor to be applied. See the preprocessors page for a list of available preprocessors
- args (any[]) // The arguments for the preprocessor function
```


## Window
`object` A window of the dashboard.
```ts
- name (string) // The window's display name
- layout (string) // The window's layout. The current options are listed below
// Additional fields determined by the layout (see below)
```

### 9 Grid
`"9-grid"` A 3x3 grid of displays.
```
- slots (Display[]) // The displays shown on this window
```


## Display
`object` A rectangle in which data is displayed.
```ts
- type (string) // The display type. The current options are listed below
// Additional fields determined by the type (see below)
```

### Six Square
`"six-square"` A 3x2 grid of six numeric values.
```ts
- values (SixSquareValue[]) // The fields shown in the display
```
###### SixSquareValue
`object` A field shown in a Six Square
```ts
- field (string | null) // The field to display. If null, leave this space empty, and other fields are unnecessary
- name (string) // The display name
- units (string) // The units of the value
```

### Graph
`"six-square"` A graph of values over time.
```ts
- values (GraphValue[]) // The fields shown in the display
```
###### GraphValue
`object` A field shown in a Six Square
```ts
- field (string) // The field to display
- name (string) // The display name
- units (string) // The units of the value
- color (Color) // The color of the graph
```

### Four Button
`"four-button"` A 2x2 grid of four buttons. Note that some button types are too tall, so it may not be possible to fit all four buttons without overlap.
```ts
- buttons (Button[]) // The buttons in this display
```

### Logs
`"logs"` The event log
```ts
// No additional fields
```

### Launch
`"logs"` The launch and abort buttons
```ts
// No additional fields
```