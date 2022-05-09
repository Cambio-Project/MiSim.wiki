# Supported Fault Injections

# Chaos Monkey

## Json Type Names

- "chaosmonkey"
- "chaos_monkey"
- "monkey"

## Properties

| Property       | Description                             | Default             |
| -------------- | --------------------------------------- | ------------------- |
| `arrival_time` | Time, when the injection should happen. | `0 STU`             |
| `instances`    | The number of instances to be killed.   | `Integer.MAX_VALUE` |
| `target`       | Name of the target microservice.        | `null`              |

# Delay Injection

Delays the receive operation of the affected endpoints.

## Json Type Names

- "delay"
- "delay_injection"

## Properties

| Property       | Description                                    | Default |
| -------------- | ---------------------------------------------- | ------- |
| `arrival_time` | Time, when the injection should happen.        | `0 STU` |
| `duration`     | Duration for which the delay should be active. | `0`*    |
| `delay`        | Distribution of the injected delay.            | `null`  |
| `target`       | Name of the target microservice.               | `null`  |
| `operationSrc` | Name of an inbound operation to be delayed.    | `null`  |
| `operationTrg` | Name of an outgoing operation to be delayed.   | `null`  |

\* A duration of 0 or smaller will result in an infinite delay.

# Examples

```json
//InExperiment Description
{
    ...
    "monkey1": { //a chaos monkey named "monkey1"
        "type": "monkey",
        "config": {
            "arrivalTime": 10,
            "target": "service1",
            "instances": 5
        }
    },
    "delays": [ //a group of injections (with a single element in this case)
        { //describe am anonymous delay injection event
            "type": "delay",
            "config": {
                "arrivalTime": 26.4387,
                "delay": "2.6+-1.1",
                "target": "service2"
            }
        }
    ]
    ...
}
```
