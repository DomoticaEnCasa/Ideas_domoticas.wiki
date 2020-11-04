En esta página se engloban las ideas, automatizaciones o sistemas que hayáis montado para vuestro Termo eléctrico (o gas!) o similares:

## Apagado automático cuando el agua está caliente.
```yaml
- id: '1603701573348'
  alias: '[Termo] Apagar cuando esté caliente'
  description: ''
  trigger:
  - below: '5'
    entity_id: sensor.termo_energy_power
    for: '2'
    platform: numeric_state
  condition:
  - condition: device
    domain: switch
    entity_id: switch.termo
    type: is_on
  action:
  - data:
      message: El termo está calentito!
    service: telegram_bot.send_message
  - data: {}
    entity_id: switch.termo
    service: switch.turn_off
```

Básicamente comprueba si el enchufe del termo está encendido y ha dejado de consumir energía. Para ello es **necesario un enchufe con medidor de energía**.