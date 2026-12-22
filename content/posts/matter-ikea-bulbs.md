---
date: "2026-12-22"
draft: false
title: "IKEA bulbs without their gateway"
description: "How to run a KAJPLATS kit without any IKEA gateway."
summary: "Lighting up KAJPLATS bulbs with Home Assistant"
tags: ["Matter", "Home Assistant", "home lab", "KAJPLATS"]
---

This is the second article in my self-hosting series. In the [previous post]({{< relref "thread-on-budget.md" >}}) I described how to get a fully working Open Thread Border Router with a self-hosted Home Assistant (HA) instance.

## Context

IKEA's latest launch introduced several Matter-enabled smart devices. This means you can pair their devices with your preferred Matter application/server.
Self-hosted, purely local setups will benefit from that. In this article, let's see how to make the KAJPLATS kit fully operational with HA.

## Hardware

I bought the KAJPLATS kit at my local IKEA. It includes three GU10 bulbs (white spectrum) and the BILRESA remote (article number **006.114.54**).
Those bulbs are tagged as Matter-compatible, so apart from the Thread dongle we have already set up, nothing else is needed.

## Architecture

I am adding a Matter Server, which will enable HA to talk with the bulbs (and virtually with other Matter-enabled devices) through the Thread router.

The Matter Server runs alongside the OTBR; both are needed because they do different jobs:

- The OTBR is the network layer. It bridges the Thread radio (the Dongle Max) to your LAN over IPv6, like a router. It knows nothing about the devices on it.
- The Matter Server is the application layer. It's the Matter controller: it holds your fabric keys, commissions devices and sends them commands.

The chain looks like this:

```text
HA ──WebSocket──> Matter Server ──IPv6──> OTBR ──TCP──> Dongle Max ··Thread··> KAJPLATS
```

So OTBR stays exactly as it is, and I am only adding the Matter Server container next to it. HA will end up with two related integrations: Thread/OTBR for the network and Matter for the devices.

### The Matter Server

HA's Matter integration expects a WebSocket API (default port 5580). After a chat with Gemini about that, I ended up with three options:

| Option                          | Image / Project                                           | Pros                                                                                                                                                                 | Cons / Notes                                                                                        |
| ------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `matterjs-server` (Recommended) | `ghcr.io/matter-js/matterjs-server:latest`                | Modern TypeScript/Node.js rewrite adopted by Home Assistant / Open Home Foundation; includes a built-in web UI on `:5580`; auto-migrates `python-matter-server` data | Runs unprivileged by default (ensure `/data` directory ownership matches, e.g. `1000:1000`)         |
| `python-matter-server`          | `ghcr.io/home-assistant-libs/python-matter-server:stable` | Original official Home Assistant server wrapping the reference C++ CHIP SDK; battle-tested                                                                           | Heavier RAM footprint (~200 MiB); being superseded by `matterjs-server`                             |
| `rs-matter-server`              | Community Rust (`mrfyda/rs-matter-server` / `rs-matter`)  | Ultra-lightweight (~11 MiB RAM); fast startup; distroless/Alpine friendly                                                                                            | Newer; advanced edge features (e.g., OTA updates or certain BLE commissioning paths) may lag behind |

Based on this comparison, `matterjs-server` is the best option. It is no longer just a community alternative: it is now the official standard. Open Home Foundation / Nabu Casa moved to it in Matter Server 9.0 and archived `python-matter-server`.

## Setting up the server

Example `docker-compose.yml` snippet for `matterjs-server`:

```yaml
matterjs-server:
  image: ghcr.io/matter-js/matterjs-server:1.6.1
  container_name: matterjs-server
  restart: unless-stopped
  read_only: true
  env_file: .env
  environment:
    TZ: "${TZ}"
  volumes:
    - "${MATTER_DATA_PATH}:/data"
  network_mode: host # required for mDNS, IPv6, and Matter device discovery
```

## Commissioning the devices

Once the KAJPLATS bulbs and the BILRESA remote are powered on:

- In HA, go to _Settings → Devices & Services → Add Integration → Matter_. The default server URL is `ws://localhost:5580/ws`.
- Open the HA Companion app on your phone, keep it near the device and use "Add Matter device" with its QR code. A bulb usually stays pairable for 15 minutes after power-on.
- During commissioning, the Matter Server (the container set up above) will hand the bulb Thread credentials from the OTBR-backed network — no manual network entry needed if everything is wired correctly.
- Once paired, check the signal strength and route of the bulb/remote in the Thread panel (_Settings → Devices & Services → Thread → your network → topology view_). For the first bulb, this mostly confirms that it is talking to your OTBR as the leader/router, not to a neighbouring network.

## Setting an automation

I found [an awesome BILRESA dual-button blueprint](https://github.com/Skaronator/home-assistant-blueprints/blob/main/automation/ikea-bilresa-dual-button.yaml) from `Skaronator`. It handles single and double presses. It requires HA `2026.8.0` or later.

### Import it

Go to _Settings → Automations & scenes → Blueprints → Import blueprint_.
Paste the GitHub URL, then _Preview_ and _Import_.
Click the imported blueprint to create an automation from it.

### Configure it

Under _Button Setup_, pick the remote's _Button 1_ and _Button 2_ event entities. A simple starting setup, covering light toggle and brightness, is:

| Field            | Button 1                           | Button 2                           |
| ---------------- | ---------------------------------- | ---------------------------------- |
| Single Press     | light.toggle                       | light.turn_off                     |
| While Holding    | light.turn_on, brightness step +5% | light.turn_on, brightness step -5% |
| Holding Interval | 200 ms                             | 200 ms                             |

Set the target of each action to your KAJPLATS light, and leave the other fields empty until you need them.

The default holding interval of 50 ms is likely too fast for a Thread bulb and makes dimming jumpy, so a higher value gives smoother dimming.

## Links

- [Thread on a Budget]({{< relref "thread-on-budget.md" >}}) (previous post)
- [Home Assistant Matter integration](https://www.home-assistant.io/integrations/matter/)
- [matterjs-server](https://github.com/matter-js/matterjs-server)
- [BILRESA dual-button blueprint](https://github.com/Skaronator/home-assistant-blueprints/blob/main/automation/ikea-bilresa-dual-button.yaml)
