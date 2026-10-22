# Database Schemas (MongoDB / Mongoose)

---

## 1. Equipment Schema (`Equipment.js`)
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Name of equipment (e.g., Oscilloscope) |
| `category` | String | Classification (Lab Gear, Sensors, Laptops) |
| `qrCodeId` | String | Unique string identifier for QR matching |
| `totalQuantity` | Number | Total unit count owned by campus |
| `availableQuantity` | Number | Units currently available in store |
| `status` | String | `Available`, `In Use`, `Maintenance`, `Damaged` |

---

## 2. Rental Schema (`Rental.js`)
| Field | Type | Description |
| :--- | :--- | :--- |
| `userId` | String | Student ID or Register Number |
| `equipmentId` | ObjectId | Reference to `Equipment` model |
| `issueDate` | Date | Timestamp of checkout |
| `expectedReturnDate` | Date | Due timestamp |
| `inspectionStatus` | Object | Stores `defectScore`, `passedAI`, and image metadata |
| `status` | String | `Active`, `Returned`, `Overdue`, `Flagged` |