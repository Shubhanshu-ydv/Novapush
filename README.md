# 🚀 NovaPush - Multi-Channel Notification Platform

<div align="center">

![NovaPush](https://img.shields.io/badge/NovaPush-v1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)
![MongoDB](https://img.shields.io/badge/MongoDB-6.0+-green.svg)

**A modern, real-time notification management system supporting Email, SMS, and Push notifications**

[Features](#-features) • [Tech Stack](#-technology-stack) • [Installation](#-installation) • [Architecture](#-architecture) • [API Documentation](#-api-documentation)

</div>

---

## 📋 Table of Contents

- [Purpose](#-purpose)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the Project](#-running-the-project)
- [Project Structure](#-project-structure)
- [API Documentation](#-api-documentation)
- [Usage Guide](#-usage-guide)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Purpose

**NovaPush** is a comprehensive notification management platform designed to streamline multi-channel communication for modern applications. It provides a unified interface to send, track, and manage notifications across multiple channels including:

- ✉️ **Email** - SMTP-based email delivery with HTML templates
- 💬 **SMS** - SMS messaging via Twilio integration
- 🔔 **Push Notifications** - Web push notifications using VAPID

### Key Objectives:

1. **Centralized Notification Management** - Single platform for all notification channels
2. **Real-Time Tracking** - Live updates on notification delivery status
3. **Template Management** - Pre-built and custom notification templates
4. **User Preferences** - Granular control over notification preferences per user
5. **Analytics Dashboard** - Comprehensive metrics and delivery insights
6. **Scalability** - Built to handle high-volume notification delivery

---

## ✨ Features

### Core Features

- 🎨 **Template Management**
  - 6 pre-built professional email templates
  - Custom template creation with HTML support
  - Template categories (Welcome, Transactional, Marketing, Notification)
  - Variable substitution support

- 👥 **User Management**
  - Complete CRUD operations for users
  - Individual notification preferences per user
  - Bulk user operations
  - User activity tracking

- 📊 **Real-Time Dashboard**
  - Live notification metrics
  - Success rate tracking
  - Channel distribution analytics
  - Weekly delivery trends
  - Recent activity feed

- 📝 **Notification Logs**
  - Real-time status updates via Socket.IO
  - Detailed delivery tracking
  - Retry mechanism for failed notifications
  - Webhook support for SMS status callbacks

- 🔐 **Authentication & Security**
  - JWT-based authentication
  - Secure password hashing with bcrypt
  - Protected API routes
  - CORS configuration

- 🔄 **Real-Time Updates**
  - Socket.IO integration for live updates
  - Automatic dashboard refresh
  - Live log status changes
  - Polling fallback mechanism

---

## 🛠 Technology Stack

### Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 16.0.0 | React framework with SSR/SSG |
| **React** | 19.x | UI library |
| **TypeScript** | 5.x | Type-safe development |
| **Tailwind CSS** | 3.x | Utility-first CSS framework |
| **shadcn/ui** | Latest | Modern UI components |
| **Recharts** | 2.x | Data visualization |
| **Axios** | 1.x | HTTP client |
| **Socket.IO Client** | 4.x | Real-time communication |
| **Lucide React** | Latest | Icon library |

### Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | 18+ | JavaScript runtime |
| **Express.js** | 4.x | Web application framework |
| **MongoDB** | 6.0+ | NoSQL database |
| **Mongoose** | 8.x | MongoDB ODM |
| **Socket.IO** | 4.x | WebSocket server |
| **JWT** | 9.x | Authentication tokens |
| **bcryptjs** | 2.x | Password hashing |
| **Nodemailer** | 6.x | Email sending |
| **Twilio** | 5.x | SMS service |
| **web-push** | 3.x | Push notifications |
| **express-validator** | 7.x | Input validation |

### Development Tools

- **Turbopack** - Fast bundler for Next.js
- **ESLint** - Code linting
- **dotenv** - Environment variable management

---

## 🏗 Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │ Dashboard  │  │ Templates  │  │   Users    │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │    Send    │  │    Logs    │  │  Settings  │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
                          ↕ HTTP/WebSocket
┌─────────────────────────────────────────────────────────────┐
│                     API GATEWAY LAYER                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Express.js REST API                     │   │
│  │  • Authentication Middleware (JWT)                   │   │
│  │  • Request Validation (express-validator)            │   │
│  │  • CORS Configuration                                │   │
│  │  • Error Handling                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────────┐
│                    BUSINESS LOGIC LAYER                      │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   Auth     │  │  Template  │  │    User    │            │
│  │  Service   │  │  Service   │  │  Service   │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   Email    │  │    SMS     │  │    Push    │            │
│  │  Service   │  │  Service   │  │  Service   │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   MongoDB Database                   │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐            │   │
│  │  │  Users   │ │Templates │ │   Logs   │            │   │
│  │  └──────────┘ └──────────┘ └──────────┘            │   │
│  │  ┌──────────┐                                       │   │
│  │  │Preferences│                                      │   │
│  │  └──────────┘                                       │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────────┐
│                   EXTERNAL SERVICES                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   Gmail    │  │   Twilio   │  │  Web Push  │            │
│  │    SMTP    │  │    API     │  │   VAPID    │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

### Real-Time Communication Flow

```
┌──────────┐                    ┌──────────┐                    ┌──────────┐
│          │  1. Send Request   │          │  2. Process &      │          │
│  Client  │ ─────────────────> │  Server  │ ─────────────────> │ External │
│          │                    │          │    Send            │ Service  │
└──────────┘                    └──────────┘                    └──────────┘
     ↑                               │                                │
     │                               │ 3. Save Log                    │
     │                               ↓                                │
     │                          ┌──────────┐                          │
     │                          │ MongoDB  │                          │
     │                          └──────────┘                          │
     │                               │                                │
     │  5. Real-time Update          │ 4. Emit Socket Event           │
     │  (Socket.IO/Polling)          ↓                                │
     └───────────────────────────────────────────────────────────────┘
```

### Database Schema

#### Users Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  phone: String,
  passwordHash: String,
  createdAt: Date,
  updatedAt: Date
}
```

#### Templates Collection
```javascript
{
  _id: ObjectId,
  name: String,
  type: String (email|sms|push),
  subject: String,
  content: String,
  variables: [String],
  isDefault: Boolean,
  category: String (welcome|transactional|marketing|notification|custom),
  description: String,
  createdBy: ObjectId (ref: User),
  createdAt: Date,
  updatedAt: Date
}
```

#### NotificationLogs Collection
```javascript
{
  _id: ObjectId,
  recipientId: ObjectId (ref: User),
  recipientEmail: String,
  recipientPhone: String,
  channel: String (email|sms|push),
  templateId: ObjectId (ref: Template),
  subject: String,
  content: String,
  status: String (queued|sending|sent|delivered|failed),
  providerId: String,
  error: String,
  sentAt: Date,
  deliveredAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

#### Preferences Collection
```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  channels: {
    email: Boolean,
    sms: Boolean,
    push: Boolean
  },
  quietHours: {
    enabled: Boolean,
    start: String,
    end: String
  },
  createdAt: Date,
  updatedAt: Date
}
```

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18.0.0 or higher)
  ```bash
  node --version  # Should be >= 18.0.0
  ```

- **MongoDB** (v6.0 or higher)
  ```bash
  mongod --version  # Should be >= 6.0
  ```

- **npm** or **pnpm** (comes with Node.js)
  ```bash
  npm --version
  ```

### External Service Accounts (Optional but Recommended)

1. **Gmail Account** - For SMTP email sending
   - Enable 2-Factor Authentication
   - Generate App Password: https://myaccount.google.com/apppasswords

2. **Twilio Account** - For SMS functionality
   - Sign up at: https://www.twilio.com/
   - Get Account SID and Auth Token

3. **VAPID Keys** - For push notifications
   - Generate using web-push library (included in setup)

---

## 🚀 Installation

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd "FULL STACK PROJECT"
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

**Backend Dependencies Installed:**
- express
- mongoose
- jsonwebtoken
- bcryptjs
- cors
- dotenv
- express-validator
- nodemailer
- twilio
- web-push
- socket.io

### Step 3: Install Frontend Dependencies

```bash
cd ..
npm install
```

**Frontend Dependencies Installed:**
- next
- react
- react-dom
- typescript
- tailwindcss
- axios
- socket.io-client
- recharts
- lucide-react
- And more...

### Step 4: Set Up MongoDB

#### Option A: Local MongoDB Installation (Windows)

```bash
# Install MongoDB using winget
winget install MongoDB.Server

# Create data directory
mkdir C:\data\db

# Start MongoDB
mongod --dbpath C:\data\db
```

#### Option B: MongoDB Atlas (Cloud)

1. Sign up at https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Get your connection string
4. Use it in the `.env` file

---

## ⚙️ Configuration

### Backend Configuration

Create a `.env` file in the `backend` directory:

```bash
cd backend
```

Create `backend/.env`:

```env
# Server Configuration
PORT=4000
NODE_ENV=development

# MongoDB Configuration
MONGO_URI=mongodb://localhost:27017
MONGO_DB=novapush

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRES_IN=7d

# CORS Configuration
CORS_ORIGIN=http://localhost:3000

# Email Configuration (Gmail SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-16-char-app-password
EMAIL_FROM=NovaPush <your-email@gmail.com>

# Twilio Configuration (Optional - for SMS)
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Web Push Configuration (Optional - for Push Notifications)
VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key
VAPID_SUBJECT=mailto:your-email@gmail.com
```

### Frontend Configuration

Create `.env.local` file in the root directory:

```env
NEXT_PUBLIC_API_BASE=http://localhost:4000
```

### Gmail App Password Setup

1. Go to your Google Account: https://myaccount.google.com/
2. Navigate to Security
3. Enable 2-Step Verification
4. Go to App Passwords: https://myaccount.google.com/apppasswords
5. Select "Mail" and "Windows Computer"
6. Generate password (16 characters, no spaces)
7. Copy and paste into `SMTP_PASS` in `.env`

### Generate VAPID Keys (Optional)

```bash
cd backend
npx web-push generate-vapid-keys
```

Copy the output to your `.env` file.

---

## 🏃 Running the Project

### Step 1: Start MongoDB

Open a terminal and run:

```bash
mongod --dbpath C:\data\db
```

Keep this terminal running.

### Step 2: Seed Default Templates (First Time Only)

Open a new terminal:

```bash
cd backend
node scripts/seedTemplates.js
```

You should see:
```
Connected to MongoDB
Successfully seeded 6 default templates!
  - Welcome Email (welcome)
  - Order Confirmation (transactional)
  - Password Reset (transactional)
  - Newsletter (marketing)
  - Event Invitation (notification)
  - Account Verification (transactional)
```

### Step 3: Start Backend Server

```bash
cd backend
node --env-file=.env server.js
```

Or with auto-reload:

```bash
node --env-file=.env --watch server.js
```

You should see:
```
MongoDB connected
NovaPush API running on :4000
```

### Step 4: Start Frontend Development Server

Open a new terminal:

```bash
npm run dev
```

You should see:
```
▲ Next.js 16.0.0 (Turbopack)
- Local:        http://localhost:3000
- Network:      http://192.168.x.x:3000

✓ Ready in 500ms
```

### Step 5: Access the Application

Open your browser and navigate to:

**Frontend:** http://localhost:3000
**Backend API:** http://localhost:4000

### Default Login Credentials

After first signup, use your created credentials. There's no default admin account - create one via the signup page.

---

## 📁 Project Structure

```
FULL STACK PROJECT/
├── backend/                      # Backend Node.js/Express application
│   ├── config/
│   │   └── db.js                # MongoDB connection configuration
│   ├── middleware/
│   │   └── authMiddleware.js    # JWT authentication middleware
│   ├── models/
│   │   ├── User.js              # User schema
│   │   ├── Template.js          # Template schema
│   │   ├── NotificationLog.js   # Notification log schema
│   │   └── Preference.js        # User preferences schema
│   ├── routes/
│   │   ├── authRoutes.js        # Authentication endpoints
│   │   ├── userRoutes.js        # User management endpoints
│   │   ├── templateRoutes.js    # Template CRUD endpoints
│   │   ├── notificationRoutes.js # Notification sending endpoints
│   │   └── logRoutes.js         # Log retrieval & webhooks
│   ├── services/
│   │   ├── emailService.js      # Email sending via Nodemailer
│   │   ├── smsService.js        # SMS sending via Twilio
│   │   └── pushService.js       # Push notifications via web-push
│   ├── scripts/
│   │   └── seedTemplates.js     # Database seeding script
│   ├── .env                     # Environment variables (create this)
│   ├── server.js                # Main server entry point
│   └── package.json             # Backend dependencies
│
├── app/                         # Next.js app directory (pages)
│   ├── dashboard/
│   │   └── page.tsx             # Dashboard with analytics
│   ├── templates/
│   │   └── page.tsx             # Template management
│   ├── users/
│   │   └── page.tsx             # User management
│   ├── send/
│   │   └── page.tsx             # Send notifications
│   ├── logs/
│   │   └── page.tsx             # Notification logs
│   ├── settings/
│   │   └── page.tsx             # Application settings
│   ├── login/
│   │   └── page.tsx             # Login page
│   ├── signup/
│   │   └── page.tsx             # Signup page
│   ├── layout.tsx               # Root layout
│   └── page.tsx                 # Home page
│
├── components/                  # React components
│   ├── ui/                      # shadcn/ui components
│   ├── sidebar.tsx              # Navigation sidebar
│   ├── navbar.tsx               # Top navigation bar
│   ├── template-form.tsx        # Template creation/edit form
│   ├── user-form.tsx            # User creation/edit form
│   ├── logs-table.tsx           # Notification logs table
│   ├── template-card.tsx        # Template display card
│   └── ...                      # Other components
│
├── hooks/                       # Custom React hooks
│   ├── use-auth.tsx             # Authentication hook
│   ├── use-templates.tsx        # Template data hook
│   ├── use-users.tsx            # User data hook
│   ├── use-notification-logs.tsx # Logs with real-time updates
│   └── use-dashboard-metrics.tsx # Dashboard metrics hook
│
├── lib/                         # Utility libraries
│   ├── api.ts                   # Axios HTTP client
│   ├── auth-utils.ts            # Authentication utilities
│   ├── config.ts                # Frontend configuration
│   ├── template-service.ts      # Template API calls
│   ├── user-service.ts          # User API calls
│   ├── notification-service.ts  # Notification API calls
│   └── dashboard-service.ts     # Dashboard API calls
│
├── .env.local                   # Frontend environment variables (create this)
├── next.config.js               # Next.js configuration
├── tailwind.config.ts           # Tailwind CSS configuration
├── tsconfig.json                # TypeScript configuration
├── package.json                 # Frontend dependencies
└── README.md                    # This file
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:4000/api
```

### Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

### Endpoints

#### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/auth/signup` | Create new account | No |
| POST | `/auth/login` | Login and get JWT token | No |
| GET | `/auth/me` | Get current user info | Yes |

**Signup Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Login Request:**
```json
{
  "email": "john@example.com",
  "password": "securepassword123"
}
```

#### Templates

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/templates` | Get all templates | Yes |
| GET | `/templates/:id` | Get single template | Yes |
| POST | `/templates` | Create new template | Yes |
| PUT | `/templates/:id` | Update template | Yes |
| DELETE | `/templates/:id` | Delete template | Yes |

**Create Template Request:**
```json
{
  "name": "Welcome Email",
  "type": "email",
  "subject": "Welcome to NovaPush!",
  "content": "<h1>Welcome!</h1><p>Thanks for joining.</p>",
  "category": "welcome",
  "description": "Welcome email for new users"
}
```

#### Users

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/users` | Get all users | Yes |
| GET | `/users/:id` | Get single user | Yes |
| POST | `/users` | Create new user | Yes |
| PUT | `/users/:id` | Update user | Yes |
| DELETE | `/users/:id` | Delete user | Yes |
| GET | `/users/:id/preferences` | Get user preferences | Yes |
| PUT | `/users/:id/preferences` | Update preferences | Yes |

#### Notifications

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/notifications/send` | Send notification | Yes |
| POST | `/notifications/retry/:id` | Retry failed notification | Yes |

**Send Notification Request:**
```json
{
  "recipientId": "user_id_here",
  "templateId": "template_id_here",
  "channel": "email"
}
```

#### Logs

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/logs` | Get all notification logs | Yes |
| GET | `/logs/:id` | Get single log | Yes |
| POST | `/logs/webhook/twilio` | Twilio status webhook | No |

---

## 📖 Usage Guide

### 1. Create Your Account

1. Navigate to http://localhost:3000/signup
2. Enter your name, email, and password
3. Click "Sign Up"
4. You'll be redirected to the dashboard

### 2. View Dashboard

- See total notifications sent
- View success rate
- Check active users
- Analyze delivery trends
- Monitor channel distribution

### 3. Manage Templates

#### Use Pre-Built Templates:
1. Go to Templates page
2. See 6 professional pre-built templates
3. Click "Edit" to customize
4. Or use them as-is when sending notifications

#### Create Custom Template:
1. Click "Create Template"
2. Enter template name
3. Select type (Email/SMS/Push)
4. Add subject (for email)
5. Write content (HTML supported for email)
6. Click "Save"

### 4. Manage Users

1. Go to Users page
2. Click "Add User"
3. Enter name, email, phone (optional)
4. Set notification preferences
5. Click "Save"

### 5. Send Notifications

1. Go to Send page
2. Select a template
3. Choose recipient
4. Select channel (Email/SMS/Push)
5. Click "Send"
6. Check Logs page for delivery status

### 6. Monitor Logs

1. Go to Logs page
2. View all sent notifications
3. See real-time status updates
4. Check delivery statistics
5. Retry failed notifications

---

## 🔧 Troubleshooting

### MongoDB Connection Issues

**Problem:** `MongooseServerSelectionError: connect ECONNREFUSED`

**Solution:**
```bash
# Make sure MongoDB is running
mongod --dbpath C:\data\db

# Check if MongoDB is listening on port 27017
netstat -an | findstr "27017"
```

### Port Already in Use

**Problem:** `Error: listen EADDRINUSE: address already in use :::4000`

**Solution:**
```bash
# Find and kill the process using port 4000
netstat -ano | findstr :4000
taskkill /PID <process_id> /F

# Or use the provided command
Get-Process -Name node | Where-Object { $_.Path -like "*nodejs*" } | Stop-Process -Force
```

### Email Not Sending

**Problem:** `Invalid login: 535-5.7.8 Username and Password not accepted`

**Solution:**
1. Verify Gmail App Password is correct (16 characters, no spaces)
2. Ensure 2-Factor Authentication is enabled on Gmail
3. Generate a new App Password if needed
4. Update `SMTP_PASS` in `backend/.env`
5. Restart backend server

### Frontend Build Errors

**Problem:** `Module not found` errors

**Solution:**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install

# Or
npm install --legacy-peer-deps
```

### Real-Time Updates Not Working

**Problem:** Dashboard/Logs not updating in real-time

**Solution:**
1. Check if Socket.IO is connected (check browser console)
2. Ensure backend is running
3. Clear browser cache
4. Restart both servers

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👨‍💻 Authors

**Made by:**
- **Shubhanshu Yaduvansh** (23BDA70078)
- **Prince** (23BDA70015)

---

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- shadcn for the beautiful UI components
- MongoDB team for the robust database
- All open-source contributors

---

## 📞 Support

For support, email support@novapush.com or open an issue in the repository.

---

<div align="center">

**Made with ❤️ using the MERN Stack**

⭐ Star this repo if you find it helpful!

</div>
