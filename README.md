# Docslot

**Docslot** is a full-stack doctor appointment booking platform built with the MERN stack. It consists of three separate applications:

- **Patient Frontend (`frontend/`)** — Browse doctors by speciality, book/cancel appointments, manage profile, and pay online via Razorpay.
- **Admin & Doctor Panel (`admin/`)** — Dual-role dashboard for Administrators (manage doctors, view stats, oversee appointments) and Doctors (view schedule, complete/cancel appointments, update profile).
- **Backend API (`backend/`)** — Node.js + Express 5 REST API with MongoDB (Mongoose), JWT authentication, Cloudinary image uploads, and Razorpay payments.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite 7, React Router 7, Tailwind CSS 3, Axios, React Toastify |
| **Admin / Doctor Panel** | React 19, Vite 7, React Router 7, Tailwind CSS 3, Axios, React Toastify |
| **Backend** | Node.js (>=18), Express 5, Mongoose 8, JWT, bcrypt, Multer, Cloudinary, Razorpay, Validator, dotenv, CORS |
| **Database** | MongoDB / MongoDB Atlas |

---

## Project Structure

```text
Docslot/
├── admin/                      # Admin & Doctor Dashboard (Vite + React, port 5174)
│   ├── src/
│   │   ├── components/         # Navbar, Sidebar
│   │   ├── context/            # AdminContext, DoctorContext, AppContext
│   │   └── pages/
│   │       ├── Login.jsx
│   │       ├── Admin/          # Dashboard, AddDoctor, DoctorList, AllAppointments
│   │       └── Doctor/         # DoctorAppointments, DoctorProfile
│   └── .env
├── backend/                    # REST API Server (Express 5, port 4000)
│   ├── config/                 # mongodb.js, cloudinary.js
│   ├── controllers/            # adminController, doctorController, userController
│   ├── middlewares/            # authAdmin, authDoctor, authUser, multer
│   ├── models/                 # userModel, doctorModel, appointmentModel
│   ├── routes/                 # adminRoute, doctorRoute, userRoute
│   ├── generateHash.js         # Utility script to generate bcrypt password hashes
│   ├── server.js
│   └── .env
└── frontend/                   # Patient Web App (Vite + React, port 5173)
    ├── src/
    │   ├── components/         # Navbar, Header, Footer, etc.
    │   ├── context/            # AppContext
    │   └── pages/              # Home, Doctor, Appointment, Myappointments, Myprofile, Login, About, Contact
    └── .env
```

---

## Key Features

### Patient Frontend
- Browse all doctors and filter by speciality (General physician, Gynecologist, Dermatologist, Pediatricians, Neurologist, Gastroenterologist).
- View doctor profiles, experience, fees, and available time slots.
- User registration, login, and profile editing (including avatar upload via Cloudinary).
- Book and cancel appointments with real-time slot availability.
- Online payment integration with **Razorpay** (order creation & payment verification).
- Automatic cleanup of stale/invalid JWT tokens from `localStorage`.

### Admin Panel
- Secure admin login verified against environment credentials.
- Dashboard summary (doctors, appointments, patients, latest bookings).
- Add new doctors with image upload to Cloudinary.
- View all doctors and toggle doctor availability.
- View and cancel appointments across the platform.

### Doctor Panel
- Separate doctor login using bcrypt-verified credentials.
- View assigned appointments.
- Mark appointments as completed or cancel them.
- View and update doctor profile details (fees, address, availability).

---

## API Overview

Base URL: `http://localhost:4000`

### Admin Routes (`/api/admin`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/admin/login` | Public | Admin login |
| `POST` | `/api/admin/add-doctor` | Admin | Add a new doctor (`multipart/form-data`, field: `image`) |
| `POST` | `/api/admin/all-doctors` | Admin | List all doctors |
| `POST` | `/api/admin/change-availability` | Admin | Toggle a doctor's availability |
| `GET` | `/api/admin/appointments` | Admin | List all appointments |
| `POST` | `/api/admin/cancel-appointment` | Admin | Cancel an appointment |
| `GET` | `/api/admin/dashboard` | Admin | Fetch dashboard metrics |

