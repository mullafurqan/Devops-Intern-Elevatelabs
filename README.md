# 🧠 TASK 7: Monitor System Resources Using Netdata

## 🎯 Objective
Install **Netdata** using **Docker** and visualize real-time **system and application performance metrics** such as CPU, Memory, Disk, and Docker container usage.

## 🧰 Tools Used
- 🐳 Docker Desktop
- 🧩 Netdata (open-source monitoring tool)
- 💻 WSL2 Ubuntu

## ⚙️ Step-by-Step Guide

### 1️⃣ Prerequisites
- Install **Docker Desktop** on Windows  
- Enable **WSL Integration** for your Ubuntu distro:  
  ```
  Docker Desktop → Settings → Resources → WSL Integration → Enable for Ubuntu
  ```

### 2️⃣ Open WSL (Ubuntu)
Open Ubuntu terminal from Start Menu and verify Docker is running:
```bash
docker ps
```
If Docker works, continue ✅  
If not, enable WSL integration from Docker Desktop.

### 3️⃣ Run Netdata Container
Run the following command:
```bash
docker run -d --name=netdata \
  -p 19999:19999 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  -v netdataconfig:/etc/netdata:ro \
  -v netdatalib:/var/lib/netdata \
  -v netdatalogs:/var/log/netdata \
  --cap-add=SYS_PTRACE \
  --restart unless-stopped \
  netdata/netdata
```
Check if it’s running:
```bash
docker ps
```
Expected output:
```
netdata/netdata   "/usr/sbin/run.sh"   0.0.0.0:19999->19999/tcp   netdata
```

### 4️⃣ Access the Dashboard
Open your browser and go to:
```
http://localhost:19999
```
You will see a detailed dashboard with:
- CPU Usage  
- Memory Consumption  
- Disk I/O  
- Network Traffic  
- Docker Containers  

### 5️⃣ (Optional) Stress Test the System
To visualize live performance spikes, run:
```bash
docker run --rm --name=stress --pull always alpine/stress-ng --cpu 2 --timeout 60s
```
This will increase CPU usage for 60 seconds, visible in Netdata charts.

### 6️⃣ Stop and Remove Netdata
To stop or delete the container:
```bash
docker stop netdata
docker rm netdata
```

## 📂 Logs & Alerts
- Logs stored in: `/var/log/netdata`  
- Alerts and notifications can be viewed under **Health → Alarms** in the dashboard.

## 🧾 Outcome
✅ Installed **Netdata** using Docker  
✅ Monitored **CPU, Memory, Disk, Network, and Docker Containers**  
✅ Understood lightweight, real-time monitoring for servers and applications  

## 🖼️ Screenshot
_Add your dashboard screenshot below:_
![Netdata Dashboard](./screenshot.png)

## 👨‍💻 Author
**Furqan Mulla**  
DevOps Intern — *Elevate Labs*
