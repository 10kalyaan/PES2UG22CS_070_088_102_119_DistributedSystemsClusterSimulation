# Cluster Simulation Framework

![Python](https://img.shields.io/badge/Python-3.9+-3776ab?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0+-000000?style=for-the-badge&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-20.0+-2496ed?style=for-the-badge&logo=docker&logoColor=white)

**Web-based Kubernetes-inspired cluster simulation with dynamic scheduling and fault tolerance**

---

## Features

- **Dynamic Node Management** - Add/remove compute nodes with configurable CPU cores
- **Multiple Scheduling Algorithms** - First Fit, Best Fit, and Worst Fit pod placement
- **Health Monitoring** - Real-time heartbeat tracking with automatic failure detection
- **Fault Tolerance** - Automatic pod rescheduling when nodes fail
- **Live Visualization** - Interactive cluster dashboard with real-time updates
- **Container Integration** - Docker-backed node simulation with actual containers

---

## Quick Start

### Prerequisites
- Docker & Docker Compose

### Setup & Run

1. **Start the Application**
```bash
   docker-compose up --build
```
2. **Access the Dashboard**
```bash
   Open http://localhost:5000 in your browser
```
3. **Create Your Cluster**
   - Add nodes with different CPU configurations
   - Launch pods with varying resource requirements  
   - Watch scheduling algorithms in action
   - Simulate node failures by stopping containers
---
## Architecture

- **Frontend**: Bootstrap 5 dashboard with real-time updates
- **Backend**: Flask REST API with scheduling algorithms
- **Runtime**: Docker containers simulate cluster nodes
- **Monitoring**: Heartbeat system with automatic failover
---
