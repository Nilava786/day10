# day10

# DEVOPS INTERNSHIP – TASK 10

## Docker Volumes & Networking

---

## 📌 Overview

This repository contains the complete implementation of **Task 10: Docker Volumes & Networking** as part of the DevOps Internship program.

The objective of this task is to understand:

* Why containers lose data by default
* How Docker **volumes** solve data persistence problems
* How Docker **networks** enable secure container-to-container communication

All steps are executed using Docker CLI and verified practically.

---

## 🎯 Objectives

* Demonstrate container data loss without volumes
* Create and attach Docker volumes
* Prove data persistence after container deletion
* Create a custom Docker bridge network
* Enable communication between containers using network aliases
* Inspect Docker volumes and networks

---

## 🛠 Tools & Technologies

* Docker Engine
* BusyBox
* Nginx
* Windows / Linux (WSL2 supported)

---

## 🔹 Part 1: Docker Volumes (Data Persistence)

### 🔸 Problem Statement

By default, data written inside a Docker container is lost when the container is removed. This is a major issue for applications like databases, logs, and uploads.

Docker volumes solve this by storing data outside the container lifecycle.

---

### Step 1: Create a Docker Volume

```bash
docker volume create app_data
```

Verify volume creation:

```bash
docker volume ls
```

---

### Step 2: Attach Volume to a Container

Run a BusyBox container with the volume mounted:

```bash
docker run -it --name volume-test \
-v app_data:/data busybox sh
```

Inside the container, create a file:

```sh
echo "Hello from Docker Volume" > /data/message.txt
exit
```

---

### Step 3: Remove the Container

```bash
docker rm volume-test
```

At this stage, the container is deleted but the volume still exists.

---

### Step 4: Reattach Volume to a New Container

```bash
docker run -it --rm \
-v app_data:/data busybox sh
```

Verify data persistence:

```sh
cat /data/message.txt
```

✅ Output confirms that data is preserved even after container deletion.

---

### Step 5: Inspect the Volume

```bash
docker volume inspect app_data
```

This shows the mount location and confirms Docker-managed storage.

---

## 🔹 Part 2: Docker Networking (Container Communication)

### 🔸 Concept

Docker networks allow containers to communicate with each other securely. A **custom bridge network** provides automatic DNS resolution and isolation.

---

### Step 1: Create a Custom Docker Network

```bash
docker network create app_network
```

Verify:

```bash
docker network ls
```

---

### Step 2: Run Web Container (Nginx)

```bash
docker run -d --name web \
--network app_network \
--network-alias webapp \
nginx
```

This container acts as a web server.

---

### Step 3: Run Client Container

```bash
docker run -it --rm \
--network app_network busybox sh
```

Inside the container:

```sh
ping webapp
wget -qO- http://webapp
```

✅ Successful response confirms container-to-container communication using network alias.

---

### Step 4: Inspect Network

```bash
docker network inspect app_network
```

This displays connected containers, IP addresses, and network configuration.

---

## 🧪 Verification & Proof

* Docker volume persisted data after container deletion
* Containers communicated successfully via custom network
* Network alias worked as internal DNS

---

## 🧠 Interview Questions & Answers

### Why Docker volumes?

To persist data independently of container lifecycle.

### Types of Docker networks?

* Bridge
* Host
* None
* Overlay
* Macvlan

### Bridge vs Host network?

* **Bridge**: Isolated, secure, recommended
* **Host**: Uses host network directly

### How does data persist in Docker?

Volumes store data outside containers and are managed by Docker.

### When should volumes be used?

Databases, logs, application uploads, shared container data.

---

✅ **Task 10 completed successfully**
