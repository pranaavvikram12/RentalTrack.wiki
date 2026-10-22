# Viva Voice Local Setup & Execution Guide

Follow these steps to run the live application during your examination/demo.

---

## Step 1: Start Backend Server
```cmd
cd A:\campuseqip\backend
npm run dev
Confirm server outputs: Server running on http://localhost:5000
Step 2: Start Frontend Application

cd A:\campuseqip\frontend
npm run dev
Confirm Vite outputs: Local: http://localhost:5173

Step 3: Demonstration Checklist for Viva
Open http://localhost:5173 in Google Chrome.

1. Demonstrate Equipment Checkout and point out the generated QR Gate Pass.
2. Trigger the Camera Capture Module (CameraCapture.jsx) to simulate return verification and defect scoring.
3.Click Export PDF to show the instant client-side jsPDF audit report generation.


### How to Create These Pages on GitHub Wiki:
1. Go to your repository page: `[https://github.com/pranaavvikram12/RentalTrack](https://github.com/pranaavvikram12/RentalTrack)`
2. Click on the **"Wiki"** tab near the top right menu.
3. Click **"Create the first page"** (or **"New Page"**).
4. Enter the **Page Title** (e.g., `Home`, `System Architecture`, etc.).
5. Paste the markdown content provided above for that page.
6. Click **"Save Page"**.