# Module 5: Internet of Things and Model Integration with WebSocket

## Activity: Designing a Real-Time IoT Monitoring System Using WebSocket

---

## Part A: System Architecture Design

### Architecture Description

```
┌─────────────────┐     WebSocket (ws://)     ┌──────────────────┐
│  IoT Sensors     │━━━━━━━━━━━━━━━━━━━━━━━━━▶│  WebSocket Server │
│  (Temp, Humidity, │                          │  (Django Channels │
│   Crop Health)    │                          │   / Node.js)      │
└─────────────────┘                          └────────┬─────────┘
         │                                            │
         │ Serial/UART                                │ WebSocket (ws://)
         ▼                                            ▼
┌─────────────────┐                          ┌──────────────────┐
│  Edge Device     │━━━━━━━━━━━━━━━━━━━━━━━━━▶│  Web Client       │
│  (Raspberry Pi)  │   (optional bridge)      │  (Dashboard UI)  │
└─────────────────┘                          └──────────────────┘
                                                       ▲
                                                       │
                                              ┌────────┴─────────┐
                                              │  AI / Data Model  │
                                              │  (Plant Health    │
                                              │   Classifier)     │
                                              └──────────────────┘
```

### Guide Questions

**1. Which components communicate using WebSocket?**
- IoT Sensor/Edge Device ↔ WebSocket Server
- WebSocket Server ↔ Web Client (Dashboard)
- The AI Model communicates internally with the server (can be triggered via WebSocket messages or run as a service on the server).

**2. Where does data processing or model inference occur?**
- Data preprocessing can occur at the Edge Device (filtering, normalization).
- Model inference occurs on the server (or cloud) where the AI/ML model is deployed. The WebSocket server receives raw sensor data, passes it to the model, and broadcasts the prediction results to connected dashboard clients.

**3. Why is WebSocket preferred over REST for live monitoring?**
- WebSocket maintains a persistent, full-duplex connection, enabling the server to push real-time updates to clients without polling. REST requires the client to repeatedly send HTTP requests (polling), which increases latency, bandwidth usage, and server load. For live monitoring where data changes every second, WebSocket provides instant updates with minimal overhead.

---

## Part B: Data Flow Description

**Step-by-step data flow:**

1. **Sensor Data Generation:** IoT sensors (temperature, humidity, camera for crop health) collect environmental data every second. The sensor microcontroller (e.g., ESP32) reads analog/digital values and formats them as JSON: `{"temperature": 28.5, "humidity": 72.3, "crop_health_index": 0.89}`.

2. **WebSocket Connection Establishment:** The edge device (Raspberry Pi) initiates a WebSocket handshake with the server by sending an HTTP Upgrade request. The server responds with `101 Switching Protocols`, upgrading the TCP connection to a persistent WebSocket connection.

3. **Data Transmission:** The edge device sends sensor data frames over the open WebSocket connection to the server at regular intervals (every 1–2 seconds). The server receives these frames via its `onmessage` event handler.

4. **Model Analysis:** The server passes incoming sensor data to the AI model (e.g., a trained classifier). The model analyzes the temperature, humidity, and crop health index to classify plant health as **Healthy**, **Warning**, or **Critical**. The inference result is returned to the server.

5. **Real-time Update to Dashboard:** The WebSocket server broadcasts the combined raw data + prediction result to all connected web dashboard clients via WebSocket. The clients' `onmessage` handler updates the DOM (charts, gauges, alerts) instantly without page refresh.

---

## Part C: Model Integration

**1. What type of data will the model receive?**
- The model receives structured JSON data containing numerical sensor readings: temperature (float, °C), humidity (float, %), and a crop health index (float, 0–1). Optionally, it may receive image data from a drone camera for visual disease detection.

**2. How will WebSocket deliver model predictions to the client?**
- After the server runs inference, it wraps the prediction in a JSON message (e.g., `{"sensor_id": "drone-01", "temperature": 28.5, "humidity": 72.3, "status": "Warning", "confidence": 0.87, "timestamp": "2026-05-23T19:00:00Z"}`) and sends it to all subscribed dashboard clients via `websocket.send()`. The client parses the JSON and updates the UI in real time.

**3. What happens when abnormal data is detected?**
- When the model classifies crop health as **Critical** (e.g., temperature > 40°C or health index < 0.3), the server:
  - Immediately broadcasts an alert message to the dashboard (red flashing indicator, push notification).
  - Logs the event in the database for auditing.
  - Optionally triggers an automated response (e.g., activating irrigation, sending an SMS/email alert to the farmer).
  - Sends a command back to the edge device via WebSocket to increase sampling frequency for closer monitoring.

---

## Part D: Reflection

**How WebSocket improves scalability and performance in IoT systems compared to HTTP polling:**

WebSocket significantly improves scalability and performance in IoT systems by eliminating the overhead of repeated HTTP connections. With HTTP polling, each client must send a new request every few seconds just to check for new data, wasting bandwidth on headers, handshakes, and unnecessary traffic — when thousands of IoT devices are involved, this quickly overwhelms the server. WebSocket maintains a single persistent TCP connection per device, allowing the server to push data only when it's available, which drastically reduces server CPU and memory load. This persistent connection model means a single server can handle tens of thousands of concurrent IoT devices without degrading performance. Additionally, the event-driven architecture of WebSocket (using `onopen`, `onmessage`, `onclose`, `onerror`) enables asynchronous non-blocking I/O, allowing the server to process sensor data and model inference in parallel without waiting for client requests. Finally, because WebSocket frames have minimal overhead compared to HTTP headers, the actual data transmission is far more efficient — critical for resource-constrained IoT devices that need to conserve battery and bandwidth.
