---
tags: [setup, domotica, mqtt, home-assistant, iot]
created: 2026-12-14
---
# Domótica: MQTT, ESP32 y Home Assistant

> [!abstract] Sensores, bombillas y tu homelab hablando el mismo idioma

## El stack típico

```text
ESP32/sensor ── MQTT ──▶ Broker (Mosquitto) ──▶ Home Assistant (automatización/dashboard)
                             ▲
                             └── tu app / scripts (Node-RED, Python...)
```

## 1. Broker MQTT (Mosquitto)

```sh
docker run -d --name mosquitto -p 1883:1883 -p 9001:9001 \
  -v mosquitto_data:/mosquitto/data eclipse-mosquitto:2
```

Con auth (recomendado):

```sh
docker exec -it mosquitto mosquitto_passwd -c /mosquitto/config/passwd tokyo
docker restart mosquitto
```

`mosquitto.conf`:

```ini
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwd
persistence true
persistence_location /mosquitto/data
```

## 2. Cliente MQTT desde la terminal

```sh
# suscribirse a todo
mosquitto_sub -h IP -u tokyo -P pass -t '#' -v

# publicar
mosquitto_pub -h IP -u tokyo -P pass -t 'casa/sala/luz' -m 'ON'
mosquitto_pub -h IP -u tokyo -P pass -t 'casa/temp' -m '24.5'
```

Desde código:

```ts
import mqtt from 'mqtt'
const client = mqtt.connect('mqtt://IP:1883', { username: 'tokyo', password: 'pass' })
client.on('connect', () => client.subscribe('casa/#'))
client.on('message', (topic, message) => console.log(topic, message.toString()))
client.publish('casa/sala/luz', 'ON')
```

## 3. ESP32: sensor mínimo (Arduino)

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

const char* WIFI = "MiWiFi";
const char* PASS = "clave-wifi";
const char* BROKER = "10.0.0.65";   // IP de tu homelab

WiFiClient esp;
PubSubClient mqtt(esp);

void setup() {
  Serial.begin(115200);
  WiFi.begin(WIFI, PASS);
  while (WiFi.status() != WL_CONNECTED) delay(500);
  mqtt.setServer(BROKER, 1883);
}

void loop() {
  if (!mqtt.connected()) mqtt.connect("esp32-sala");
  mqtt.loop();
  float t = temperatura();               // tu sensor
  mqtt.publish("casa/sala/temp", String(t).c_str());
  delay(10000);
}
```

## 4. Home Assistant

```sh
docker run -d --name homeassistant --restart unless-stopped \
  --network host -v ha_config:/config \
  ghcr.io/home-assistant/home-assistant:stable
# abre http://IP:8123
```

Integraciones clave: **MQTT**, **ESPHome**, **Hue**, **Sonoff/Tasmota**, **Tuya**, **Cast/Chromecast**, **Alexa/Google**.

`configuration.yaml` con un sensor MQTT:

```yaml
mqtt:
  sensor:
    - name: "Temperatura sala"
      state_topic: "casa/sala/temp"
      unit_of_measurement: "°C"
      device_class: temperature
```

Automatización (encender ventilador si > 28°C):

```yaml
automation:
  - alias: "Ventilador por calor"
    trigger:
      - platform: numeric_state
        entity_id: sensor.temperatura_sala
        above: 28
    action:
      - service: switch.turn_on
        target: { entity_id: switch.ventilador }
```

Alternativas self-hosted: **Node-RED** (flujos visuales), **Zigbee2MQTT** + coordinator USB, **Tasmota** en enchufes Sonoff.

## 5. Integrarlo con tu homelab tablet

Tu app Homelab puede:
- Servir el panel de HA como **módulo externo** (`Módulos → instalar módulo externo → http://IP:8123`)
- Correr el broker Mosquitto dentro del **VPS Alpine**: `apk add mosquitto` y `mosquitto -c /etc/mosquitto/mosquitto.conf`

## Seguridad IoT

- Segmenta los dispositivos en una VLAN/red separada
- Cambia credenciales por defecto de enchufes y cámaras
- MQTT con usuario/clave o TLS (8883), nunca anónimo expuesto a internet
- Actualiza firmware; muchos dispositivos baratos quedan abandonados
