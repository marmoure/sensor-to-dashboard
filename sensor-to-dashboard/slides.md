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

# Server/API layer

**HTTP:**
- /readings endpoint → validate → write to DB

**MQTT:**
- Subscriber (worker) reads topics → writes to DB

---
layout: default
---

# Time-series data model

**Option A: "wide" row:**  
id, sensorId, timestamp, temp, humidity, co2, light  
**Option B: "metric" table:**  
id, sensorId, timestamp, metric, value  
**Indices:** sensorId + timestamp

---
layout: default
---

# Combining and querying

Group by room, farm, sensor type  
**Typical queries:**  
- Last known values per room  
- History last 24h / 7 days  
- Aggregated (min/avg/max) view per period

---
layout: default
---

# Dashboard basics

---
layout: default
---

# What should the dashboard show?

**"Is everything OK?" at a glance**  
Per-room cards with current values and statuses  
Time-series charts for key metrics

---
layout: default
---

# Visual elements

**Cards:**  
Room name, temp, humidity, CO₂, simple icon  
**Charts:**  
Line charts for last X hours  
**Threshold coloring:**  
Green (OK), yellow (warning), red (critical)

---
layout: default
---

# Handling noise & time

**Noisy sensors → smoothing / rolling average**  
**"Live" vs slight delay for more stable values**  
**Time range controls:** last hour, day, week

---
layout: default
---

# Display options (tools/platforms)

---
layout: default
---

# Custom web dashboard

**Web app backed by your API**  
**Full control:** UI, thresholds, logic  
**Good fit** if you want long-term custom behavior

---
layout: default
---

# Existing platforms

**Time-series DB + dashboard tools** (e.g. Grafana class)  
**Low-code / automation tools**  
**Trade-off:** faster to start vs less flexibility

---
layout: default
---

# UX principles

**Don't overload with charts**  
**Make the main problems obvious**  
**Prefer simple, readable layouts over fancy graphics**

---
layout: default
---

# Full example architecture

---
layout: default
---

# Architecture used in demo

**Sensor:** ESP8266 + temp/humidity sensor  
**Network:** Wi-Fi (local)  
**Data transfer:** HTTP or MQTT (pick what you'll use)  
**Backend:** Node.js/Express service  
**DB:** simple relational DB or time-series storage  
**Dashboard:** small web UI

---
layout: default
---

# One data point's journey

1. **Sensor measures temp/humidity**  
2. **Node builds JSON payload**  
3. **Sends to server**  
4. **Server writes to DB**  
5. **Dashboard queries and renders new value**

---
layout: default
---

# Live demo

---
layout: default
---

# Demo overview

**What you will show:**  
- Sensor/device  
- Incoming data on server  
- Live update on dashboard  
**Live steps:**  
- Show device or simulator and code snippet of send function  
- Change conditions (heat sensor, spray water, or simulate change)  
- Show: Device output / logs, Server console logging incoming readings, Dashboard update in near real time

---
layout: default
---

# Wrap-up & Q&A

---
layout: default
---

# Recap

- **Mushroom pipeline → environmental needs**  
- **Generic IoT pattern:** sensor → server → dashboard → action  
- **Building blocks:** sensors, protocols, backend, storage, UI

---
layout: default
---

# How to start small

1. **1 sensor node**  
2. **1 simple endpoint** (HTTP or MQTT consumer)  
3. **1 basic chart or dashboard view**  
**Iterate from there**

---
layout: default
---

# Questions

**Invite questions**  
**Contact info:**  
- Email: [your email]  
- GitHub: [your username]