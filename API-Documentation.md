# REST API Documentation

Base URL: `http://localhost:5000/api`

---

## 1. Equipment Management

### `GET /equipment`
* **Description**: Retrieve all campus hardware assets and current availability status.
* **Response**:
```json
[
  {
    "_id": "67175a10e82f1b0012345678",
    "name": "Digital Oscilloscope",
    "category": "Lab Gear",
    "totalQuantity": 5,
    "availableQuantity": 3,
    "status": "Available"
  }
]