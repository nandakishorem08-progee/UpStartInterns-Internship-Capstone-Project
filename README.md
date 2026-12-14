# UpStartInterns-Internship-Capstone-Project
End-to-end IoT temperature monitor: an ESP32 with a DHT22 sensor publishes readings over MQTT (broker.hivemq.com) every 5 seconds to a live browser dashboard (dashboard.html), simulated in Wokwi.
The firmware uses non-blocking millis() timing, reconnects to WiFi and the broker automatically, and buffers up to 20 readings while offline, sending them in order once the connection returns.
The following is the link to the project: https://wokwi.com/projects/483291529598672897
