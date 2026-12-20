# Eventora – Event Management System

A MERN Stack-based Event Management Application that simplifies event discovery, user authentication, event booking, and booking management through an organized admin workflow.

## 1. Project Overview

Eventora is a web-based event management platform developed using the MERN Stack (MongoDB, Express.js, React.js, and Node.js).

The application allows users to authenticate, browse events, verify their booking requests through OTP, and submit bookings. Administrators can review pending bookings and confirm them based on event seat availability.

The system focuses on authentication, booking validation, event management, and email notifications.

## 2. Key Features

### User Features
- User authentication.
- OTP generation and verification.
- Browse available events.
- Submit event booking requests.
- Check booking status.
- Email notifications for booking updates.

### Admin Features
- Admin authentication.
- View and manage events.
- Review pending booking requests.
- Confirm booking requests.
- Manage booking information.
- Monitor event seat availability.

### Booking Workflow
1. User requests an OTP.
2. User verifies the OTP.
3. User submits the Event ID and verification code.
4. Backend validates the OTP and event capacity.
5. A booking request is created with Pending status.
6. Admin reviews and confirms the booking.
7. Available seats are updated after successful confirmation.
8. Confirmation email is sent to the user.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| JavaScript | Programming language |
| Axios | API communication |
| JWT | Authentication |
| Nodemailer | Email notifications |
| CSS | User interface styling |

## 4. Project Architecture

```text
Eventora-MERN/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   └── services/
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
├── screenshots/
├── README.md
└── .gitignore
```

*Update the architecture according to the actual project structure.*

## 5. Installation and Setup

### Prerequisites
- Node.js
- npm
- MongoDB
- Git

### Clone Repository

```bash
git clone https://github.com/vishalborude666/Event_system-project.git
cd Event_system-project
```

### Install Backend Dependencies

```bash
cd server
npm install
```

### Install Frontend Dependencies

```bash
cd ../client
npm install
```

## 6. Environment Variables

Create a `.env` file inside the server directory.

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
PORT=5000
```

Use the exact environment variable names required by your backend code.

**Security:** Never upload `.env` files, database credentials, email passwords, or secret keys to GitHub.

## 7. Running the Application

### Start Backend

```bash
cd server
npm run dev
```

### Start Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Open the local URL provided by Vite in your browser.

## 8. Application Screenshots

Add actual screenshots of the application in the `screenshots` folder.

### Homepage

![Homepage](screenshots/homepage.png)

### Event Listing

![Events](screenshots/events.png)

### Booking Page

![Booking](screenshots/booking.png)

### Admin Dashboard

![Admin Dashboard](screenshots/admin-dashboard.png)

## 9. AI-Assisted Development (Code0)

Code0 VS Code extension was used to assist with understanding the existing codebase, architecture analysis, and code review.

### Activity 1: Project Architecture Analysis
- Analyzed the MERN stack architecture.
- Reviewed frontend components and routing.
- Understood backend routes, controllers, and database models.
- Reviewed frontend-backend communication.

**Outcome:** Improved understanding of application structure and request flow.

### Activity 2: Backend API and Security Review
- Reviewed Express routes and controllers.
- Analyzed OTP generation and verification.
- Reviewed booking and event seat-management logic.
- Identified potential validation and database consistency improvements.

**Outcome:** Improved understanding of backend validation and booking workflows.

### AI Tool Usage and Verification

Code0 was used as an assistance tool for codebase analysis and review. AI-generated suggestions were evaluated against the actual source code before implementation.

Additional activities will be documented after completion and verification.

## 10. Testing

Important test scenarios:

- User authentication.
- OTP generation and verification.
- Invalid OTP handling.
- Event availability validation.
- Booking request creation.
- Admin booking confirmation.
- Seat availability updates.
- Email notification handling.

## 11. Future Improvements

- Automated unit and integration testing.
- Improved role-based access control.
- Enhanced booking history.
- Better error monitoring.
- Performance optimization.
- Improved user experience.

## 12. Author

**Vishal Gautam Borude**

MERN Stack Developer

## 13. Repository

GitHub: https://github.com/vishalborude666/Event_system-project

