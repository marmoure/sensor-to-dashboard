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
layout: section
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
layout: section
---

# IoT pattern: sensor → server → action

---
layout: default
---

# The generic IoT pattern

- Sensor node(s)  
- Network (Wi-Fi)  
- Server / API / broker  
- Database / storage  
- Dashboard / visualization  
- Optional actuators (fans, humidifiers, pumps)

---
layout: center
---

# One slide mental model

**Diagram: sensor → network → server → database → dashboard → action**  
**Key idea:** change physical world → get data → decide → act

---
layout: section
---

# Sensors and node design

---
layout: default
---

# What do we need to sense?

**Environment (mushroom example, but generic):**  
- Temperature  
- Humidity  
- CO₂ (or proxy)  
- Light level  
**Extra:** door, fan status, water level, pump state

---
layout: default
---

# Sensor types

**Temp+humidity module** (concrete module example)  
**CO₂ sensor** (higher cost, higher value)  
**Light sensor** (LDR / dedicated module)

---
layout: default
---

# How to choose sensors

- **Accuracy vs cost**  
- **Reliability and lifetime**  
- **Library / driver support**  
- **Operating range** (temp, humidity limits)

---
layout: default
---

# Node hardware

**Microcontroller:** ESP8266 / ESP32  
**Built-in Wi-Fi**  
**Power:** stable 5V supply, cable considerations  
**Physical placement:** avoid extreme locations (direct heater, fan outlet)

---
layout: default
---

# Sampling strategy

**How often:** every X seconds/minutes  
**More frequent = more detail, higher traffic**  
**Noise handling:**  
- Single reading vs average of N readings  
**Simple internal structure:**
```json
{
  "sensorId": "...",
  "timestamp": "...",
  "values": { "temp", "humidity", "co2", "light" }
}
```

---
layout: section
---

# How to transfer data (sensor → server)

---
layout: default
---

# Network basics

**Local Wi-Fi network**  
**Option:** LAN only vs internet access  
**Why LAN is enough for many farms**

---
layout: default
---

# Option 1: HTTP

Device sends POST /readings  
Payload: JSON  
**Pros:** simple, easy to debug, works with any backend

---
layout: default
---

# Option 2: MQTT

Broker in the middle  
Topics: farm1/roomA/temp, farm1/roomA/humidity, etc.  
**Pros:** pub/sub, multiple consumers, good for many nodes

---
layout: default
---

# Example JSON payload

**From one node:**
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

# Reliability & offline behavior

**Retries with backoff** if request fails  
**What to do when Wi-Fi drops:** buffer last N readings or drop  
**Timestamps:** device clock vs server clock

---
layout: default
---

# Simple security

- **API keys / tokens**  
- **Restrict access inside LAN**  
- **Keep complexity low but avoid "open to the world"**

---
layout: section
---

# Storing and combining data

---
layout: default
---

# Ingestion layer

**HTTP case:**  
/readings endpoint → validate → write to DB  
**MQTT case:**  
Subscriber (worker) reads topics → writes to DB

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
layout: section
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
layout: section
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
layout: section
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
layout: section
---

# Live demo

---
layout: center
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
layout: section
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
layout: center
---

# Questions

**Invite questions**  
**Contact info:**  
- Email: [your email]  
- GitHub: [your username]