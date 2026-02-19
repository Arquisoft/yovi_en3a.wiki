# Architecture Overview

## Services

### Gateway Service
The **Gateway Service** is the central communication hub of the system. It acts as the entry point for all frontend requests and is responsible for routing and orchestrating calls to the different backend modules.

**Responsibilities:**
- Route incoming requests to the appropriate backend modules
- Aggregate and forward responses back to the frontend
- Manage authentication and authorization at the edge

---

### Game Controller Service
The **Game Controller Service** is a Node.js microservice responsible for managing the state of the game. It is invoked by the Gateway Service and communicates directly with the **GameY** module.

**Responsibilities:**
- Receive game-related requests forwarded by the Gateway
- Interact with the GameY module to manage game sessions, state, and events
- Return game board updated

**Tech stack:** Node.js

---

## Communication Flow
```
Frontend
   │
   ▼
Gateway Service
   │
   ├──► Game Controller Service ──► GameY Module
   │
   └──► (Other backend modules...)
```

---

## Module Relationships

| Service               | Communicates With         | Role                          |
|-----------------------|---------------------------|-------------------------------|
| Gateway Service       | Frontend, all backend modules | Central router & API gateway |
| Game Controller       | GameY Module              | Game management               |
| GameY Module          | Game Controller           | Core game logic               |