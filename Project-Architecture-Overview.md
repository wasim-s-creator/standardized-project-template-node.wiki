# 🏛️ Project Architecture Overview

## System Architecture

The Node.js template follows a **Clean Architecture** pattern with clear separation of concerns and modular design.

┌─────────────────────────────────────────────────────────────┐
│ Client Applications │
│ (Web, Mobile, Desktop, Third-party APIs) │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ API Gateway Layer │
│ (Rate Limiting, CORS, Security) │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Route Layer │
│ /api/auth /api/users /api/health │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Middleware Layer │
│ Authentication │ Validation │ Error Handling │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Controller Layer │
│ authController │ userController │ healthController │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Service Layer │
│ Business Logic │ Data Processing │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Model Layer │
│ User Model │ Data Validation │
└─────────────────────────┬───────────────────────────────────┘
│
┌─────────────────────────▼───────────────────────────────────┐
│ Database Layer │
│ MongoDB │
└─────────────────────────────────────────────────────────────┘

text

## 🏗️ Core Components

### **1. Server Core (`src/server.js`)**
- Express application setup
- Middleware configuration
- Route registration
- Error handling
- Database connection

### **2. Routes (`src/routes/`)**
- **Authentication Routes**: User registration, login, profile
- **User Management Routes**: Admin operations
- **Health Check Routes**: System monitoring

### **3. Controllers (`src/controllers/`)**
- **authController**: Authentication logic
- **userController**: User management operations
- Handle request/response logic
- Input validation
- Business rule enforcement

### **4. Middleware (`src/middleware/`)**
- **Authentication**: JWT token verification
- **Authorization**: Role-based access control
- **Error Handling**: Centralized error management
- **Request Processing**: Logging, rate limiting

### **5. Models (`src/models/`)**
- **User Model**: User schema and methods
- **Database Schemas**: Mongoose models
- **Data Validation**: Input sanitization
- **Business Methods**: Password hashing, token generation

### **6. Utilities (`src/utils/`)**
- **Logger**: Winston logging configuration
- **Helper Functions**: Common utilities
- **Configuration**: Environment setup

## 🔄 Request Flow

Client Request
↓

Express Middleware Stack
├── CORS
├── Security Headers (Helmet)
├── Rate Limiting
├── Body Parsing
└── Request Logging
↓

Route Matching
↓

Authentication Middleware (if required)
↓

Authorization Check (if required)
↓

Input Validation
↓

Controller Logic
↓

Database Operations
↓

Response Formation
↓

Error Handling (if needed)
↓

Client Response

text

## 🗄️ Database Design

### **User Collection Schema**
{
"_id": "ObjectId",
"name": "String (required, 2-50 chars)",
"email": "String (required, unique, validated)",
"password": "String (required, hashed, min 6 chars)",
"role": "String (enum: user|admin|moderator, default: user)",
"isActive": "Boolean (default: true)",
"profilePicture": "String (URL)",
"lastLogin": "Date",
"emailVerified": "Boolean (default: false)",
"emailVerificationToken": "String",
"passwordResetToken": "String",
"passwordResetExpires": "Date",
"createdAt": "Date (auto)",
"updatedAt": "Date (auto)"
}

text

### **Indexes**
- `email`: Unique index for fast user lookup
- `role`: Index for role-based queries
- `isActive`: Index for filtering active users

## 🛡️ Security Architecture

### **Authentication Flow**
User Registration/Login
↓

Password Validation & Hashing (bcrypt)
↓

JWT Token Generation
↓

Token Storage (client-side)
↓

Request Authentication (Bearer token)
↓

Token Verification & User Extraction
↓

Authorization Check
↓

Resource Access


### **Security Layers**
1. **Transport Security**: HTTPS in production
2. **Input Security**: Validation & sanitization
3. **Authentication**: JWT tokens
4. **Authorization**: Role-based access
5. **Rate Limiting**: Prevent abuse
6. **Error Handling**: No information leakage
7. **Logging**: Security event tracking

---

## 📊 Performance Considerations

- **Connection Pooling**: MongoDB connection optimization
- **Caching Strategy**: Ready for Redis integration
- **Compression**: Gzip response compression
- **Rate Limiting**: API protection
- **Logging**: Structured logging for analysis

---

**Next:** [Database Schema Design](Database-Schema-Design) | [API Design Patterns](API-Design-Patterns)
