# 📚 BookVerse - Intelligent Book Social Network

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.2-green)
![Angular](https://img.shields.io/badge/Angular-16-red)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED)

**BookVerse** is a modern, full-stack social network for book enthusiasts, built with an **AI-first** approach. It combines a robust **Spring Boot** backend, a dynamic **Angular** frontend, and advanced Machine Learning capabilities using **LightFM** and **Spring AI** to deliver personalized book recommendations and intelligent search.

---

## 🚀 Key Features

*   **🔐 Secure Authentication**: Enterprise-grade security using **Keycloak** (OAuth2/OIDC) and **Spring Security 6**.
*   **🤖 AI-Powered Recommendations**: Hybrid recommendation engine using **LightFM** (Python) to suggest books based on user interactions.
*   **🧠 Semantic Search**: Intelligent vector-based search using **Spring AI** and **PostgreSQL (pgvector)**.
*   **📧 Email System**: Automated email notifications using **MailDev** for testing.
*   **🐳 Containerized Architecture**: Fully dockerized services for easy deployment.
*   **🎨 Modern UI**: Responsive and interactive interface built with **Angular 16** and **Bootstrap 5**.
*   **📄 API Documentation**: Comprehensive OpenAPI/Swagger documentation.

---

## 🏗️ Architecture

The system follows a microservices-inspired modular architecture:

**Backend Pipeline**
![Backend Pipeline](screenshots/be-pipeline.png)

**Security Architecture**
![Security](screenshots/security.png)

### Technology Stack

*   **Backend**: Java 17, Spring Boot 3, Spring Data JPA, Spring AI.
*   **Frontend**: Angular 16, TypeScript, Bootstrap.
*   **Machine Learning**: Python 3, Flask, LightFM, Scikit-learn.
*   **Database**: PostgreSQL 16 (Relational + Vector Store).
*   **Identity Provider**: Keycloak.
*   **Tools**: Docker, Maven, Lombok, Swalager.

---

## 🛠️ Getting Started

Follow these steps to set up the project locally.

### Prerequisites

*   **Java 17** SDK
*   **Node.js** (v18+) and **npm**
*   **Docker** and **Docker Compose**
*   **Python 3.10+** (Optional, if running ML service locally without Docker)

### 1. Clone the Repository

```bash
git clone https://github.com/MayssaBenAmmar/BookVerse.git
cd BookVerse
```

### 2. Start Infrastructure Services

Use Docker Compose to spin up the database, authentication server, mail server, and recommendation API.

```bash
docker-compose up -d
```
*Wait for a few minutes for Keycloak and Postgres to initialize.*

### 3. Backend Setup (Spring Boot)

Open a new terminal in the root directory:

```bash
# Clean and install dependencies
./mvnw clean install

# Run the application
./mvnw spring-boot:run
```
*The backend will start on `http://localhost:8088`*

### 4. Frontend Setup (Angular)

Open a new terminal and navigate to the UI folder:

```bash
cd book-network-ui

# Install dependencies
npm install

# Start the development server
npm start
```
*The frontend will start on `http://localhost:4200`*

---

## 📚 API Documentation

Once the backend is running, you can explore the REST API via Swagger UI:

👉 **[http://localhost:8088/swagger-ui/index.html](http://localhost:8088/swagger-ui/index.html)**

---

## 🧠 AI & Machine Learning

This project features a dedicated **Recommender System**:
*   The **Python Service** (located in `lightfm-api/`) trains a **LightFM** model on user interactions.
*   It exposes a REST endpoint (`/recommend`) that the Spring Boot backend consumes to serve personalized feeds.

---

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
