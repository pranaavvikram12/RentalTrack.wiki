# System Architecture & Data Flow

CampusEquip is built following a decoupled client-server architecture using the **MERN (MongoDB, Express.js, React, Node.js)** stack.

---

## High-Level Data Flow

1. **User Request**: The student/admin interacts with the responsive React single-page application (SPA).
2. **HTTP / REST Layer**: Axios/Fetch calls send asynchronous JSON requests over HTTP/HTTPS to the Express backend.
3. **Business Logic & Controller Layer**: Express routes handle request validation, authentication checks, and feature processing.
4. **Database Layer**: Mongoose ORM translates models into queries sent to the MongoDB database.
5. **AI Vision Log Engine**: Image payloads (Base64) captured via the web UI (`CameraCapture.jsx`) are evaluated against defect benchmark thresholds for automated condition logging.

---

## Repository Structure
- `frontend/`: React components, custom hooks, and UI assets managed by Vite.
- `backend/`: Express server logic, database connectivity, and REST endpoints.