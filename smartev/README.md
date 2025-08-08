## Smart EV Charging for Sigen EVAC

I've created this automation because the PV Surplus system built in to the Sigen is very unreliable.

I have a single-phase charger on my EV, on a three-phase supply with a three-phase EVAC. Unfortunately the EVAC currently (as of 8th August 2025) does not understand net metering and it will only put the supply for a single phase into the car.

I've been trying to work out how to get the full 32amp my car is capable of to solve this. At the moment I can get it to around 20-22amp, at which point the solar system reduces the amount exported and I start to import power.

Maybe Sigen will support OCCP in the future to negate the need for this automation.

Things I've discovered:

- trying to change the charge rate when the car is not plugged in causes the entire Modbus Stack to crash
- there is no way to change the charge mode (between PV Surplus and Fast charging). This can only be accomplished in the app
- there is no way to change the charge priority
- if the automation stops charging, you currently have to toggle the state back to on manually due to a [limitation in the list of "Off" states](https://github.com/TypQxQ/Sigenergy-Local-Modbus/issues/139)
- sometimes the EV does not increase its charge rate very quickly (if at all).


## Installation

### Create Helpers

Navigate to Settings -> Devices & Services -> Helpers and create the following helpers:

| Type | Name | Entity ID |
| --- | --- | --- |
| Toggle | Enable Smart EV Charging | `enable_smart_ev_charging` |
| Number | Smart EV Max Grid Draw | `smart_ev_max_grid_draw` |
| Number | Smart EV Minimum Amp | `smart_ev_minimum_amp` |

### Create Automation

1. Navigate to Settings -> Automations & Scenes
2. Create a new automation
3. From the dot menu, choose "Edit in YAML"
4. Copy the YAML from `automation.yaml`

### Create a Dashboard

See the `automation.yaml` file for a suggested Dashboard.
