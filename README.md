# Datadog NGINX Monitoring Project

## Overview

This project demonstrates how to monitor an NGINX web server using Datadog. The setup includes infrastructure monitoring, log collection, dashboards, and alerting on an Ubuntu Linux virtual machine.

## Technologies Used

- Ubuntu Linux
- Datadog Agent
- NGINX
- Linux CLI
- Bash

## Features

- Installed and configured Datadog Agent
- Configured NGINX integration
- Enabled infrastructure monitoring
- Created CPU, Memory, Disk and Host monitors
- Enabled log collection
- Configured NGINX access and error logs
- Verified logs using Datadog Logs Explorer
- Created Log Monitor for HTTP errors

## Project Structure

```
Datadog-NGINX-Monitoring/
│
├── README.md
├── commands/
│   └── setup.md
├── configs/
│   ├── conf.yaml
│   └── datadog.yaml (API key removed)
└── screenshots/
```

## Monitoring Workflow

```
NGINX
   │
   ▼
Access & Error Logs
   │
   ▼
Datadog Agent
   │
   ▼
Datadog Platform
   │
   ├── Dashboards
   ├── Infrastructure Monitoring
   ├── Logs Explorer
   └── Alerts
```

## Screenshots

Add screenshots of:

screenshots/nginx intigation 3.png screenshots/test log.png screenshots/cpu-monitor.png screenshots/custom monitoring.png screenshots/Dashboard.png screenshots/logs.png screenshots/nginx intigation 1.png screenshots/nginx intigation 2.png

## Learning Outcomes

- Infrastructure Monitoring
- Log Monitoring
- Alert Creation
- NGINX Monitoring
- Linux Administration
- Datadog Integration