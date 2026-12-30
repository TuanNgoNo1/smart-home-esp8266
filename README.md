# Smart Home IoT

Monitoring and control for a small ESP8266 sensor node, built for the Internet of Things course at PTIT. Individual project by Ngo Duc Anh Tuan.

The node reads temperature, humidity and light every 2 seconds. The backend stores each reading in MySQL and pushes it to a web dashboard. Commands go the other way, and a device you switch by hand only changes state once the hardware confirms it.

![Dashboard with simulated sensor data](docs/images/dashboard.jpg)

*Screenshot taken with simulated sensor data. The interface is in Vietnamese.*

## Data flow

```mermaid
flowchart LR
  E[ESP8266: DHT11, light sensor, 3 LEDs] <-->|MQTT| B[Node.js, Express]
  B <--> D[(MySQL)]
  B <-->|REST, WebSocket| W[React dashboard]
```

| MQTT topic | Direction | Content |
| --- | --- | --- |
| `data_sensor` | node to backend | `{"temp":28.5,"humidity":65.0,"light":620}` |
| `device/cmd` | backend to node | `{"requestId":"...","deviceId":"fan_01","action":"ON"}` |
| `device/ack` | node to backend | `{"requestId":"...","result":"SUCCESS"}` |

## Sending a command

1. The backend saves the request as `WAITING` and publishes it with a unique ID.
2. It waits up to 10 seconds for an ACK carrying the same ID.
3. The request ends as `SUCCESS`, `FAILED` or `TIMEOUT`. Only `SUCCESS` updates the stored device state.

If no reading arrives for more than 10 seconds, the backend treats the next one as a reconnect and sends the saved state of every device again.

## Database

Four tables: `sensors`, `sensor_data`, `devices`, `action_history`. The two history tables are indexed by sensor or device ID plus time. Search and paging run in SQL with bound parameters.

## Run it

Needs Node.js 18+, MySQL 8 and Mosquitto on port 1884.

```bash
# database
mysql -u root -p < backend/database/schema.sql

# backend, http://localhost:3001
cd backend
cp .env.example .env      # fill in the MySQL and MQTT values
npm install
npm start

# dashboard, http://localhost:8080
cd ../frontend
npm install
npm run dev
```

For the node, copy `firmware/smart_home/secrets.example.h` to `secrets.h`, fill in the Wi-Fi and broker details, then upload `smart_home.ino` from the Arduino IDE. It uses the PubSubClient and DHT sensor libraries.

No hardware at hand? Publish a reading yourself (add `-u` and `-P` if your broker needs a login):

```bash
mosquitto_pub -p 1884 -t data_sensor -m '{"temp":28.5,"humidity":65,"light":620}'
```

## Known limits

- The light value is the raw sensor reading (0 to 1023). The dashboard labels it lux, but it is not calibrated, so the 2000 lux alert can never fire.
- The lamp always runs in automatic mode, on below 500. These switches are logged as successful without waiting for the ACK.
- There is no login. Keep it on a local network.

The dashboard started from a UI generated with Lovable, then was connected to this backend.
