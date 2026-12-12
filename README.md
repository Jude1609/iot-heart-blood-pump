# IoT Heart Blood Pump

An **IoT-enabled blood-pump prototype** with sensor monitoring and remote telemetry — built to explore how connected embedded systems can support **cardiac-assist / perfusion** devices and give live status beyond the bedside.

![IoT](https://img.shields.io/badge/IoT-telemetry-22d3ee?style=flat-square)
![Embedded](https://img.shields.io/badge/Embedded-sensing-34d399?style=flat-square)
![Medical](https://img.shields.io/badge/Domain-cardiac%20assist-a78bfa?style=flat-square)

## Demo

![Heart blood pump demo](media/demo.gif)

![Prototype](media/heart.jpg)

## Overview
Blood pumps used in cardiac assist / perfusion need **continuous, reliable monitoring**. This project prototypes a pump setup with embedded sensing and IoT connectivity so operating parameters and device status can be observed and logged remotely.

## How it works
1. The pump is driven by the embedded controller.
2. Sensors monitor the device's operating state (e.g., flow/activation status).
3. Data is streamed over a wireless/IoT link.
4. A dashboard/remote client shows live status and alerts.

## Features
- Pump control + live monitoring
- IoT telemetry / remote visibility
- Prototype for cardiac-assist research
- Low-cost, rebuildable embedded stack

## Built with
Microcontroller · pump + driver · sensors · IoT/wireless module · power supply · monitoring interface.

> ⚠️ Research prototype only — **not a certified medical device**.

## Roadmap
- [ ] Closed-loop flow/speed regulation
- [ ] Cloud dashboard + historical logging
- [ ] Fault detection & alarms (occlusion, power loss)
- [ ] Redundant sensing for safety

## Author
**Jude Victor A.** — [LinkedIn](https://www.linkedin.com/in/jude-victor1609) · [Portfolio](https://judeportfolio-sigma.vercel.app)
