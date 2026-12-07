# BLE FTMS bridge

A Windows-based API for communicating with and controlling indoor cycling trainers over Bluetooth Low Energy (BLE).

The application uses the Fitness Machine Service (FTMS) standard to communicate with compatible indoor cycling trainers. It exposes this functionality through a local HTTP API, allowing external applications to retrieve training data, configure the trainer and send control commands.

## Requirements

- Windows 10 (version 2004 / build 19041) or later.

- .NET 8 SDK.

- Bluetooth Low Energy support.

- An indoor cycling trainer supporting the Fitness Machine Service (FTMS).


## Endpoints

The application exposes trainer functionality through HTTP endpoints. Requests and responses use JSON where applicable.
POST and PUT endpoints will contain a body in this format:
```json
{
  "success": true
}
```

The following endpoints are currently implemented:

### GET /devices

Returns a list of compatible devices recently discovered through Bluetooth Low Energy (BLE) advertisements.

Example response:

```json
[
  {
    "localName": "device1",
    "address": 111111111111111,
    "lastAdvertisementTime": "lastDateTime"
  }
]
```


### POST /connect

Connects to the device with the specified Bluetooth address.

Expected request body format:

```json
{
  "address": 111111111111111
}
```


### GET /trainer_capabilities

Shows which features are supported by the trainer.

Example response:

```json
{
  "SupportsAverageSpeed":false,
  "SupportsCadence":true,
  "SupportsDistance":true,
  "SupportsInclination":false,
  "SupportsResistanceLevel":true,
  "SupportsEnergy":false,
  "SupportsHeartRate":false,
  "SupportsMetabolicEquivalent":false,
  "SupportsElapsedTime":true,
  "SupportsRemainingTime":false,
  "SupportsPower":true,
  "SupportsSpeedControl":false,
  "SupportsInclinationControl":false,
  "SupportsResistanceControl":true,
  "SupportsPowerControl":true,
  "SupportsHeartRateControl":false,
  "SupportsCadenceControl":false,
  "SupportsSimulation":true,
  "SupportsWheelCircumference":true,
  "SupportsSpinDown":true,
  "MinResistance":0,
  "MaxResistance":20,
  "ResistanceIncrement":0.1,
  "MinHeartRate":0,
  "MaxHeartRate":0,
  "HeartRateIncrement":0,
  "MinSpeedKph":0,
  "MaxSpeedKph":0,
  "SpeedIncrementKph":0,
  "MinInclination":0,
  "MaxInclination":0,
  "InclinationIncrement":0,
  "MinPowerWatts":0,
  "MaxPowerWatts":4000,
  "PowerIncrementWatts":1
}
```


### GET /trainer_state

Returns the current training data.
Fields representing features unsupported by the trainer will be 0. Check /trainer_capabilities to see which features are supported.

Example response:

```json
{
  "IsConnected": true,
  "SpeedKph": 0.0,
  "AverageSpeedKph": 0.0,
  "CadenceRpm": 0.0, 
  "AverageCadenceRpm": 0.0,
  "PowerWatts": 0,
  "AveragePowerWatts": 0,
  "DistanceKm": 0.0,
  "HeartRate": 0,
  "ResistanceLevel": 0.0,
  "TotalEnergyKcal": 0, 
  "MetabolicEquivalent": 0.0, 
  "ElapsedTimeSeconds": 0, 
  "RemainingTimeSeconds": 0
}
```


