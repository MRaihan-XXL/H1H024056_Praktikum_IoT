# H1H024056 — IoT Lab Workbook

IoT lab work for the Computer Engineering program. Each module folder holds the
Arduino/ESP32 sketches, flowcharts, screenshots of the serial output and the
written answers for that module.

## Modules

| Module | Folder | Topics and sketches |
| --- | --- | --- |
| 1 | `Modul 1_ Sensor dan Aktuator` | DHT11 sensor reading, relay actuator control. Sketches: `modul1_akusisi_sensor.ino`, `modul1_kendali_aktuator_relay.ino`. |
| 2 | `Modul 2_ Konfigurasi Jaringan` | ESP32 WiFi access point and station mode. Sketches: `modul2_konfigurasi_access_point.ino`, `modul2_konfigurasi_mode_station.ino`. |
| 3 | `Modul 3_ HTTP dan MQTT` | HTTP POST and MQTT data communication. Sketches: `modul3_komunikasi_http.ino`, `modul3_komunikasi_mqtt.ino`. |
| 4 | `Modul 4_ Publish dan Subscribe` | MQTT publish/subscribe with JSON deserialization and two-way data exchange. Sketches: `4A_Subscribe_dan_Deserialisasi.ino`, `4B_Pertukaran_Data_Dua_Arah.ino`. |
| 5 | `Modul 5 _ Visualisasi Data` | Sensor data processing (moving average), acquisition, analysis and visualization. Sketches: `5A_Pengolahan_Data_Sensor_pada_ESP32.ino`, `5B_Akuisisi_Analisis_dan_Visualisasi_Data.ino`. |

## How to use

1. Open the `.ino` file for the experiment in the Arduino IDE.
2. Install the libraries named in the sketch header (for example DHT sensor,
   PubSubClient and ArduinoJson).
3. Fill in your own WiFi SSID and password before uploading. Do not commit
   real credentials.
4. Each module's `README.md` lists the experiment questions, flowcharts and
   output screenshots.

## Notes

- The sketches are lab exercises, not production firmware.
- Screenshots in each folder are the recorded output evidence for that module.
- No license is specified for this coursework.