### Doctor Routes (`/api/doctor`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/doctor/list` | Public | Public list of doctors |
| `POST` | `/api/doctor/login` | Public | Doctor login |
| `GET` | `/api/doctor/appointments` | Doctor | Get doctor's appointments |
| `POST` | `/api/doctor/complete-appointment` | Doctor | Mark appointment completed |
| `POST` | `/api/doctor/cancel-appointment` | Doctor | Cancel an appointment |
| `GET` | `/api/doctor/profile` | Doctor | Get doctor profile |
| `POST` | `/api/doctor/update-profile` | Doctor | Update doctor profile |

### User (Patient) Routes (`/api/user`)
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/user/register` | Public | Register a new patient |
| `POST` | `/api/user/login` | Public | Patient login |
| `GET` | `/api/user/get-profile` | User | Get patient profile |
| `POST` | `/api/user/update-profile` | User | Update patient profile (`multipart/form-data`, field: `image`) |
| `POST` | `/api/user/book-appointment` | User | Book an appointment slot |
| `GET` | `/api/user/appointments` | User | List patient's appointments |
| `POST` | `/api/user/cancel-appointment` | User | Cancel an appointment |
| `POST` | `/api/user/payment-razorpay` | User | Create a Razorpay payment order |
| `POST` | `/api/user/verifyRazorpay` | User | Verify a Razorpay payment |

---

## Database Models

- **User (`userModel.js`)**: `name`, `email` (unique), `password`, `image`, `address` (`line1`, `line2`), `gender`, `dob`, `phone`
- **Doctor (`doctorModel.js`)**: `name`, `email` (unique), `password`, `image`, `speciality`, `degree`, `experience`, `about`, `available`, `fees`, `address`, `date`, `slots_booked`
- **Appointment (`appointmentModel.js`)**: `userId`, `docId`, `slotDate`, `slotTime`, `userData`, `docData`, `amount`, `date`, `cancelled`, `payment`, `isCompleted`

---

## Environment Variables

Create the following `.env` files in each component directory (do not commit real secrets to version control).

### `backend/.env`
```env
MONGODB_URI=your_mongodb_connection_string
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
ADMIN_EMAIL=admin@docslot.com
ADMIN_PASSWORD=your_admin_password
JWT_SECRET=your_jwt_secret
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
CURRENCY=INR
PORT=4000
```

### `frontend/.env`
```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

> Note: `frontend` appends `/api/...` to `VITE_BACKEND_URL`, so **do not** include `/api` at the end.

### `admin/.env`
```env
VITE_BACKEND_URL=http://localhost:4000/api
```

> Note: `admin` appends `/admin/...` and `/doctor/...` directly, so **include** `/api` at the end.

---

## Getting Started (Local Development)

### Prerequisites
- Node.js `>=18` and npm
- MongoDB Atlas (or local MongoDB) connection string
- Cloudinary account (for profile/doctor image uploads)
- Razorpay test keys (for online payments)

### 1. Clone the repository
```bash
git clone https://github.com/rushikesh-999/Docslot.git
cd Docslot
```

### 2. Install dependencies
```bash
cd backend && npm install
cd ../frontend && npm install
cd ../admin && npm install
```

### 3. Configure `.env` files
Add the environment variables listed above to `backend/.env`, `frontend/.env`, and `admin/.env`.

### 4. Run all three components
Open three terminals:

```bash
# Terminal 1 — Backend API (http://localhost:4000)
cd backend
npm start
# Or for auto-reload: npm run server
```

```bash
# Terminal 2 — Patient Frontend (http://localhost:5173)
cd frontend
npm run dev
```

```bash
# Terminal 3 — Admin & Doctor Panel (http://localhost:5174)
cd admin
npm run dev
```

---

## License

This project is open source and available under the ISC License.