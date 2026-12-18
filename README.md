# 🏠 Rent Ease – Smart Rental Property Management System

**A Full-Stack Web Application for Simplifying Property Rental, Listing and Management**

Rent Ease is a web-based rental property management platform developed using the MERN stack. It provides a centralised environment where property owners can list and manage properties, renters can discover and request properties, and administrators can oversee users, listings and bookings.

The platform aims to simplify the rental property management process by bringing property owners, renters and administrators together through role-based dashboards and an integrated booking management system.

---

## 📌 Project Overview

Managing rental properties traditionally involves multiple manual processes, including property advertisements, communication between owners and renters, booking requests and availability management.

Rent Ease addresses these challenges by providing a digital platform that streamlines property listing, property discovery and booking administration.

The application implements three primary user roles:

- **Administrator:** Manages registered users, oversees property listings and monitors booking records.
- **Property Owner:** Creates property listings, manages property information, uploads images and handles booking requests.
- **Renter:** Explores available properties, filters listings, views property information and submits booking requests.

The platform uses React.js for the frontend, Node.js and Express.js for backend services, and MongoDB for data storage.

## 🎯 Project Objectives

- Develop a centralised rental property management platform.
- Provide separate interfaces for administrators, property owners and renters.
- Simplify property registration and online property listing.
- Enable renters to discover properties using search filters.
- Implement a booking request and status management workflow.
- Provide administrators with tools to manage users, properties and bookings.
- Implement authentication and protected API endpoints.
- Store property information and uploaded images using a database and file storage.

## ✨ Key Features

### 👤 1. User Authentication and Registration

- User registration with name, email and password.
- Separate account types for Admin, Owner and Renter.
- Secure password hashing using bcryptjs.
- JWT-based authentication.
- Login and logout functionality.
- Forgot-password functionality.

### 🏡 2. Property Management

Property owners can:

- Add new property listings.
- Select property categories:
  - Residential
  - Commercial
  - Land/Plot
- Choose advertisement types:
  - Rent
  - Sale
- Provide property addresses and contact details.
- Specify property prices.
- Upload multiple property images.
- Include additional property information.
- View and update their property listings.

### 🔍 3. Property Discovery and Filtering

Renters can:

- Browse available property listings.
- View property images and descriptions.
- Filter properties by address.
- Filter by property category.
- Filter by advertisement type.
- View additional property information.
- Check property availability.
- Access owner contact information when logged in.

### 📅 4. Booking Management

The platform provides a booking workflow between renters and property owners.

- Renters submit booking requests with their contact details.
- Booking information is stored in MongoDB.
- Property owners can view booking requests.
- Owners can update booking statuses.
- Property availability is updated based on booking status.
- Renters can access their booking history.

### 🛡️ 5. Administrator Dashboard

Administrators have access to centralised management features.

**User Management**
- View registered users.
- Review account information.
- Manage property-owner approval status.

**Property Management**
- View all property listings.
- Review property information.
- Monitor property records.

**Booking Management**
- View all booking records.
- Monitor booking statuses.
- Review owner and renter information.

---

## 🏗️ System Architecture

Rent Ease follows a three-tier full-stack application architecture.

