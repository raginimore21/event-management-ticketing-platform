# 🎟️ Event Management & Ticketing Platform

A full-stack web application built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)** that allows users to discover events, book tickets online, make payments, and manage their bookings.

Organizers can create and manage events, while administrators can approve events and manage the platform.

---

## 📌 Project Overview

The Event Management & Ticketing Platform provides a centralized system for organizing events and booking tickets online.

The platform connects event organizers with attendees through an easy-to-use interface. Users can browse upcoming events, view event details, select seats, book tickets, and receive digital tickets with QR codes.

## 🎯 Project Objectives

- Develop an online event management platform.
- Allow users to register and log in securely.
- Enable organizers to create and manage events.
- Allow attendees to search and explore events.
- Provide online ticket booking and payment functionality.
- Generate digital tickets with QR codes.
- Provide dashboards for organizers and administrators.
- Make the application responsive and user-friendly.

## 👥 User Roles

### 1. Attendee
- Register and log in.
- Browse upcoming events.
- Search and filter events by category, date, location and price.
- View event details.
- Select available seats or ticket types.
- Book tickets.
- Make online payments.
- View booking history.
- Download digital tickets with QR codes.

### 2. Organizer
- Register and log in as an organizer.
- Create new events.
- Add event details, images, dates, venue and ticket prices.
- Edit and delete their events.
- View booking information.
- Track ticket sales and event statistics.
- Manage event availability.

### 3. Administrator
- Secure admin login.
- View and manage users.
- Review and approve or reject submitted events.
- Manage event categories.
- Monitor bookings and payments.
- Manage reported or inappropriate content.
- View platform statistics.

## ✨ Main Features

### Authentication
- User registration and login.
- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.

### Event Management
- Create, update and delete events.
- Event approval by administrator.
- Event image upload.
- Event details and categories.

### Event Discovery
- Browse all approved events.
- Search events.
- Filter by category, date, location and price.
- View event details.

### Ticket Booking
- Select seats or ticket categories.
- Check ticket availability.
- Temporarily lock selected seats during checkout.
- Add tickets to booking.
- View booking confirmation.

### Payment Integration
- Integrate Razorpay test mode.
- Create payment orders.
- Verify payment status on the backend.
- Maintain payment history.

### Digital Tickets
- Generate unique booking IDs.
- Generate QR-code tickets.
- Allow attendees to view and download tickets.
- Validate tickets during event entry.

### Dashboards
- Attendee dashboard.
- Organizer dashboard.
- Administrator dashboard.
- Booking and event statistics.

## 🔄 Application Workflow

1. Organizer registers and creates an event.
2. Administrator reviews and approves the event.
3. Attendee registers or logs in.
4. Attendee browses and searches for events.
5. Attendee selects an event and available seats or ticket type.
6. Attendee proceeds to checkout.
7. Payment is completed and verified.
8. The system confirms the booking.
9. A digital ticket with a QR code is generated.
10. Organizer scans and validates the ticket at the event entrance.

## 🛠️ Technology Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Bootstrap or Tailwind CSS
- React Router DOM
- Axios
- Lucide React

### Backend
- Node.js
- Express.js
- REST APIs
- JWT
- bcrypt

### Database
- MongoDB
- Mongoose

### Payment & Other Integrations
- Razorpay Test Mode
- QR Code Generation
- Nodemailer (email notifications, if implemented)
- Socket.IO (real-time seat availability, if implemented)

### Development Tools
- Visual Studio Code
- Git and GitHub
- Postman
- Figma

## 📁 Project Structure

```text
event-management-ticketing-platform/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── services/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── routes/
│   │   ├── styles/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
├── docs/
│   ├── requirements.md
│   ├── database-design.md
│   └── api-documentation.md
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Install the following before starting:

- Node.js and npm
- MongoDB
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the Project

```bash
cd event-management-ticketing-platform
```

### 3. Setup Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend will run at:

`http://localhost:5173`

### 4. Setup Backend

Open another terminal:

```bash
cd backend
npm install
npm run dev
```

Backend will run at the configured server port.

### 5. Environment Variables

Create a `.env` file inside the backend folder.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
RAZORPAY_KEY_ID=your_razorpay_test_key
RAZORPAY_KEY_SECRET=your_razorpay_test_secret
```

Never upload your actual `.env` file or secret keys to GitHub.

## 🌿 GitHub Branch Strategy

Each team member will work on a separate branch.

| Branch | Responsibility |
|---|---|
| `main` | Main project branch |
| `ui-ux-designer` | UI/UX design |
| `frontend-1` | Frontend Developer 1 |
| `frontend-2` | Frontend Developer 2 |
| `backend-1` | Backend Developer 1 |
| `backend-2` | Backend Developer 2 |

### Git Workflow

```bash
# Clone repository
git clone YOUR_GITHUB_REPOSITORY_URL

# Switch to your assigned branch
git checkout frontend-1

# Add changes
git add .

# Commit changes
git commit -m "Add home page"

# Push changes
git push origin frontend-1
```

Create a Pull Request to merge completed work into the `main` branch.

## 👨‍💻 Team Responsibilities

| Team Member | Role |
|---|---|
| Member 1 | UI/UX Designer |
| Member 2 | Frontend Developer 1 |
| Member 3 | Frontend Developer 2 |
| Member 4 | Backend Developer 1 |
| Member 5 | Backend Developer 2 |

All team members will participate in integration, testing, documentation and project presentation.

## 🗓️ Project Timeline – 20 Days

| Days | Activities |
|---|---|
| 1–2 | Requirements, planning, Figma and database design |
| 3–7 | UI development, authentication and event management |
| 8–12 | Seat selection, booking, checkout and payment |
| 13–17 | QR tickets, dashboards and additional features |
| 18–20 | Integration, testing, bug fixing and deployment |

## 🚀 Future Enhancements

- Real-time seat availability.
- Email and SMS notifications.
- Event reviews and ratings.
- Discount coupons.
- Booking cancellation and refund management.
- Advanced analytics.
- Mobile application.

## 📌 Project Status

Currently in the development and planning phase.

**Event Management & Ticketing Platform – Making Event Booking Simple! 🎉**
