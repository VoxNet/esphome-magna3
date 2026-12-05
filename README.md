# Grundfos MAGNA3 telemetry for ESPHome

This fork packages the community MAGNA3 Model E component so ESPHome can fetch it directly from Git. The component provides estimated flow (m³/h), head (m), speed (RPM), electrical power (W), and water temperature (°C).

## Install from Git and compile without a pump

Add these blocks to an existing ESP32 ESPHome configuration. Keep the existing Wi-Fi, API, OTA, and BLE tracker configuration; add esp32_ble_tracker if it is not already present.

The example pins the layout-only revision and disables both automatic connection and polling. It includes all five sensors for a build and memory check without a real pump address.

~~~yaml
external_components:
  - source:
      type: git
      url: https://github.com/VoxNet/esphome-magna3
      ref: c0455b9dcd1398fca9090b84c8d45a130b3d9fa3
    components: [magna3]
    refresh: never

ble_client:
  - mac_address: "00:00:00:00:00:00"
    id: pump1
    auto_connect: false

sensor:
  - platform: magna3
    ble_client_id: pump1
    update_interval: never
    flow:
      name: "Pump Estimated Flow"
    head:
      name: "Pump Head"
    speed:
      name: "Pump RPM"
    power:
      name: "Pump Electrical Power"
    temperature:
      name: "Pump Water Temperature"
~~~

The source files live under components/magna3/. ESPHome downloads them during validation; no copying into the ESPHome container is required. If a sensor or ble_client list already exists, merge the entries into that list.

## Connect to a pump

Identify and confirm the pump's Bluetooth MAC address with the ESP32 within BLE range. Replace the dummy address, set auto_connect to true, and change update_interval to 15s. Press Bluetooth Connect on the pump while the ESP32 attempts to connect. Close any app that is already using the pump's Bluetooth connection.

The component currently polls telemetry. Pump-setting controls are not implemented by this fork.

## Build verification

The layout-only revision above validated and compiled with ESPHome 2026.11.2, ESP-IDF 5.5.6, and the original ESP32 target, with all five sensors configured and connection and polling disabled. This verifies the build, not pump pairing, measurement accuracy, or memory use during a live pump connection.

## Origin, licence, and changes

Based on [NerdyProjects/esphome-magna3](https://github.com/NerdyProjects/esphome-magna3), upstream revision 4e6c98224c089b7acade2ec1b131985ef693e41a. The upstream GPLv3 LICENSE and source notices are retained.

VoxNet changes, 2026-12-05: moved the four component source files into components/magna3/ without changing their contents; added Git-loading instructions and the disabled-client build example in this README.

## Original upstream README

The original notes below are retained for attribution and context. Their local-file installation example predates this fork's Git layout; use the configuration above for this fork.

---

## Grundfos Magna 3 E for esphome

This plugin has been AI-generated from the alpha3 source code, a bluetooth HCI dump from the Grundfos Go App as well as the GENIBus register description found in the APK of the Grundfos Go App.

Use it in esphome like this:

* put this repository for example as `magna3` into your custom components folder
* add the following template to your esphome config and adjust it accordingly

```
esp32_ble_tracker:
  
external_components:
 - source:
     type: local
     path: .
   components: [magna3]

ble_client:
  - mac_address: <pump1_mac>
    id: pump1
  - mac_address: <pump2_mac>
    id: pump2

sensor:
  - platform: magna3
    ble_client_id: pump1
    flow:
      name: "Pump 1 Flow"
    head:
      name: "Pump 1 Head"
    speed:
      name: "Pump 1 Speed"
    power:
      name: "Pump 1 Power"
    temperature:
      name: "Radiator Pump Temperature"
  - platform: magna3
    ble_client_id: pump2
    flow:
      name: "Pump 2 Flow"
    head:
      name: "Pump 2 Head"
    speed:
      name: "Pump 2 Speed"
    power:
      name: "Pump 2 Power"
    temperature:
      name: "Pump 2 Temperature"
```

You have to press the pair button on the pump in the right moment - just press it often until it works.

I was too lazy to make this into a generic plugin. With the register description from the grundfos go app, it should be quite possible to write a generic component which could also be used for configuration.

Still, I provide no warranty that this doesn't destroy your pump - use at your own risk!