```text
                 USER INTERFACE
                       |
              React.js Frontend
                       |
          +------------+------------+
          |            |            |
        Admin         Owner        Renter
       Dashboard     Dashboard    Dashboard
          |            |            |
          +------------+------------+
                       |
                 REST API Requests
                       |
              Node.js + Express.js
                       |
          +------------+------------+
          |            |            |
       User APIs    Owner APIs    Admin APIs
          |            |            |
          +------------+------------+
                       |
                JWT Middleware
                       |
                 Mongoose ODM
                       |
                   MongoDB
                       |
          +------------+------------+
          |                         |
       User Data               Property Data
                                    |
                              Booking Data
                       
                 Multer Image Uploads
                       |
                 Backend Uploads
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js 18 |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Password Hashing | bcryptjs |
| API Communication | Axios |
| Image Uploads | Multer |
| UI Framework | React Bootstrap |
| UI Components | Material UI, Ant Design |
| Routing | React Router DOM |
| Environment Configuration | dotenv |
| Development Tools | npm, Nodemon |

## 📂 Project Structure

```text
Rent-Ease/
│
├── backend/
│   │
│   ├── config/
│   │   └── connect.js
│   │
│   ├── controllers/
│   │   ├── adminController.js
│   │   ├── ownerController.js
│   │   └── userController.js
│   │
│   ├── middlewares/
│   │   └── authMiddlware.js
│   │
│   ├── routes/
│   │   ├── adminRoutes.js
│   │   ├── ownerRoutes.js
│   │   └── userRoutes.js
│   │
│   ├── schemas/
│   │   ├── userModel.js
│   │   ├── propertyModel.js
│   │   └── bookingModel.js
│   │
│   ├── uploads/
│   │
│   ├── index.js
│   ├── package.json
│   └── .env
│
├── frontend/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   ├── modules/
│   │   │   ├── admin/
│   │   │   ├── common/
│   │   │   └── user/
│   │   │       ├── Owner/
│   │   │       └── renter/
│   │   │
│   │   ├── images/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   │
│   └── package.json
│
└── README.md
```

## 🗄️ Database Design

The application uses MongoDB with Mongoose schemas to manage application data.

### 1. User Collection

Stores user account information.

| Field | Description |
|---|---|
| name | User's name |
| email | User's email address |
| password | Hashed password |
| type | Admin, Owner or Renter |
| granted | Owner approval status |

### 2. Property Collection

Stores property listing information.

| Field | Description |
|---|---|
| ownerId | Reference to property owner |
| propertyType | Residential, Commercial or Land/Plot |
| propertyAdType | Rent or Sale |
| propertyAddress | Property address |
| ownerContact | Owner contact number |
| propertyAmt | Property price |
| propertyImage | Uploaded property images |
| additionalInfo | Additional property details |
| ownerName | Property owner's name |
| isAvailable | Property availability |

### 3. Booking Collection

Stores property booking information.

| Field | Description |
|---|---|
| propertyId | Property reference |
| ownerID | Owner reference |
| userID | Renter reference |
| userName | Renter's name |
| phone | Renter's contact number |
| bookingStatus | Booking status |

---

## 🚀 Installation and Setup

Follow the steps below to run Rent Ease locally.

### Prerequisites

Make sure the following are installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Git

### Step 1: Clone the repository

```bash
git clone https://github.com/JeevanKumar009/Rent-Ease---Smart-Rental-Property-Management-System.git
```

### Step 2: Navigate to the project

```bash
cd Rent-Ease---Smart-Rental-Property-Management-System
```

### Step 3: Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the backend directory.

Add the following configuration:

```env
MONGO_URI=your_mongodb_connection_string
PORT=8001
JWT_SECRET=your_secure_jwt_secret
```

Replace the placeholder values with your own MongoDB connection string and a strong secret key.

### Step 4: Start the Backend Server

```bash
npm start
```

The backend server runs on:

```text
http://localhost:8001
```

### Step 5: Configure the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
```

### Step 6: Start the React Application

```bash
npm start
```

The frontend application runs on:

```text
http://localhost:3000
```

You can now access Rent Ease through your browser.

---

## 🔗 Backend API Overview

The backend exposes REST API endpoints through Express.js.

### User Routes

Base URL: `/api/user`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Register a user |
| POST | `/login` | Authenticate a user |
| POST | `/forgotpassword` | Change password |
| GET | `/getAllProperties` | Retrieve property listings |
| POST | `/getuserdata` | Retrieve authenticated user data |
| POST | `/bookinghandle/:propertyid` | Submit a booking request |
| GET | `/getallbookings` | Retrieve renter bookings |

### Owner Routes

Base URL: `/api/owner`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/postproperty` | Create a property listing |
| GET | `/getallproperties` | Retrieve owner's properties |
| GET | `/getallbookings` | Retrieve owner's bookings |
| POST | `/handlebookingstatus` | Update booking status |
| DELETE | `/deleteproperty/:propertyid` | Delete a property |
| PATCH | `/updateproperty/:propertyid` | Update property information |

### Administrator Routes

Base URL: `/api/admin`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/getallusers` | Retrieve all users |
| POST | `/handlestatus` | Update owner approval status |
| GET | `/getallproperties` | Retrieve all properties |
| GET | `/getallbookings` | Retrieve all bookings |

Protected routes use JWT authentication middleware.

---

## 🔐 Security and Data Management

The project incorporates several security-related implementation techniques:

- Password hashing using bcryptjs.
- JWT-based authentication.
- Middleware for verifying authentication tokens.
- Environment variables for database credentials and JWT secrets.
- MongoDB-based data persistence.
- Role-based dashboard navigation.
- Uploaded property image management using Multer.

**Security note:** The current implementation should be further hardened before production deployment. In particular, server-side role and ownership authorisation, owner approval enforcement, password-reset verification, input validation and upload restrictions should be strengthened.

## 🔮 Future Enhancements

Potential improvements to the platform include:

- Advanced property search with location-based filtering.
- Google Maps integration for property locations.
- Online payment gateway integration.
- Email notifications for booking requests and confirmations.
- Improved booking availability and scheduling.
- Property reviews and ratings.
- Advanced administrator analytics dashboard.
- Stronger role-based access control.
- Secure password recovery using email verification.
- Cloud-based property image storage.
- Deployment using cloud hosting services.

## 🎓 Project Outcomes

Rent Ease demonstrates the practical application of full-stack web development through the integration of frontend interfaces, backend APIs, database management and authentication mechanisms.

The project provides experience in:

- Designing and developing full-stack web applications.
- Building RESTful APIs using Express.js.
- Managing application data using MongoDB and Mongoose.
- Implementing authentication using JWT.
- Handling image uploads using Multer.
- Developing role-specific dashboards.
- Implementing property and booking management workflows.
- Integrating multiple frontend component libraries.
