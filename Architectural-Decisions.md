# 📝 Architectural Decision Records

This section documents the strategic decisions made during the development of the project. We follow the [ADR (Architectural Decision Record)](https://adr.github.io/) standard to provide context, rationale, and consequences for each major technical choice.

## 🚦 Status Legend
- [ ] ❓ **Proposed**: Under discussion.
- [x] 🟢 **Accepted**: Agreed upon and implemented.
- [ ] 🔴 **Rejected**: Considerered but not chosen.
- [ ] 🌱 **Superseded**: Replaced by a newer ADR.

---

## ADR-1. Distributed Component Architecture
- [x] 🟢 Accepted

### 📄 Context
The system needs to manage distinct responsibilities: user management and a complex game engine. A monolithic approach would hinder the ability to use different technologies for specific tasks (e.g., Rust for logic, Node for web) and prevent independent scaling.

### 💡 Decision
We adopted a **layered, component-based distributed architecture** consisting of four distinct parts: 
1. **Frontend** (React)
2. **Gateway** (Node/Express)
3. **Users Service** (Node/Express)
4. **GameY Service** (Rust)

### ⚖️ Consequences
* ✅ **Pro:** High modularity; services can evolve independently.
* ✅ **Pro:** Polyglot programming; uses the best tool for each specific job.
* ✅ **Pro:** Improved security; internal services are shielded behind the Gateway.
* ❌ **Con:** Increased deployment complexity across multiple services.

---

## ADR-2. API Gateway Pattern (Interface Layer)
- [x] 🟢 Accepted

### 📄 Context
The Frontend must interact with multiple backend services. Directly exposing internal services creates security risks and tightly couples the UI to internal infrastructure.

### 💡 Decision
We implemented a **Gateway Layer** (Node.js/Express) to act as a **Facade** and single entry point. The frontend communicates only with the Gateway, which then routes requests to the appropriate service.

### ⚖️ Consequences
* ✅ **Pro:** Decouples the UI from the internal microservice structure.
* ✅ **Pro:** Simplifies Frontend configuration (one API URL).
* ✅ **Pro:** Centralizes cross-cutting concerns like logging and routing.
* ❌ **Con:** Introduces a single point of failure if the Gateway crashes.

---

## ADR-3. Rust for Game Engine (GameY Service)
- [x] 🟢 Accepted

### 📄 Context
The core game logic and bot behaviors require high execution speed, low latency, and strict memory safety to ensure a competitive and smooth user experience.

### 💡 Decision
We chose **Rust (Cargo ecosystem)** for the GameY Service. This service handles all game state transitions and bot calculations.

### ⚖️ Consequences
* ✅ **Pro:** Exceptional performance and near-instant calculations.
* ✅ **Pro:** Memory safety prevents common runtime crashes found in other languages.
* ✅ **Pro:** Strong type system ensures game state consistency.
* ❌ **Con:** Steeper learning curve for team members new to Rust.

---

## ADR-4. DBMS Technology: MongoDB
- [x] 🟢 Accepted

### 📄 Context
The application needs to persist user data and game statistics. We require a database that scales easily and handles flexible data structures without complex migrations.

### 💡 Decision
We decided on **MongoDB** as our primary database management system.

### ⚖️ Consequences
* ✅ **Pro:** Flexible schema allows for quick iteration on user profiles.
* ✅ **Pro:** Native JSON support aligns perfectly with our Node.js services.
* ✅ **Pro:** Excellent horizontal scaling capabilities.
* ❌ **Con:** Lack of complex relational joins (requires careful application-level design).

---

## ADR-5. Containerization with Docker
- [x] 🟢 Accepted

### 📄 Context
With multiple services running on different runtimes (Node.js, Rust, MongoDB), ensuring environment consistency across developer machines and production is critical.

### 💡 Decision
We chose **Docker** to containerize every component. We use `docker-compose` to orchestrate the entire stack as a single unit.

### ⚖️ Consequences
* ✅ **Pro:** Environment parity; "it works on my machine" translates to production.
* ✅ **Pro:** Isolated runtimes; Node and Rust environments do not conflict.
* ✅ **Pro:** Fast onboarding; new developers can start the stack with one command.
* ❌ **Con:** Build times increase due to image creation processes.

---

## ADR-6. Cloud Infrastructure: Azure Virtual Machine
- [x] 🟢 Accepted

### 📄 Context
The application must be hosted on a reliable cloud provider to be accessible for external testing and evaluation.

### 💡 Decision
We chose to deploy the application on an **Azure Virtual Machine (VM)** running Ubuntu Linux. We use this instance to host our Docker containers.

### ⚖️ Consequences
* ✅ **Pro:** Full control over the server environment and firewall.
* ✅ **Pro:** Cost-effective for the current project scale.
* ✅ **Pro:** Reliable networking and high uptime provided by Microsoft Azure.
* ❌ **Con:** Requires manual maintenance (security patches, OS updates).

---

## ADR-X. <Template>
- [ ] ❓ Proposed

### 📄 Context
Description of the issue or motivation.

### 💡 Decision
The proposed change or technology.

### ⚖️ Consequences
* ✅ **Pro:** Benefit.
* ❌ **Con:** Drawback.