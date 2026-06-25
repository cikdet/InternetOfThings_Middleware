# Docker IoT Middleware

> **Credits**  
> Original repository by **Ts. Mohamad Ariffin Zulkifli**  
> Repository customized and maintained for Hackathon ADAM training.

## Overview

This repository provides a lightweight IoT middleware based on the **MING Stack** using Docker Compose.

Components:

- **M** – Mosquitto (MQTT Broker)
- **I** – InfluxDB (Time-Series Database)
- **N** – Node-RED (Low-code Programming)
- **G** – Grafana (Dashboard)

MySQL and Adminer have been removed to simplify deployment for training.

---

# Directory Structure

```text
InternetOfThings_Middleware
│
├── docker-compose.yml
├── README.md
└── configuration
    ├── mosquitto
    │   ├── mosquitto.conf
    │   └── password.txt
    └── nodered
        └── settings.js
```

# Prerequisites

## Installation

**Prerequisites:** [Git](https://git-scm.com/) must be installed on your system.

Choose the installation guide that matches your platform:

- [Option 1: PC or Mac (Docker Desktop)](#option-1-pc-or-mac-docker-desktop)
- [Option 2: Raspberry Pi (Terminal)](#option-2-raspberry-pi-terminal)
- [Option 3: VPS Cloud Server (GBCloud)](#option-3-vps-cloud-server-gbcloud)

### Option 1: PC or Mac (Docker Desktop)

1. Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/) for your operating system (Windows or Mac).

2. Make sure Docker Desktop is running.

3. Open Terminal (Mac) or PowerShell (Windows) and clone this repository.

```bash
git --version
docker --version
docker compose version
```

# Clone Repository

```bash
git clone https://github.com/cikdet/InternetOfThings_Middleware.git
cd InternetOfThings_Middleware
```

# Start Containers

```bash
docker compose up -d
```

# Verify

```bash
docker compose ps
```

Expected services:

- mosquitto
- influxdb
- nodered
- grafana

# Access Services

| Service | URL |
|---|---|
| Node-RED | http://localhost:1880 |
| InfluxDB | http://localhost:8086 |
| Grafana | http://localhost:3000 |

Default username: **admin**

Default password: **password**

# Common Docker Commands

```bash
docker compose up -d
docker compose down
docker compose restart
docker compose stop
docker compose start
docker compose ps
docker compose logs
docker compose logs mosquitto
docker compose logs influxdb
docker compose logs nodered
docker compose logs grafana
```

# Running Specific Services

```bash
docker compose up -d mosquitto
docker compose up -d influxdb
docker compose up -d nodered
docker compose up -d grafana

docker compose up -d mosquitto influxdb nodered
```

# Troubleshooting

## Port already in use

```bash
docker compose down
docker ps
```

## Docker daemon not running

Start Docker Desktop then run

```bash
docker compose up -d
```

## Check container logs

```bash
docker compose logs
```

# Quick Reference

| Service | Port |
|---|---|
| Mosquitto | 1883 / 9001 |
| Node-RED | 1880 |
| InfluxDB | 8086 |
| Grafana | 3000 |

InfluxDB

- Bucket: iot-sensors
- Organisation: my-organisation
- Admin Token: <YOUR_INFLUXDB_TOKEN>

# Version History

## v1.0

- Initial customized repository
- Mosquitto
- InfluxDB
- Node-RED
- Grafana

### Changes from Original Repository

- Removed MySQL
- Removed Adminer
- Simplified Docker Compose
- Added Hackathon ADAM documentation
