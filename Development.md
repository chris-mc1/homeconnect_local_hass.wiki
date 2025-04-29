## Development Options
The Integration has some Development Options to be used in conjution with the [HomeConnect Websocket Simulator](https://github.com/chris-mc1/homeconnect_ws_sim/). This Options can be set in the configuration.yaml. 

```yaml
homeconnect_ws:
  # Allow creating new config entrys from a Diagnostic dump
  setup_from_dump_enabled: True

  # Override the host in the config flow.
  override_host: "192.168.0.10"

  # Override the Encryptions Key in the config flow. The Encryptions Mode will also be set to "TLS".
  # To be used with the "--psk" CLI arg of the Simulator
  override_psk: "PSK_KEY" 
```