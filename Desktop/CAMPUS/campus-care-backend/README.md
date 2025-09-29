{"file_path":"c:\\Users\\DELL\\Desktop\\CAMPUS\\campus-care-backend\\README.md","CodeMarkdownLanguage":"markdown","Instruction":"Create README for the backend with setup instructions","code"># Campus Care Backend

A Node.js/Express backend for the Campus Care application with MongoDB integration for managing student complaints and events.

## Features

- **User Authentication**: JWT-based authentication for students and admins
- **Complaint Management**: Students can submit complaints, admins can manage them
- **Event Management**: Admins can create and manage events, students can view them
- **Role-based Access Control**: Different permissions for students and admins
- **MongoDB Integration**: Data persistence with Mongoose ODM

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **Database**: MongoDB (with Mongoose)
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Validation**: Express-validator

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or MongoDB Atlas for production)
- npm or yarn

### Installation

1. **Clone the repository and navigate to the backend directory:**

```bash
cd campus-care-backend
```

2. **Install dependencies:**

```bash
npm install
```

3. **Environment Setup:**

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Configuration
# For development (local MongoDB)
MONGODB_URI=mongodb://localhost:27017/campus-care

# For production (MongoDB Atlas) - UPDATE THIS WITH YOUR ACTUAL CONNECTION STRING
MONGODB_ATLAS_URI=mongodb+srv://your-username:your-password@cluster0.mongodb.net/campus-care?retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# Password Hashing
BCRYPT_ROUNDS=12

# Frontend URLs (for CORS)
# Update with your actual Vercel domain when deployed
FRONTEND_URL=https://your-frontend-domain.vercel.app
```

4. **Start MongoDB:**

For local development, make sure MongoDB is running on your system.

5. **Run the development server:**

```bash
npm run dev
```

The server will start on `http://localhost:5000`

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user (student)
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile (Protected)
- `PUT /api/auth/profile` - Update user profile (Protected)
- `PUT /api/auth/change-password` - Change password (Protected)

### Complaints

- `GET /api/complaints` - Get all complaints (Admin only)
- `GET /api/complaints/my-complaints` - Get user's complaints (Student)
- `GET /api/complaints/:id` - Get single complaint
- `POST /api/complaints` - Create new complaint (Student only)
- `PUT /api/complaints/:id/status` - Update complaint status (Admin only)
- `PUT /api/complaints/:id/assign` - Assign complaint to admin (Admin only)
- `GET /api/complaints/stats` - Get complaint statistics (Admin only)

### Events

- `GET /api/events` - Get all events (Public for published, Private for all)
- `GET /api/events/active` - Get active events (Public)
- `GET /api/events/:id` - Get single event
- `POST /api/events` - Create new event (Admin only)
- `PUT /api/events/:id` - Update event (Admin only)
- `DELETE /api/events/:id` - Delete event (Admin only)
- `POST /api/events/:id/register` - Register for event (Student only)
- `GET /api/events/stats` - Get event statistics (Admin only)

## Deployment

### Vercel + Render Setup

1. **Backend Deployment (Render):**
   - Connect your GitHub repository to Render
   - Set build command: `npm install && npm run build`
   - Set start command: `npm start`
   - Add environment variables in Render dashboard

2. **Frontend Deployment (Vercel):**
   - Connect your GitHub repository to Vercel
   - Update API base URL in frontend to point to your Render backend
   - Add environment variables in Vercel dashboard

3. **MongoDB Atlas:**
   - Set up a MongoDB Atlas cluster
   - Get your connection string
   - Add `MONGODB_ATLAS_URI` to your environment variables

## Project Structure

```
src/
├── config/
│   └── database.ts          # MongoDB connection
├── middleware/
│   ├── auth.ts             # JWT authentication middleware
│   └── errorHandler.ts     # Error handling middleware
├── models/
│   ├── User.ts             # User model
│   ├── Complaint.ts        # Complaint model
│   └── Event.ts            # Event model
├── routes/
│   ├── auth.ts             # Authentication routes
│   ├── complaints.ts       # Complaint management routes
│   └── events.ts           # Event management routes
└── server.ts               # Main application file
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT
