Config example:

```yaml

customize:
  cover.blind:
    scan_interval: 1800
    homebridge_cover_type: rollershutter
    homebridge_battery_source: sensor.blind_battery

sensor:
 - platform: command_line
   name: Blind Position
   command: '/usr/local/bin/node ~/.homeassistant/soma-btle-blind-controller/index.js RISEnnn'
   scan_interval: 300
 - platform: command_line
   name: Blind Battery
   command: '/usr/local/bin/node ~/.homeassistant/soma-btle-blind-controller/index.js RISEnnn batt'
   scan_interval: 3600
   unit_of_measurement: '%'


shell_command:
  set_blind_position: '/usr/local/bin/node ~/.homeassistant/soma-btle-blind-controller/index.js RISEnnn {{position}}'


cover:
  - platform: template
    covers:
      blind:
        friendly_name: Blind
        position_template: '{{ states.sensor.blind_position.state|int }}'
        optimistic: 'yes'
        set_cover_position:
          service: shell_command.set_blind_position
          data_template:
            position: '{{position}}'

```