---
theme: seriph
title: IoT, Sensors, and Dashboards for Real-World Environments
info: |
  Using mushroom farming as a concrete example
  End-to-end pipeline: sensor → server → dashboard → action
duration: 90min
---

---
layout: cover
---

# IoT, Sensors, and Dashboards for Real-World Environments

## Using mushroom farming as a concrete example

---
layout: default
---

# Who am I?

**Younes Bahloul**  
Full-stack developer (Node.js, Express, React, TypeScript)  
IoT and automation (ESP8266, sensor networks)  
Growing mushrooms as a hobby (5+ years)  
- 1st Place – Algerian Robotic Cup (2022, Algiers – CELEC)  
- 1st Place – Hack Algeria National Hackathon (2020, Algiers)  
- 2nd Place – Desert Impact Hackathon (2022, Illizi)  
- Winner – Hackathon DZ (2023, Biskra)

---
layout: default
---

# What this talk is about

End-to-end pipeline: **sensor → server → dashboard → action**  
Example: mushroom farm room  
Goal: give you a blueprint you can reuse in any environment

<img src="/images/sensor-to-action.png" alt="Sensor to Action Pipeline" style="max-width: 90%; height: auto; display: block; margin: 0 auto;" />

---
layout: default
---

# Agenda

- Crash course: how mushrooms are grown and why environment matters  
- IoT pattern (sensor → server → action)  
- Sensors and node design  
- Data transfer (sensor → server)  
- Storing and combining data  
- Dashboards and display options  
- Full example + live demo  
- Wrap-up / Q&A

---
layout: default
---

# Mushroom farming crash course
<img src="/images/mushroom-grow-timelapse.gif" alt="Mushroom life cycle" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />

---
layout: default
---

# How to grow mushrooms: pipeline

**Spores → grain →  substrate (تبن)**   
**Incubation → Fruiting**  

<img src="/images/mushroom-llife-cycle.webp" alt="Mushroom life cycle" style="max-width: 100%; height: 380px; display: block; margin: 0 auto;" />

---
layout: default
---

# Stage 1: spawn

**Goal:** colonized grain  
**Needs:** clean conditions, correct temperature  
**Risk:** contamination, too hot / too cold

<img src="/images/spawn.webp" alt="Mushroom life cycle" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />

---
layout: default
---

# Stage 2: substrate colonization

Grain spawn mixed into straw  
**Needs:** stable room temperature, not too hot inside blocks  
**Risks:** overheating, slow colonization → contamination

<img src="/images/substate.webp" alt="Mushroom life cycle" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />
---
layout: default
---

# Stage 3: fruiting

Move to fruiting room / tent  
**Needs:**   Temperature   ,High humidity   ,Fresh air / low CO₂   ,Some light  
**Risks:** dry fruits, bacterial problems, ugly shapes, low yield

<img src="/images/fruiting.webp" alt="Mushroom life cycle" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />

---
layout: default
---

# Why environment matters

Conditions change by stage  
Small drifts over hours/days ruin production  
You need continuous information, not just "check once"

<div style="display: flex; justify-content: space-around; align-items: center; margin-top: 2rem;">
  <div style="text-align: center;">
    <img src="/images/good-mushroom.webp" alt="Good mushroom" style="max-width: 50%; height: 350px; display: block; margin: 0 auto;" />
  </div>
  <div style="text-align: center;">
    <img src="/images/mold-on-oyster-mushroom.webp" alt="Mold on oyster mushroom" style="max-width: 50%; height: 350px; display: block; margin: 0 auto;" />
  </div>
</div>

---
layout: default
---

# Monitoring requirements from mushrooms

**Variables to measure:**  
- Temperature
- Humidity
- CO₂ / air exchange
- Light  

**Same pattern for:**  
Greenhouses, labs, server rooms, etc.

---
layout: default
---

# IoT pattern: sensor → server → action

<img src="/images/sensor-to-action.png" alt="Sensor to Action Pipeline" style="max-width: 90%; height: auto; display: block; margin: 0 auto;" />

---
layout: default
---

# The generic IoT pattern

- Sensor node(s)  
- Transport (Http, Mqtt, Websocket)  
- Server / API / broker  
- Database / storage  
- Dashboard / visualization  
- Optional actuators (fans, humidifiers, pumps)

---
layout: default
---

