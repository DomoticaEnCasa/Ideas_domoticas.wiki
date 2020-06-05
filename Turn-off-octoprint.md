# Turn off octoprint after print finish
We need to link octoprint to HomeAssistant:
https://www.home-assistant.io/integrations/octoprint/

With host, API key and port is enough.

Second, we need to create a virtual switch to control the device where octoprint is installed. In *switch* in configuration.yaml:
```
- sensor:
    platform: command_line
    switches:
      octoprint:
        #command_on: "echo on"
        command_off: "ssh username@IP '/sbin/shutdown now'"
```

And after that, create the automation:

```
- id: '1591302540923'
  alias: '[3D Printer] Shutdown after finish'
  description: ''
  trigger:
  - entity_id: sensor.octoprint_current_state
    for: '10'
    from: Printing
    platform: state
    to: Operational
  condition: []
  action:
  - data: {}
    entity_id: switch.octoprint
    service: switch.turn_off
  - delay: '30'
  - data: {}
    entity_id: switch.3dprint
    service: switch.turn_off
```
In this case the octoprint is shutted down and after 30 seconds, the plug where printer and orangepi(for octoprint) are connected, is turned off.