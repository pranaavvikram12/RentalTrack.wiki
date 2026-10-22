# Key Features & Implementation Details

## 1. AI-Driven Damage Detection
- **Component**: `CameraCapture.jsx`
- **Functionality**: Captures real-time camera frames during returns to analyze surface defects against baseline scores.
- **Outcome**: Automatically flags items exceeding the defect tolerance threshold as "Maintenance Required".

---

## 2. QR Code Gate Pass
- **Functionality**: Encodes transaction token IDs into QR codes upon successful rental checkout.
- **Usage**: Scanned at campus security checkpoints to verify checkout authority and expected return timestamps.

---

## 3. jsPDF Audit Report Generator
- **Library**: `jsPDF`
- **Functionality**: Exports formatted printable PDF reports containing equipment usage histories, defect ratios, and active loan statuses directly from the browser without server rendering overhead.