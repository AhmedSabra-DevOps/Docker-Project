# Docker-Project
# Docker-Project
# 🚀 SecureScale Task Manager: Production-Ready Microservices Stack

## 📌 Project Overview
This project demonstrates a robust, scalable, and secure infrastructure for a **Task Manager** application. It leverages a **Microservices Architecture** managed by **Docker Compose**, featuring load balancing, automated security (SSL/HTTPS), and persistent data storage.

The primary goal of this project was to move beyond simple containerization into building a production-grade environment that prioritizes security, performance, and high availability.

---

## 🏗️ Architecture & Services
The stack consists of **5 interconnected services** working in harmony:

1.  **Nginx (Load Balancer & Reverse Proxy):** * Acts as the gateway for all traffic.
    * Implements **SSL (HTTPS)** termination.
    * Distributes traffic between multiple application instances.
2.  **Flask Web App (x2 Instances):** * Two scalable instances (`flask1`, `flask2`) to handle high traffic.
    * Built using **Multi-stage Dockerfiles** for minimal image size.
    * Runs as a **Non-root user** for enhanced security.
3.  **PostgreSQL (Database):**
    * Reliable persistent storage for all user tasks.
    * Secured with environment variables and named volumes.
4.  **Redis (Caching Layer):**
    * High-performance in-memory data store to speed up API responses and reduce DB load.

---

## 🛠️ Key Technical Features
* **Multi-Stage Build:** Optimized Docker images, reducing the final footprint significantly.
* **Security First:** * Automated HTTP to HTTPS redirection.
    * Non-root execution for application containers.
    * Secrets management via `.env` files (excluded from version control).
* **Healthchecks:** Custom health monitoring for all services to ensure traffic is only routed to "Healthy" containers.
* **Load Balancing:** Uses the `least_conn` algorithm in Nginx to balance requests efficiently.

---

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/AhmedSabra-DevOps/Docker-Project.git](https://github.com/AhmedSabra-DevOps/Docker-Project.git)
cd Docker-Project
