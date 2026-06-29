# Docker Networking

A beginner-friendly repository to learn and understand **Docker Networking** concepts with explanations, commands, and practical examples.

This repository is intended for students, DevOps beginners, and anyone preparing for Docker or DevOps interviews.

---

## 📚 Topics Covered

* Docker Networking Overview
* Bridge Network
* Custom Bridge Network
* Host Network
* Overlay Network
* Macvlan Network
* Docker Network Commands
* Container Communication
* Container-to-Host Communication

---

## 📂 Repository Structure

```
Docker-Networking/
│
├── README.md          # Repository overview
└── networking.md      # Docker networking concepts and examples
```

---

## 🚀 What is Docker Networking?

Docker Networking enables communication between:

* Container ↔ Container
* Container ↔ Host
* Container ↔ External Network

Every Docker container runs in an isolated environment. Docker provides different networking drivers to allow secure and efficient communication.

---

## 🌐 Docker Network Drivers

### 1. Bridge Network (Default)

* Default Docker network
* Used for communication between containers on the same host
* Each container receives its own IP address
* Uses a Linux bridge (`docker0`) and virtual Ethernet (veth) pairs

Example:

```bash
docker network ls
docker run -d nginx
```

---

### 2. Custom Bridge Network

A user-defined bridge network that provides:

* Automatic DNS resolution
* Better container isolation
* Easier container communication using container names

Example:

```bash
docker network create my-network

docker run -d --name web --network my-network nginx
docker run -it --name app --network my-network ubuntu
```

---

### 3. Host Network

The container shares the host's network namespace.

Characteristics:

* No separate container IP
* No port mapping required
* Better networking performance
* Less isolation

Example:

```bash
docker run --network host nginx
```

---

### 4. Overlay Network

Used in Docker Swarm to enable communication between containers running on different Docker hosts.

Example:

```bash
docker network create \
--driver overlay \
my-overlay
```

---

### 5. Macvlan Network

Allows a container to appear as a physical device on the network.

Useful when:

* Containers require their own MAC address
* Legacy applications expect physical network devices

---

## 🛠 Useful Docker Network Commands

List networks

```bash
docker network ls
```

Inspect a network

```bash
docker network inspect bridge
```

Create a bridge network

```bash
docker network create my-network
```

Connect a container to a network

```bash
docker network connect my-network container_name
```

Disconnect a container

```bash
docker network disconnect my-network container_name
```

Remove a network

```bash
docker network rm my-network
```

---

## 🎯 Learning Outcomes

After completing this repository, you will understand:

* Docker networking architecture
* How containers communicate
* How containers communicate with the host
* Bridge vs Host networking
* Custom bridge networking
* Overlay networking
* Macvlan networking
* Docker network commands
* Docker interview concepts

---

## 💻 Prerequisites

* Docker Desktop or Docker Engine
* Basic Linux commands
* Basic Docker knowledge

---

## 🤝 Contributions

Contributions, improvements, and suggestions are welcome.

Feel free to fork this repository and submit a pull request.

---

## ⭐ Support

If you found this repository helpful:

* ⭐ Star the repository
* 🍴 Fork it
* 📢 Share it with others learning Docker

---

## 📜 License

This project is available for educational and learning purposes.
