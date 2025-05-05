# Development Documentation

## Add support for a New Entity

New Entity are added by adding an Entity description in `entity_descriptions/[device type].py`. [See the HA documentation for more details](https://developers.home-assistant.io/docs/core/entity?_highlight=description#entity-description).
This Integration implements subclasses of the [HA Entity](https://developers.home-assistant.io/docs/core/entity). The Entity description dataclass is extended for some Entity types. For other fields (device_class, entity_category, ...) see the corresponding page in the HA documentation. The Entity types are described below.

### Base Entity

Base Entity for all other entities

Required description fields:

* key: Used to generate the unique ID of the entity and to reference the translation
* entity: The name of the HC entity, e.g. "BSH.Common.Status.DoorState"

Extra description fields:

* extra_attributes: List of dictionaries containing a mapping of "name" and "HC entity name" to add as extra state attribute. e.g.

```python
extra_attributes=[
  {
    "name": "Is Estimated",
    "entity": "BSH.Common.Option.RemainingProgramTimeIsEstimated",
  }
],
```

### Binary Sensor

Standard HA Binary Sensor.

Extra description fields:

* value_on: set of Values for which the sensor should be on, e.g. `{"Open", "Ajar"}`
* value_off: set of Values for which the sensor should be off, e.g. `{"Closed", "Locked"}`

### Number Entity

Standard HA Number Entity.
No extra options.

### Select Entity

Standard HA Select Entity.

Extra description fields:

* has_state_translation: Set to True is state translation are available

### Sensor Entity

Standard HA Sensor Entity.

Extra description fields:

* has_state_translation: Set to True is state translation are available

### Event Sensor

Sensor to turn multiple HC events into single Sensor. The entities are evaluated form the top, until an Event is set. The Sensors Value is the corresponding entry in 'options'. When no Event is set, the last option is used.

Required description fields:

* entities: list of Event entities
* options: list of values, must be one more the 'entities'

### Switch Entity

Extra description fields:

* value_mapping: Mapping for non Bolen values e.g. `("On", "Off")`

## Development Options

This Integration has some Development Options to be used in conjunction with the [HomeConnect Websocket Simulator](https://github.com/chris-mc1/homeconnect_ws_sim/). These Options can be set in the configuration.yaml.

```yaml
homeconnect_ws:
  # Allow creating new config entries from a Diagnostic dump
  setup_from_dump_enabled: True

  # Override the host in the config flow.
  override_host: "192.168.0.10"

  # Override the Encryptions Key in the config flow. The Encryptions Mode will also be set to "TLS".
  # To be used with the "--psk" CLI arg of the Simulator
  override_psk: "PSK_KEY" 
```
