# 🚗 CarRental – Full-Stack Car Rental Platform

Welcome to **CarRental**, a modern full-stack vehicle rental platform that enables users to browse, search, and book rental cars seamlessly. The platform provides an intuitive user experience, secure authentication, booking management, and an admin dashboard for efficient fleet management.

---

## 🌟 Product Overview

CarRental simplifies the vehicle rental process by connecting customers with available cars through a responsive and user-friendly platform.

Users can:

* Browse available vehicles.
* View detailed car information.
* Book rental cars online.
* Manage their bookings.
* Access a secure user dashboard.

Administrators can:

* Manage vehicle inventory.
* Monitor bookings.
* Update car availability.
* Track platform activity.

---

## 🔧 Key Features

### 🚘 Car Browsing & Search

* Browse available rental vehicles.
* Filter cars by category, brand, price, and availability.
* Detailed vehicle information page.

### 📅 Online Booking System

* Real-time booking management.
* Rental date selection.
* Booking confirmation workflow.

### 👤 User Authentication

* User registration and login.
* Secure authentication using JWT.
* Protected user routes.

### 📊 User Dashboard

* View booking history.
* Manage active reservations.
* Update profile information.

### 🛠️ Admin Dashboard

* Add new vehicles.
* Edit vehicle details.
* Remove unavailable vehicles.
* Manage bookings and customers.

### 📱 Responsive Design

* Mobile-friendly interface.
* Optimized experience across devices.
* Modern and intuitive UI.

---

## 🛠️ Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Vite
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB

### Authentication

* JWT Authentication

### Deployment

* Vercel
* Render

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone https://github.com/your-username/CarRental-fullstack.git
cd CarRental-fullstack
```

### Backend Setup

```bash
cd server
npm install
```

Create a `.env` file:

```env
MONGODB_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
PORT=5000
```

Start Backend:

```bash
npm run server
```

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

Application will be available at:

```text
http://localhost:5173
```

---

## 📂 Project Structure

```text
CarRental-fullstack/
├── client/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── assets/
│
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   └── config/
│
├── public/
├── README.md
└── package.json
```

---

## 📄 Core Functionalities

### User Features

* User Registration
* Login & Authentication
* Browse Cars
* Search & Filter Vehicles
* Book Rental Cars
* Manage Bookings

### Admin Features

* Vehicle Management
* Booking Management
* Customer Monitoring
* Fleet Availability Control

---

## 🚀 Future Enhancements

* Online Payment Gateway Integration
* GPS Vehicle Tracking
* Email Notifications
* Vehicle Reviews & Ratings
* Multi-City Rental Support
* AI-Based Vehicle Recommendations

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

Built with ❤️ by Rishi Verma.
