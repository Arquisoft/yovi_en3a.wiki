# Architecture Decisions
This document summarizes the key architectural decisions made for the project, including their context, status, and consequences.

## 1) Backend Decisions
### 1.1) Use Node.js with Express for Microservices
**Status:** Accepted ✅

#### Context
The project required a lightweight and flexible framework for backend microservices.
Node.js and Express were selected due to:
* Simplicity and minimal setup
* Strong JavaScript ecosystem
* Seamless integration with Docker and GitHub Actions

#### Decision
Use **Node.js with Express** for all backend microservices:
* Gateway
* Users
* Game Manager

#### Consequences
* Simplified CI/CD and deployment
* Unified tech stack
* Requires JavaScript proficiency across the team



## 2) Infrastructure & Deployment Decisions
### 2.1) Use Docker for Microservices
**Status:** Accepted ✅
#### Context
A containerized solution was required to ensure portability and environment consistency.

#### Decision
* Containerize all microservices
* Manage them using a single docker-compose.yml file

#### Consequences
* Consistent environments (development & production)
* Easy deployment
* Additional complexity in Docker networking and configuration

### 2.2) Use a Single MongoDB Container for All Microservices
**Status:** Accepted ✅
#### Context
Multiple microservices required database access. Instead of deploying one MongoDB container per service, a shared container was chosen.

#### Decision
* Deploy one MongoDB container
* Use separate databases inside it:
* * usersdb
* * gamesdb

#### Consequences
* Reduced infrastructure overhead
* Lower resource consumption
* Requires strict database access separation

### 2.3) Expose Only Gateway and Webapp Ports
**Status:** Accepted ✅
#### Context
Exposing all microservice ports increases security risks and allows bypassing internal routing.

#### Decision
Only expose externally:
* 8080 → Webapp
* 8000 → Gateway

All other services communicate internally via Docker network `monitor-net`.

#### Consequences
* Improved security
* Prevents bypassing the gateway
* All traffic must flow through the gateway

## 3) Architecture & Code Organization Decisions
### 3.1) Use a Gateway as Single Entry Point
**Status:** Accepted ✅

#### Context
Clients required a single entry point to access backend services.

#### Decision
Implement a Gateway Service (port 8000) that proxies requests to:
* Users (3000) — generic proxy via /api/users
* Game Manager (5000) — generic proxy via /api/game-manager
* Gamey (4000) — specific endpoint only: POST /api/gamey/play

#### Consequences
* Simplified client-side communication
* Centralized routing and security
* Potential single point of failure (careful)

### 3.2) Use Internal Docker Network for Microservice Communication
**Status:** Accepted ✅
#### Context
Microservices must communicate securely without exposing internal ports.

#### Decision
Use shared Docker network `monitor-net` and reference services by service name as hostnames.

#### Consequences
* Secure internal communication
* Cleaner configuration
* All services must be connected to the same network

## 4) Database Decisions
### 4.1) Use MongoDB with Mongoose
**Status:** Accepted ✅

#### Context
The system required a flexible document-based database aligned with JSON and YEN notation.

#### Decision
* Use **MongoDB** as the primary database
* Use **Mongoose** for schema modeling and validation

#### Consequences
* Flexible schema design
* Strong integration with Node.js
* Careful schema design required to avoid refactoring

### 4.2) Separate Databases per Microservice
**Status:** Accepted ✅
#### Context
Each microservice should have an isolated data store following microservice principles.

#### Decision
Within the same MongoDB container:
* `usersdb` → Users Service
* `gamesdb` → Game Manager Service

#### Consequences
* Logical data isolation
* Reduced infrastructure cost
* Requires disciplined data ownership

## 5) Security Decisions
### 5.1) Use JWT for Session Management
**Status:** Accepted ✅

#### Context
A stateless authentication mechanism was required across microservices.

#### Decision
* Use JWT tokens generated at login
* Token expiration: **24 hours**

#### Consequences
* Stateless authentication
* Scalable across distributed services
* Requires secure storage and expiration handling

### 5.2) Use bcrypt for Password Encryption
**Status:** Accepted ✅

#### Context
Storing plain text passwords presents a critical security risk.

#### Decision
Use `bcrypt` to hash all user passwords before storing them in MongoDB.

#### Consequences
* Strong credential protection
* Slight computational overhead during authentication

### 5.3) Move JWT Secret to Environment Variables
**Status:** Accepted ✅ 12/03/2026

#### Context
The JWT secret was initially hardcoded, posing a security risk.

#### Proposed Decision
* Move the JWT secret to `.env`
* Inject it via `docker-compose.yml`

#### Consequences
* Improved credential security
* Requires secure management of the .env file


## 6) Testing Decisions
### 6.1) Use Vitest and Supertest
**Status:** Accepted ✅

#### Context
The JavaScript stack required a modern and efficient testing framework.

#### Decision
* Use **Vitest** for unit testing
* Use **Supertest** for HTTP endpoint testing

#### Consequences
* Increased code reliability
* Faster debugging
* Requires consistent testing standards across services



## 7) Infrastructure & Security Decisions

### 7.1) Use DuckDNS + Certbot for HTTPS

**Status:** Accepted ✅

#### Context
The application needed to be served over HTTPS for security. The Azure VM only has a public IP, with no built-in domain or certificate management.

#### Decision
* Use DuckDNS as a free dynamic DNS provider to assign a domain (yovi-en3a.duckdns.org) to the Azure VM's public IP. 
* Use Certbot (Let's Encrypt) to issue and renew SSL certificates automatically. 
* An Nginx instance running directly on the VM (outside Docker) handles SSL termination and reverse proxies HTTPS traffic to the Docker containers over HTTP internally.

#### Consequences

* HTTPS enabled at no cost using Let's Encrypt certificates
* SSL termination is handled at the VM level, keeping containers simple
* Certificates auto-renew via Certbot
* The DuckDNS domain must be kept active; if it expires the application becomes unreachable
* The VITE_API_URL in the webapp build must match the DuckDNS domain

## 8) Design Pattern Decisions

### 8.1) Use Strategy Pattern for Bot Implementation

**Status:** Accepted ✅

#### Context
The game required multiple bot opponents with different difficulty levels and play styles. A flexible design was needed to add new bots without modifying existing code.

#### Decision
Implement the Strategy Pattern using a YBot trait as a common interface. Each bot (random_bot, beginner_bot, medium_bot) implements this trait independently and is registered in a YBotRegistry. The bot is selected at game creation time via botId.

#### Consequences

* New bot strategies can be added without modifying existing code (Open/Closed Principle)
* Bots are fully interchangeable at runtime
* Clear separation between game logic and bot strategy
* Each bot can be tested independently
