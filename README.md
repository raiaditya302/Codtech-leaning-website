# CodTech Learn - Frontend

A modern, responsive online learning platform built with React.js and Tailwind CSS.

## 🚀 Features

- **Modern UI/UX**: Clean, professional design with smooth animations
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **User Authentication**: JWT-based authentication with protected routes
- **Course Management**: Browse, search, and filter courses
- **Video Learning**: Integrated video player for course content
- **Progress Tracking**: Visual progress charts and learning analytics
- **Admin Dashboard**: Comprehensive admin panel for course and user management
- **Quiz Integration**: Auto-evaluated quizzes for course assessment

## 🛠️ Tech Stack

- **Frontend Framework**: React.js 18+
- **Styling**: Tailwind CSS 3.4+
- **Routing**: React Router DOM
- **UI Components**: Headless UI
- **Icons**: Heroicons
- **Animations**: Framer Motion
- **Charts**: Recharts
- **HTTP Client**: Axios
- **Authentication**: JWT with jwt-decode
- **Video Player**: React Player

## 📁 Project Structure

```
codtech-frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   ├── ProtectedRoute.js
│   │   └── AdminRoute.js
│   ├── contexts/
│   │   └── AuthContext.js
│   ├── pages/
│   │   ├── Home.js
│   │   ├── Login.js
│   │   ├── Register.js
│   │   ├── Courses.js
│   │   ├── CourseDetail.js
│   │   ├── Dashboard.js
│   │   └── AdminDashboard.js
│   ├── App.js
│   ├── index.js
│   └── index.css
├── package.json
├── tailwind.config.js
└── README.md
```

## 🚀 Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd codtech-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` file with your configuration:
   ```env
   REACT_APP_API_URL=http://localhost:5000/api
   REACT_APP_BACKEND_URL=http://localhost:5000
   REACT_APP_CLOUDINARY_CLOUD_NAME=your-cloud-name
   REACT_APP_CLOUDINARY_UPLOAD_PRESET=your-upload-preset
   ```

4. **Start development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

## 📱 Available Scripts

- `npm start` - Start development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm eject` - Eject from Create React App

## 🎨 Design System

### Colors
- **Primary**: Blue (#3B82F6)
- **Secondary**: Green (#10B981)
- **Accent**: Orange (#F59E0B)
- **Error**: Red (#EF4444)
- **Background**: Gray (#F9FAFB)

### Typography
- **Font Family**: Inter
- **Headings**: Font weights 600-700
- **Body**: Font weight 400

### Components
- **Buttons**: Primary, Secondary, and Ghost variants
- **Cards**: Glass effect with subtle shadows
- **Forms**: Clean input fields with validation
- **Navigation**: Responsive navbar with mobile menu

## 🔐 Authentication

The application uses JWT-based authentication with the following features:

- **Login/Register**: User authentication forms
- **Protected Routes**: Automatic redirection for unauthenticated users
- **Admin Routes**: Role-based access control
- **Token Management**: Automatic token refresh and expiry handling

### User Roles
- **Student**: Can browse courses, enroll, and track progress
- **Admin**: Can manage courses, users, and view analytics

## 📊 Features Overview

### Home Page
- Hero section with call-to-action
- Feature highlights
- Statistics showcase
- Benefits section

### Course Catalog
- Search and filter functionality
- Course cards with ratings and pricing
- Category and level filtering

### Course Details
- Video player integration
- Lesson navigation
- Quiz components
- Progress tracking

### User Dashboard
- Learning statistics
- Progress charts
- Enrolled courses
- Recent activity

### Admin Dashboard
- Analytics overview
- Course management
- User management
- Revenue tracking

## 🔧 Configuration

### Tailwind CSS
The project uses Tailwind CSS with custom configuration:
- Custom color palette
- Custom animations
- Form styling plugin
- Responsive breakpoints

### Environment Variables
Configure the following in your `.env` file:
- `REACT_APP_API_URL`: Backend API URL
- `REACT_APP_CLOUDINARY_*`: Cloudinary configuration for video streaming
- `REACT_APP_JWT_SECRET`: JWT secret key

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

### Deploy to Netlify
1. Build the project: `npm run build`
2. Upload the `build` folder to Netlify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔄 Backend Integration

This frontend is designed to work with a Node.js/Express.js backend. The backend should provide:

- User authentication endpoints
- Course management APIs
- Video upload and streaming
- Progress tracking
- Admin functionality

## 🎯 Roadmap

- [ ] Real-time notifications
- [ ] Discussion forums
- [ ] Certificate generation
- [ ] Mobile app
- [ ] Advanced analytics
- [ ] Multi-language support 