# Day 7 - Dockerized App Monitoring with Netdata

## Project Overview
In this task, I deployed three pre-built application containers from my Docker Hub repository and monitored their performance in real time using Netdata.  
The goal was to run all apps, monitor their CPU, memory, disk, and network usage, and document the process with screenshots of the Netdata dashboard.

---

## Step-by-Step Process

### 1. Pulling Application Images
First, I pulled the required Docker images from my Docker Hub account:

docker pull harshilkumar/java-app<br>
docker pull harshilkumar/node-app<br>
docker pull harshilkumar/el-t1-node-app

---

### 2. Running Application Containers
I started each application container in detached mode:

docker run -d --name=java-app harshilkumar/java-app<br>
docker run -d --name=node-app harshilkumar/node-app<br>
docker run -d --name=el-t1-node-app harshilkumar/el-t1-node-app


If an application required port access, I could map it using:
-p host_port:container_port

---

### 3. Running Netdata for Monitoring
To monitor Docker containers, I ran Netdata as a container with the necessary mounts and privileges:

docker run -d --name=netdata<br>
-p 19999:19999<br>
-v /var/lib/docker/containers:/var/lib/docker/containers:ro<br>
-v /var/run/docker.sock:/var/run/docker.sock:ro<br>
-v /sys/fs/cgroup:/host/sys/fs/cgroup:ro<br>
--cap-add SYS_PTRACE<br>
--security-opt apparmor=unconfined<br>
--pid=host<br>
netdata/netdata

**Explanation of key flags:**
- `-p 19999:19999` – Exposes Netdata’s web dashboard on port 19999<br>
- `-v /var/lib/docker/containers` and `-v /var/run/docker.sock` – Allows Netdata to read Docker metadata<br>
- `-v /sys/fs/cgroup` – Provides cgroup stats for container resource monitoring<br>
- `--pid=host` – Lets Netdata see host process IDs<br>
- `--cap-add SYS_PTRACE` and `--security-opt apparmor=unconfined` – Grants required privileges for monitoring

---

### 4. Accessing the Netdata Dashboard
Once Netdata was running, I accessed the dashboard via:

- Local: `http://localhost:19999`<br>
- Remote server: `http://<server-ip>:19999`<br>

Here I could see:<br>
- System-wide metrics (CPU, memory, I/O, network)<br>
- Docker container metrics for each app<br>
- Alarms and historical trends

---

### 5. Ensuring All Containers Are Detected

If Netdata did not show my containers right away:<br>
1. I confirmed my app containers were running:<br>
docker ps

2. If Netdata was started before apps, I restarted it:<br>
docker restart netdata

3. This refreshed Netdata to detect and show all running containers with their respective metrics.

---

### 6. Observations

From the Netdata dashboard, I could monitor:<br>
- CPU usage per container<br>
- Memory usage<br>
- Disk I/O<br>
- Network traffic<br>
- Docker container states (running, stopped, exited)

These real-time insights allowed me to evaluate application performance and detect potential bottlenecks.

---

## Repository Structure

.<br>
├── README.md # Documentation of this task<br>
└── screenshots/ # Folder to store dashboard screenshots<br>


---

## Output

Below are the screenshots of the Netdata dashboard monitoring all three app containers:

 ![alt text](<Screenshot 2025-08-14 105408.png>) ![alt text](<Screenshot 2025-08-14 105449.png>) ![alt text](<Screenshot 2025-08-14 105504.png>) ![alt text](<Screenshot 2025-08-14 110349.png>) ![alt text](<Screenshot 2025-08-14 111153.png>) ![alt text](<Screenshot 2025-08-14 111440.png>) ![alt text](<Screenshot 2025-08-14 112032.png>) ![alt text](<Screenshot 2025-08-14 112113.png>) ![alt text](<Screenshot 2025-08-14 112142.png>) ![alt text](<Screenshot 2025-08-14 112204.png>) ![alt text](<Screenshot 2025-08-14 112440.png>)![alt text](<Screenshot 2025-08-14 112518.png>)

---

## Conclusion

By following these steps, I successfully:<br>
- Pulled and ran three application containers<br>
- Deployed Netdata for system and Docker monitoring<br>
- Verified container performance with live metrics<br>
- Collected visual evidence using the dashboard<br>