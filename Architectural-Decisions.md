# Architectural Decisions

This section documents the main architectural decisions taken for the project, including system structure, components, and database selection.

---

### 1. Context

The system is designed as a multi-component distributed application with clearly separated responsibilities:

- A web-based user interface (Frontend)
- A Gateway acting as an intermediary layer
- A backend Users service for user management
- A GameY service responsible for game logic and bot behavior

The introduction of a **Gateway component** ensures that the frontend does not communicate directly with internal services, improving security, flexibility, and maintainability.

---

### 2. Architectural Overview

The project follows a **layered, component-based distributed architecture**.

Each component runs independently and communicates through HTTP-based REST APIs.

High-level architecture:


Layer responsibilities:

- **Presentation Layer →** Frontend  
- **Gateway Layer →** API Gateway / Facade between UI and backend services  
- **Business Logic Layer →** Users Service  
- **Game Logic Layer →** GameY Service (Rust)

The Gateway centralizes access to internal services and acts as a single entry point for the frontend.

---

### 3. Project Components

---

#### 3.1 Frontend – Web Application

**Technologies:** React, Vite, TypeScript  

**Responsibilities:**

- Rendering the user interface
- Managing user interactions
- Sending HTTP requests to the Gateway
- Handling responses and updating UI state

The frontend acts purely as a presentation layer and does not contain core business logic.

---

#### 3.2 Gateway – Interface Layer

**Technologies:** Node.js, Express  

**Responsibilities:**

- Acting as a single entry point for the frontend
- Routing incoming requests to the appropriate backend service
- Abstracting internal service structure from the frontend

The Gateway acts as a **facade** that decouples the UI from internal services.  
This design allows internal services (Users and GameY) to evolve without impacting the frontend directly.

---

#### 3.3 Backend – Users Service

**Technologies:** Node.js, Express  

**Responsibilities:**

- Handling user-related operations
- Managing server-side validation
- Implementing business logic related to users

The Users Service encapsulates user domain logic and remains isolated from direct frontend access.

---

#### 3.4 GameY Service – Game Logic Engine

**Technologies:** Rust (Cargo ecosystem)  

**Responsibilities:**

- Implementing core game logic
- Managing game state
- Providing bot functionality 


---

### 4. Database Decision

**Chosen Database:** MongoDB

---

