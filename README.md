# Raspberry Pi 2 Overview

This repository documents the current Raspberry Pi 2 setup used for:

- electricity price display on a directly connected HDMI screen
- local automation building blocks for future greenhouse control
- secure remote access through Tailscale
- a minimal public health-check endpoint through Tailscale Funnel

## Hardware

- Device: Raspberry Pi 2 Model B v1.1
- Storage: microSD card with Raspberry Pi OS Lite
- Display mode: terminal-based fullscreen price view on `tty1`

## Operating System

- OS family: Raspberry Pi OS Lite (Bookworm, 32-bit)
- Hostname: `bookworm`
- Remote admin: SSH enabled

## Main Components

### 1. Electricity Price Screen

Purpose:
- fetch Estonia day-ahead electricity prices
- show them on the local HDMI display

Data source:
- Elering NPS API

Implementation:
- app: `elhind-display/elhind_display.py`
- config: `elhind-display/config.json`
- systemd unit: `elhind-display/systemd/elhind-screen.service`

Behavior:
- runs on `tty1`
- displays prices in `c/kWh`
- VAT-inclusive display
- supports hourly view and optional 15-minute view
- shows negative prices below a zero line
- keeps a small history window and all known future prices

Screen control:
- switch to terminal: `Alt-F2`
- switch back to price screen: `Alt-F1`

Service control:
```bash
sudo systemctl status elhind-screen
sudo systemctl restart elhind-screen
sudo systemctl stop elhind-screen
sudo systemctl start elhind-screen
```

### 2. Node-RED

Purpose:
- future automation logic
- future dashboards and integrations

Current state:
- installed
- running as a service

Default port:
- `1880`

### 3. Mosquitto MQTT Broker

Purpose:
- future ESP32 and automation messaging

Current state:
- installed
- running as a service

Default port:
- `1883`

### 4. Tailscale

Purpose:
- secure remote access without router port forwarding
- access over SSH and web interfaces

Current state:
- installed
- connected to tailnet

Uses:
- remote SSH access
- remote Node-RED access
- public Funnel endpoint

### 5. Public OK Endpoint

Purpose:
- minimal external connectivity check

Local service:
- listens on `127.0.0.1:1000`
- returns plain text:
  - `OK`

Implementation:
- app: `ok-service/ok_http.py`
- systemd unit: `ok-service/ok-http.service`

Service control:
```bash
sudo systemctl status ok-http
sudo systemctl restart ok-http
sudo systemctl stop ok-http
sudo systemctl start ok-http
```

Public access:
- exposed through Tailscale Funnel on HTTPS port `443`
- public URL:
  - `https://bookworm.taila8165b.ts.net/`

Funnel control:
```bash
tailscale funnel status
sudo tailscale funnel --https=443 off
sudo tailscale funnel --https=443 --bg 1000
```

## Local File Layout On The Pi

### Electricity price screen

- `/opt/elhind-display/elhind_display.py`
- `/etc/elhind-display/config.json`
- `/etc/systemd/system/elhind-screen.service`

### OK endpoint

- `/opt/ok-service/ok_http.py`
- `/etc/systemd/system/ok-http.service`

## Network Exposure

### Private access

- SSH: enabled
- Node-RED: accessible inside LAN and through Tailscale
- MQTT: intended for internal use

### Public access

- only the Funnel HTTPS endpoint is intentionally public
- no direct router port forwarding is required

## Update Notes

Electricity price display logic currently includes:
- protection against partial hourly aggregation
- wider hourly bars with spacing
- readable large-value labels
- zero-line rendering for negative prices

## Maintenance Checklist

Useful checks:
```bash
uname -a
cat /etc/os-release
systemctl --failed
tailscale status
tailscale funnel status
sudo systemctl status elhind-screen
sudo systemctl status ok-http
sudo systemctl status nodered
sudo systemctl status mosquitto
```

## Security Notes

- No passwords or tokens are stored in this repository.
- Public access is limited to the explicit Funnel endpoint.
- Administrative access is intended to happen over SSH and Tailscale.
