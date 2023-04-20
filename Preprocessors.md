# Preprocessors
Preprocessors are functions applied to data before it is passed to the frontend and Influx, effectively creating new fields within the dashboard. Preprocessors are created in [`electron/Preprocessors.js`](https://github.com/Space-Enterprise-at-Berkeley/ground/blob/v2/electron/Preprocessors.js) and registered for specific fields in the config.

The following preprocessors are currently available:


## Linear
`"linear"`
Linearly transforms data using a simple y=mx+b.
```ts
0. (number) // The slope of the transform (m)
1. (number) // The offset of the transform (b)
```


## Rate of Change
`"roc"`
Calculates the rate of change of data by averaging the rates of change of the last 10 samples.
```ts
// No arguments
```