# What do we need to sense?

**Environment (mushroom example, but generic):**  
- Temperature  
- Humidity  
- CO₂ Or O₂  
- Light level  
**Extra:** door, fan status, water level, pump state

---
layout: default
---

# Node hardware

**Microcontroller:** ESP8266 / ESP32  
**Built-in Wi-Fi**  
**Power:** stable 5V supply, cable considerations  

<img src="/images/wemos.webp" alt="Node" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />
---
layout: default
---

# Data sample

**How often:** every X seconds/minutes  
**More frequent = more detail, higher traffic**  

**Simple internal structure:**
```json
{
  "sensorId": "room1-nodeA",
  "timestamp": "2025-11-17T10:00:00Z",
  "values": {
    "temp": 21.5,
    "humidity": 87.2,
    "co2": 800
  }
}
```

---
layout: default
---

# Communication Options: ESP8266 to Server

<div class="grid grid-cols-3 gap-4" v-click-each>

<div>
  <h3>1. HTTP (REST)</h3>
  <ul>
    <li><strong>How:</strong> Stateless POST/GET request</li>
    <li><strong>Pros:</strong> Simple, widely supported</li>
    <li><strong>Cons:</strong> High overhead, no server push</li>
    <li><strong>Best for:</strong> Periodic updates</li>
  </ul>
</div>

<div>
  <h3>2. WebSockets</h3>
  <ul>
    <li><strong>How:</strong> Persistent bidirectional connection</li>
    <li><strong>Pros:</strong> Real-time, low latency</li>
    <li><strong>Cons:</strong> Stateful, messages lost on disconnect</li>
    <li><strong>Best for:</strong> Live data</li>
  </ul>
</div>

<div>
  <h3>3. MQTT</h3>
  <ul>
    <li><strong>How:</strong> Publish/Subscribe via broker</li>
    <li><strong>Pros:</strong> Lightweight, scalable, reliable</li>
    <li><strong>Cons:</strong> Requires broker</li>
    <li><strong>Best for:</strong> Large sensor networks</li>
  </ul>
</div>

</div>

---
layout: default
---

# Server/API

**HTTP:**
- /readings POST endpoint → validate → write to DB
- /readings GET endpoint → return last X hours

**MQTT:**
- Subscriber (worker) reads topics → writes to DB
- /readings GET endpoint → return last X hours

---
layout: default
---

# Storage

<div class="grid grid-cols-2 gap-4">
<div>

**Option A: SQL Table**

| Column | Type |
|--------|------|
| id | SERIAL |
| sensorId | VARCHAR(255) |
| timestamp | TIMESTAMP |
| temp | FLOAT |

</div>
<div>

**Option B: JSON Document**

```json
{
    "sensorId": "room1-nodeA",
    "timestamp": "2025-11-17T10:00:00Z",
    "values": {
        "temp": 21.5,
        "humidity": 87.2,
        "co2": 800,
        "light": 450
    }
}
```

</div>
</div>


---
layout: default
---

# Combining and querying

Group by room, sensor type  
**Typical queries:**  
- Last known values per room  
- History last 24h / 7 days  
- Aggregated (min/avg/max) view per period

---
layout: default
---

# Dashboard basics
<img src="/images/dashboard.webp" alt="Dashboard" style="max-width: 90%; height: auto; display: block; margin: 0 auto;" />
---
layout: default
---

# What should the dashboard show?

**"Is everything OK?" at a glance**  

<img src="/images/ok-status.png" alt="Dashboard" style="max-width: 90%; height: 400px; display: block; margin: 0 auto;" />

---
layout: default
---

# Status cards
- Current value
- Connection (online/offline)
- Status (OK/Warning/Alert)

<img src="/images/status.png" alt="Dashboard" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />


---
layout: default
---

# Graphs
- Last 24h / 7 days
- Aggregated (min/avg/max) view per period

<img src="/images/graph.png" alt="Dashboard" style="max-width: 90%; height: 350px; display: block; margin: 0 auto;" />


---
layout: default
---

# How to start small

1. **1 sensor node**  
2. **1 simple endpoint** (HTTP)  
3. **1 basic chart or dashboard view**  
**Iterate from there**

---
layout: cover
---

# Live demo

---
layout: cover
---

# Wrap-up & Q&A

---
layout: default
---

# Thank you!
- GitHub: marmoure