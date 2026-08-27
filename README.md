# 📡 EcaBookshop - Service Registry Microservice (`ecabookshop-service-registry`)

---

## 📌 Repository Information & Metadata

* **Student Name:** Sainsa Rethmi Thennakoon
* **Student Number:** 241722038
* **Slack Handle:** Rethmi Thennakoon
* **GCP Project ID:** `ecabookshop-app-2026`
* **Repository Role:** Service Discovery Server (Spring Cloud Netflix Eureka)
* **Default Port:** `9001`
* **GCP Deployment Target:** Managed Instance Group `mig-platform` (`http://34.146.226.169:9001` / `http://35.194.117.100:9001`)
 
---

## 📖 Project Description

The **Service Registry** is the central discovery backbone of the ECA Bookshop microservices architecture. Built using **Spring Cloud Netflix Eureka Server**, it acts as a phonebook for all distributed microservices.

Each microservice in the system (API Gateway, Customer Service, Book Service, Order Service, Config Server) automatically registers its IP, port, and health status with Eureka at startup. This enables the API Gateway to route traffic dynamically without hardcoded host addresses, ensuring high availability, fault tolerance, and elastic scalability.

### 🌟 Key Responsibilities
* **Dynamic Service Registration:** Listens for microservice heartbeat registrations.
* **Health & Liveness Tracking:** Detects failed microservice instances and removes dead nodes.
* **Client-Side Load Balancing:** Supplies current instance lists to Spring Cloud Gateway and inter-service Feign/WebClient calls.
* **Web Dashboard:** Provides a real-time web UI showing all active registered instances and system status.

---

## 🛠️ Technology Stack

| Technology | Version | Purpose |
| :--- | :--- | :--- |
| **Java Platform** | OpenJDK `25` | Java Runtime Environment |
| **Spring Boot** | `3.4.1` | Base Application Framework |
| **Netflix Eureka Server** | `2024.0.0` | Service Discovery & Registry Server |
| **Spring Cloud Config Client** | `2024.0.0` | Configuration Client (Port 9000) |
| **Maven** | `3.9+` | Build & Dependency Management |

---

## 📋 Registered Microservices Matrix

When all services are running, the Eureka Server tracks the following applications:

| Application Name | Registered Port | Managed Instance Group | Description |
| :--- | :--- | :--- | :--- |
| `SERVICE-REGISTRY` | `9001` | `mig-platform` | Eureka Discovery Server itself |
| `CONFIG-SERVER` | `9000` | `mig-platform` | Centralized Configuration Server |
| `API-GATEWAY` | `7000` | `mig-platform` | Ingress Routing & Reverse Proxy |
| `CUSTOMER-SERVICE` | `8000` | `mig-services` | Customer Identity & GCS Image Service |
| `BOOK-SERVICE` | `8001` | `mig-services` | MongoDB Book Inventory Service |
| `ORDER-SERVICE` | `8002` | `mig-services` | MySQL Transactional Order Service |

---

## 🚀 Setup & Getting Started Instructions

### Prerequisites
* **Java Development Kit (JDK):** `Java 21+` (Java 25 recommended)
* **Apache Maven:** `3.9+`
* **Dependencies Running:** Config Server (`ecabookshop-config-server`) on `http://localhost:9000`

### 1. Clone the Repository
```bash
git clone https://github.com/Rethmi/ecabookshop-service-registry.git
cd ecabookshop-service-registry
```

### 2. Build the Service Registry
```bash
mvn clean package -DskipTests
```

### 3. Run the Service Registry
```bash
java -jar target/service-registry-1.0.0.jar
```
*The Eureka Server starts on port `9001`.*

### 4. Access the Eureka Dashboard
Open your browser and navigate to: **[http://localhost:9001](http://localhost:9001)**  
*(On GCP Cloud, access via `http://34.146.226.169:9001` or `http://35.194.117.100:9001`).*

---

## 🔗 Related Repositories

* **Platform Super Repo:** [ecabookshop-platform](https://github.com/Rethmi/ecabookshop-platform)
* **Config Server:** [ecabookshop-config-server](https://github.com/Rethmi/ecabookshop-config-server)
* **API Gateway:** [ecabookshop-api-gateway](https://github.com/Rethmi/ecabookshop-api-gateway)
* **Services Super Repo:** [ecabookshop-services](https://github.com/Rethmi/ecabookshop-services)
* **Frontend Web App:** [ecabookshop-web](https://github.com/Rethmi/ecabookshop-web)
