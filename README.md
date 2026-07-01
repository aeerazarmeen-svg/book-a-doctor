# Book a Doctor - MERN Healthcare Web Application

A full-stack, responsive, and secure healthcare booking system built using the MERN stack (MongoDB, Express, React, Node.js) with role-based dashboard workspaces for Patients, Doctors, and Administrators.

---

## Features By User Role

### 1. Patients Portal
- **Register & Log In**: Secure JWT authentication and session persistence.
- **Search & Filter**: Find doctors by name or filter them by medical department (specialization).
- **Consultation Booking**: Pick a date, choose an available time slot from the doctor's calendar, state booking symptoms, and upload previous medical reports.
- **Appointment Tracking**: View scheduled visits, check doctor remarks/notes, cancel bookings, or request reschedule dates.
- **Medical Vault**: Manage, upload, download, and delete personal medical records (PDF, PNG, JPG).
- **Notifications Bell**: Receive live updates for approved, rescheduled, or cancelled bookings.

### 2. Doctors Console
- **Profile Configuration**: Set consultation fees, years of experience, write a bio, and upload profile pictures.
- **Schedule Availability**: Toggle working days (e.g. Mon-Fri) and activate specific time slot hours.
- **Booking Audits**: View upcoming schedules with patient demographics (age, gender, blood group).
- **Status Workflows**: Accept pending requests, decline slots, or complete consultations by writing diagnoses and prescriptions.

### 3. Admin Dashboard
- **Aggregate Analytics**: Interactive cards and charts displaying total patients, doctors, scheduling ratios, and department bookings.
- **User Directory**: View detailed grids of patients/doctors, search by name/email, approve new doctor applications, or delete user accounts.
- **Specialty Manager**: Register, update, and manage clinic departments (Cardiology, Neurology, Pediatrics, etc.) with custom visual icons.

---

## Default Seed Credentials

We have provided a database seeder script to populate your local database with default accounts so you can log in and test immediately:

| Role | Email Address | Password | Details |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@gmail.com` | `admin123` | Can approve doctors, manage clinics, delete users. |
| **Patient** | `patient@gmail.com` | `patient123` | Pre-configured profile details. |
| **Doctor (Approved)** | `doctor1@gmail.com` | `doctor123` | Neurology department, slots pre-configured. |
| **Doctor (Pending)** | `doctor2@gmail.com` | `doctor123` | Cardiology department, needs Admin approval first. |

---

## Installation & Setup Instructions

Since you are running this project from scratch, follow these instructions to set it up:

### Prerequisites
Make sure you have the following installed on your machine:
1. **Node.js**: Download and install Node.js (version 18 or above recommended) from [Node.js Official Website](https://nodejs.org/).
2. **MongoDB**: Install MongoDB Community Server locally from [MongoDB Download Center](https://www.mongodb.com/try/download/community) and verify it is running on default port `27017`. Alternatively, you can use a MongoDB Atlas cloud database.

### Step 1: Set Up Backend Server
1. Open your terminal or Command Prompt.
2. Navigate to the backend folder:
   ```bash
   cd C:\Users\aeera\.gemini\antigravity\scratch\book-a-doctor\backend
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Seed the database with the default roles and department items:
   ```bash
   npm run seed
   ```
5. Launch the Node.js developer environment server:
   ```bash
   npm run dev
   ```
   *The backend will boot up on port `5000` and connect to your local MongoDB database.*

### Step 2: Set Up React Frontend Client
1. Open a **second** terminal window.
2. Navigate to the frontend directory:
   ```bash
   cd C:\Users\aeera\.gemini\antigravity\scratch\book-a-doctor\frontend
   ```
3. Install the frontend dependencies:
   ```bash
   npm install
   ```
4. Start the Vite React developer server:
   ```bash
   npm run dev
   ```
5. Click the URL displayed in the terminal (usually `http://localhost:3000`) to open the web application!

---

## Technical Architecture & MVC
- **Backend Model-View-Controller (MVC)**:
  - `/models/`: Combined mongoose schemas with validation parameters.
  - `/routes/`: Express endpoints mapped with role verification locks.
  - `/middleware/`: Custom `authMiddleware` (JWT verification) and `uploadMiddleware` (Multer disk storage configuration).
  - `/controllers/`: Clean handlers containing the database queries.
- **Frontend SPA**:
  - `/context/AuthContext.jsx`: Persists logged user sessions and injects Axios headers.
  - `/components/ProtectedRoute.jsx`: Guards route segments based on patient/doctor/admin roles.
  - `/pages/`: Component pages powered by Bootstrap layouts, custom glassmorphism styles, and Recharts analytics.
