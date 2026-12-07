# BLE FTMS bridge

A Windows-based API for communicating with and controlling indoor cycling trainers over Bluetooth Low Energy (BLE).

The application uses the Fitness Machine Service (FTMS) standard to communicate with compatible indoor cycling trainers. It exposes this functionality through a local HTTP API, allowing external applications to retrieve training data, configure the trainer and send control commands.

## Requirements

- Windows 10 (version 2004 / build 19041) or later.

- .NET 8 SDK.

- Bluetooth Low Energy support.

- An indoor cycling trainer supporting the Fitness Machine Service (FTMS).


## Endpoints

The application exposes trainer functionality through HTTP endpoints. Requests and responses use JSON where applicable. JSON field names in requests are not case-sensitive.
POST and PUT requests return a JSON response containing a success field indicating whether the operation was successful.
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
Fields corresponding to unsupported features will return 0. Refer to /trainer_capabilities to determine which features are supported by the connected trainer.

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


### GET /trainer_status

Returns the trainer's current operating state and spin-down status.

Example response:

```json
{
  "IsRunning":null,
  "IsPaused":null,
  "SpinDownStatus":"NotStarted",
  "SpinDownTargetSpeedLowKph":null,
  "SpinDownTargetSpeedHighKph":null,
  "SpinDownResult":null
}
```


### GET /trainer_configuration

Returns the trainer's current configuration and target settings.

Target modes: speed, incline, resistance, power, simulation are mutually exclusive, meaning only one can be targeted at once. The old targets reset and the mode is automatically switched when a new target is set.

Example response:

```json
{
  "ControlMode":"Resistance",
  "TargetSpeedKph":null,
  "TargetInclination":null,
  "TargetResistance":5,
  "TargetPowerWatts":null,
  "TargetHeartRate":null,
  "TargetCadenceRpm":null,
  "WindSpeed":null,
  "Grade":null,
  "RollingResistanceCoefficient":null,
  "WindResistanceCoefficient":null,
  "WheelCircumferenceMm":null
}
```


### PUT /set_target_speed

Sets the trainer's target speed. Refer to /trainer_capabilities to determine range and resolution.

Unit: Km/h

Expected request body format:

```json
{
  "speed": 20.0
}
```


### PUT /set_target_incline

Sets the trainer's target incline. Refer to /trainer_capabilities to determine range and resolution.

Unit: %

Expected request body format:

```json
{
  "incline": 5.0
}
```


### PUT /set_target_resistance

Sets the trainer's target resistance. Refer to /trainer_capabilities to determine range and resolution.

Unit: none

Expected request body format:

```json
{
  "resistance": 10.0
}
```


### PUT /set_target_power

Sets the trainer's target power. Refer to /trainer_capabilities to determine range and resolution.

Unit: W

Expected request body format:

```json
{
  "power": 100
}
```


### PUT /set_target_cadence

Sets the trainer's target cadence.

Unit: rpm

Expected request body format:

```json
{
  "cadence": 80.0
}
```


### PUT /set_target_heartrate

Sets the trainer's target heart rate. Refer to /trainer_capabilities to determine range and resolution.

Unit: bpm

Expected request body format:

```json
{
  "heartrate": 140
}
```


### PUT /set_simulation_parameters

Sets the trainer's target simulation parameters. 

Units: <br>
- Wind speed: m/s, negative means headwind, positive means tailwind <br>
- Grade: % <br>
- RRC: none <br>
- WRC: none

Expected request body format:

```json
{
  "windspeed": -5.0,
  "grade": 3.0,
  "RollingResistanceCoefficient": 0.004,
  "WindResistanceCoefficient": 0.5
}
```


### PUT /set_wheel_circumference

Sets the trainer's target wheel circumference. 

Unit: mm

Expected request body format:

```json
{
  "WheelCircumference": 2100.0
}
```


### POST /shutdown

Shuts down the API application.


