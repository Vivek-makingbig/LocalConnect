# LocalConnect – Local Problem Reporting & Management System

**A centralized platform for reporting, tracking, and managing local community problems.**

[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen)](https://ourlocalproblems.vercel.app/)
[![Frontend](https://img.shields.io/badge/Frontend-React-blue)](https://react.dev/)
[![Backend](https://img.shields.io/badge/Backend-Node.js-green)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/Database-MongoDB-darkgreen)](https://www.mongodb.com/)

**Live Application:** https://ourlocalproblems.vercel.app/

---

## Table of Contents

- [Overview](#overview)
- [Application Preview](#application-preview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Application Workflow](#application-workflow)
- [Report Status Lifecycle](#report-status-lifecycle)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Security and Reliability](#security-and-reliability)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Overview

LocalConnect is a MERN-stack web application designed to bridge the communication gap between citizens and local authorities.

It provides a centralized platform where citizens can report local problems, upload supporting images, vote on existing reports, and track the progress of their complaints.

Administrators can review reported issues, manage their status, assign rescue personnel, and monitor community activity. Rescue personnel can access their assigned missions and complete them through OTP-based verification.

The goal is to make local problem reporting more accessible, transparent, and organized.

## Application Preview

The application is deployed and accessible here:

**[Open LocalConnect](https://ourlocalproblems.vercel.app/)**

<!-- Add screenshots of your application in this section. -->

### Home Page
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

### User Dashboard
<!-- ![User Dashboard](./assets/screenshots/user-dashboard.png) -->

### Report Submission
<!-- ![Report Submission](./assets/screenshots/report-submission.png) -->

### Admin Dashboard
<!-- ![Admin Dashboard](./assets/screenshots/admin-dashboard.png) -->

### Rescue Dashboard
<!-- ![Rescue Dashboard](./assets/screenshots/rescue-dashboard.png) -->

## Problem Statement

Local problems such as damaged roads, drainage issues, waste accumulation, and other public infrastructure concerns often lack a centralized reporting and tracking mechanism.

Citizens may struggle to communicate these issues to the appropriate authorities, while administrators may find it difficult to organize, prioritize, and monitor complaints.

LocalConnect addresses these challenges by providing a unified digital platform for reporting problems, monitoring community feedback, assigning response teams, and tracking resolution progress.

## Key Features

### 1. Citizen Features

- **User Authentication:** Register and log in using an authenticated account.
- **Report Local Problems:** Submit complaints with a problem category, location, and description.
- **Image Evidence:** Upload images to support submitted reports.
- **Community Voting:** Upvote or downvote reports to represent community feedback.
- **Complaint Tracking:** View submitted reports and monitor their current status.
- **Disaster Feed:** Browse reports submitted by other users.
- **Emergency Notices:** View notices published by administrators.

### 2. Admin Features

- **Admin Dashboard:** Access and monitor reported problems from a centralized interface.
- **Report Management:** View reports submitted by citizens.
- **Status Management:** Update report progress.
- **Rescue Team Assignment:** Assign rescue personnel to individual reports using their registered email addresses.
- **Rescuer Management:** Add, view, search, and remove rescue personnel.
- **Workload Monitoring:** Monitor active missions and rescuer availability.
- **Report Deletion:** Remove inappropriate or invalid reports.
- **Emergency Notices:** Publish notices that can be viewed by authenticated users.
- **Community Monitoring:** Monitor report activity and voting statistics.

### 3. Rescue Personnel Features

- **Assigned Missions:** View reports assigned to the logged-in rescue personnel.
- **Mission Tracking:** Access mission details and current progress.
- **OTP-Based Verification:** Complete a mission by submitting the verification OTP associated with the report.
- **Resolution Confirmation:** Successfully verified missions are marked as resolved.

### 4. Image Upload System

- Upload images in JPG, PNG, and WEBP formats.
- Maximum upload size: 5 MB.
- Images are temporarily stored in memory using Multer.
- Cloudinary is used for image hosting.

### 5. OTP-Based Resolution Verification

LocalConnect includes an OTP-based mechanism to verify mission completion.

- A four-digit OTP is generated when a report is created.
- The OTP is encrypted and stored alongside a separate hash.
- The OTP is sent to the reporting user's email address.
- Rescue personnel submit the OTP to complete the mission.
- A successfully verified OTP changes the report status to `Resolved`.

This mechanism adds a verification step before a report can be marked as resolved.

---

## Application Workflow

1. A citizen registers or logs into LocalConnect.
2. The citizen submits a local problem with its category, location, description, and optional image.
3. The report is stored in MongoDB, and supporting images are uploaded to Cloudinary.
4. Other authenticated users can view reports and vote on them.
5. Administrators review submitted reports and update their progress.
6. An administrator assigns a rescue person to a report.
7. The assigned rescue person accesses the mission through their dashboard.
8. After completing the work, the rescue person submits the report's OTP.
9. The backend verifies the OTP and marks the report as resolved.

## Report Status Lifecycle

| Status | Description |
|---|---|
| Pending | Report has been submitted and is awaiting action. |
| Team Assigned | A rescue person has been assigned to the report. |
| In Progress | The reported issue is being addressed. |
| Resolved | The mission has been completed after OTP verification. |

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| CSS | Styling and responsive layouts |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | Database modeling and queries |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Multer | Image upload handling |
| Cloudinary | Image storage and hosting |
| Nodemailer | Email delivery |
| Axios | Frontend API communication |

## System Architecture

LocalConnect follows a client-server architecture.

```text
                 CLIENT
             React Application
                    |
                    | Axios / HTTP
                    |
                    v
              EXPRESS SERVER
                    |
          Authentication Middleware
                    |
             Role Authorization
                    |
          -----------------------
          |          |          |
          v          v          v
       Auth       Reports     Admin
     Controller  Controller Controller
          |          |          |
          -----------------------
                    |
                    v
                MONGODB
                    |
          ---------------------
          |                   |
          v                   v
      Cloudinary          Email Service
      Image Storage       Nodemailer
```

The frontend communicates with the backend through REST APIs. Express handles incoming requests, authentication, authorization, and application logic. Mongoose manages database operations, while Cloudinary and Nodemailer provide image hosting and email functionality.

## Project Structure

```text
LocalConnect/
│
├── Backend/
│   ├── config/
│   ├── controllers/
│   │   ├── auth-controller.js
│   │   ├── reportController.js
│   │   ├── admin-controller.js
│   │   └── sendAlertController.js
│   │
│   ├── database/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   │
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   │
│   └── package.json
│
├── README.md
└── .gitignore
```

*The directory structure above is representative. Adjust filenames to match the actual repository.*

## Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Node.js and npm
- MongoDB database (local or MongoDB Atlas)
- Cloudinary account
- Gmail account with an application password for email delivery

### 1. Clone the Repository

```bash
git clone https://github.com/Vivek-makingbig/LocalConnect.git
cd LocalConnect
```

### 2. Configure the Backend

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

CLIENT_SECRET_KEY=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

OTP_ENCRYPTION_KEY=your_32_byte_hex_encryption_key
OTP_HASH_SECRET=your_otp_hash_secret

EMAIL_USER=your_email_address
EMAIL_PASS=your_gmail_app_password
```

**Important:** Never commit your `.env` file or expose your credentials in a public repository.

### 3. Start the Backend

```bash
npm start
```

The backend will run on the configured port, usually:

```text
http://localhost:5000
```

### 4. Configure the Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

Configure the frontend API base URL to point to your backend.

For example, if your application uses a Vite environment variable:

```env
VITE_API_URL=http://localhost:5000
```

### 5. Start the Frontend

```bash
npm run dev
```

The frontend will usually be available at:

```text
http://localhost:5173
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGO_URI` | MongoDB connection string |
| `CLIENT_SECRET_KEY` | JWT signing and verification secret |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `OTP_ENCRYPTION_KEY` | Encryption key used for OTP encryption |
| `OTP_HASH_SECRET` | Secret used for OTP hashing |
| `EMAIL_USER` | Gmail sender account |
| `EMAIL_PASS` | Gmail application password |

The OTP encryption key must be supplied in the format expected by the backend encryption implementation.

## API Overview

The backend exposes REST API endpoints grouped into four main modules.

| Module | Base Route | Responsibility |
|---|---|---|
| Authentication | `/auth` | Registration, login, logout, authentication checks |
| Reports | `/report` | Report creation, voting, tracking, assignment, and verification |
| Administration | `/api/admin` | Rescuer management |
| Emergency Notices | `/alert` | Notice creation and retrieval |

### Main API Operations

**Authentication**
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `GET /auth/check-auth`

**Reports**
- `POST /report/report`
- `PATCH /report/vote`
- `GET /report/stats`
- `GET /report/all`
- `GET /report/myreports`
- `GET /report/assigned`
- `PATCH /report/assign/:id`
- `PATCH /report/updatereport/:id`
- `DELETE /report/deletereport/:id`
- `POST /report/verify-otp/:id`

**Administration**
- `POST /api/admin/rescuers`
- `GET /api/admin/rescuers`
- `GET /api/admin/rescuers/:email`
- `DELETE /api/admin/rescuers/:email`

**Emergency Notices**
- `POST /alert/createalert`
- `GET /alert/allalerts`

For request parameters, payload examples, authentication requirements, and response formats, refer to the detailed API documentation.

## Security and Reliability

LocalConnect incorporates several security-related mechanisms:

- JWT-based authentication using HTTP-only cookies.
- Password hashing using bcryptjs.
- Role-based access control for administrative and rescue operations.
- CORS configuration with credential support.
- Image upload validation and a 5 MB size limit.
- OTP encryption and HMAC-based OTP hashing.
- Server-side validation for important operations.
- Environment-based configuration for database, email, Cloudinary, and OTP credentials.

Security configuration should be reviewed before production use. In particular, JWT secrets must be loaded from environment variables, sensitive report data must only be exposed to authorized roles, and OTP expiry and attempt limits should be enforced server-side.

## Future Enhancements

- Redis caching for frequently accessed report data.
- Database indexing and query optimization for improved performance.
- Real-time notifications using Socket.IO.
- Advanced analytics for identifying frequently reported local problems.
- Map integration for visualizing report locations.
- Automated report prioritization based on community votes and report density.
- Improved monitoring and logging for production deployments.

## Deployment

The frontend is currently deployed and publicly accessible:

**Live URL:** https://ourlocalproblems.vercel.app/

The application uses a separately deployed backend and external services for database storage, image hosting, and email delivery.

## Author

**Vivek Kumar Shaw**

B.Tech – Computer Science and Engineering (IoT)

**Project:** LocalConnect – Local Problem Reporting & Management System

GitHub: [Vivek-makingbig](https://github.com/Vivek-makingbig)

---

*Building a more connected community through technology.*
