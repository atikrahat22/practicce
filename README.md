# 🎮 GameHub - Indie Game Library

**Assignment Category:** Lotus (Assignment 9)

A vibrant, engaging online library for discovering and supporting indie game developers. Browse through curated indie games, explore detailed information, and find your next favorite game!

---

## 🌐 Live URL
**Live Site:** [Add your deployment URL here]

**GitHub Repository:** [Add your GitHub repo URL here]

---

## 📋 Project Purpose

GameHub is designed to be a comprehensive platform where gamers can:
- Discover amazing indie games from various genres
- Read detailed reviews and ratings
- Access download/purchase links for games
- Manage their gaming profile
- Stay updated with the latest indie game releases through newsletter

---

## ✨ Key Features

### 🔐 Authentication System
- **Email/Password Authentication** - Secure registration and login
- **Google OAuth Integration** - Quick sign-in with Google account
- **Password Reset Functionality** - Functional forgot password with email redirect
- **Protected Routes** - Game details accessible only to logged-in users
- **Profile Management** - Update name and profile photo

### 🎯 Core Functionality
1. **Dynamic Game Library** - Browse 8+ indie games with detailed information
2. **Popular Games Section** - Top 6 games sorted by ratings on homepage
3. **All Reviews Page** - Complete game collection with filtering and sorting
4. **Game Details Page** - Protected route showing full game information
5. **Newsletter Subscription** - Stay updated with indie game news
6. **Responsive Design** - Fully responsive on mobile, tablet, and desktop
7. **Dynamic Page Titles** - Tab title changes based on current page

### 🎨 Design & UX
- **Vibrant Urban Theme** - Modern gradient-based UI design
- **Framer Motion Animations** - Smooth transitions and micro-interactions
- **Interactive Elements** - Hover effects, smooth scrolling, and transitions
- **User Engagement Focus** - Intuitive navigation and clear CTAs

---

## 📦 NPM Packages Used

```json
{
  "dependencies": {
    "firebase": "^10.0.0",           // Authentication & Backend
    "framer-motion": "^10.0.0",      // Animations (Challenge requirement)
    "react": "^18.2.0",              // UI Library
    "react-dom": "^18.2.0",          // React DOM
    "react-router-dom": "^6.14.1"    // Routing
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0", // Vite React plugin
    "vite": "^5.0.0"                  // Build tool
  }
}
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase account

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd gamehub
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project
   - Enable Authentication:
     - Email/Password provider
     - Google provider
   - Get your Firebase config from Project Settings

4. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   VITE_API_KEY=your_api_key
   VITE_AUTH_DOMAIN=your_auth_domain
   VITE_PROJECT_ID=your_project_id
   VITE_STORAGE_BUCKET=your_storage_bucket
   VITE_SENDER_ID=your_sender_id
   VITE_APP_ID=your_app_id
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open in browser**
   ```
   http://localhost:5173
   ```

---

## 🏗️ Project Structure

```
gamehub/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.jsx          # Navigation with auth
│   │   ├── Footer.jsx          # Footer component
│   │   ├── GameCard.jsx        # Game display card
│   │   └── Banner.jsx          # Animated banner
│   ├── pages/
│   │   ├── Home.jsx            # Homepage
│   │   ├── AllReviews.jsx      # All games page (Additional route)
│   │   ├── GameDetails.jsx     # Protected game details
│   │   ├── Login.jsx           # Login page
│   │   ├── Register.jsx        # Registration page
│   │   ├── Profile.jsx         # User profile (Protected)
│   │   ├── UpdateProfile.jsx   # Update profile (Protected)
│   │   ├── ForgotPassword.jsx  # Password reset
│   │   └── NotFound.jsx        # 404 page
│   ├── routes/
│   │   └── PrivateRoute.jsx    # Protected route wrapper
│   ├── context/
│   │   └── AuthContext.jsx     # Authentication context
│   ├── firebase/
│   │   └── firebase.config.js  # Firebase configuration
│   ├── App.jsx                 # Main app component
│   ├── main.jsx                # Entry point
│   └── index.css               # Global styles
├── games.json                  # Game data
├── package.json
├── vite.config.js
└── README.md
```

---

## 🔒 Environment Variables Security

All Firebase configuration keys are secured using environment variables:
- Variables are prefixed with `VITE_` for Vite compatibility
- `.env` file is gitignored to prevent exposure
- `.env.example` provided as template
- Fallback values prevent app crashes during development

---

## 📱 Responsive Design

The website is fully responsive across all devices:
- **Mobile** (< 480px) - Single column layout, optimized touch targets
- **Tablet** (480px - 768px) - 2-column grid, adjusted spacing
- **Desktop** (> 768px) - Multi-column grid, full features

---

## 🎯 Assignment Requirements Checklist

- ✅ **10+ Meaningful Git Commits** with descriptive messages
- ✅ **Comprehensive README.md** with all required information
- ✅ **Fully Responsive** on mobile, tablet, and desktop
- ✅ **Environment Variables** for Firebase configuration
- ✅ **Unique Vibrant Design** with urban theme and gradients
- ✅ **Hosted Application** (Add your deployment link)
- ✅ **Firebase Authorized Domains** configured
- ✅ **Framer Motion Animations** implemented
- ✅ **Functional Forgot Password** with Gmail redirect
- ✅ **Update Profile Feature** with name and photo
- ✅ **Additional Route** - All Reviews page
- ✅ **Dynamic Page Titles** on all routes
- ✅ **Protected Routes** for authenticated content
- ✅ **404 Page** for invalid routes

---

## 🚀 Deployment

### Deploy to Netlify

1. Build the project:
   ```bash
   npm run build
   ```

2. Deploy the `dist` folder to Netlify

3. Add environment variables in Netlify dashboard

4. Add your Netlify domain to Firebase authorized domains

### Deploy to Vercel/Surge

Similar steps - build first, then deploy the `dist` folder.

---

## 🐛 Known Issues & Solutions

**Issue:** Blank page on load
- **Solution:** Ensure `.env` file is created with Firebase credentials

**Issue:** 404 on page refresh
- **Solution:** Configure redirects for SPA (already handled in deployment)

---

## 👨‍💻 Developer

**Name:** [Your Name]  
**Email:** [Your Email]  
**Assignment:** Assignment 9 - Lotus Category

---

## 📄 License

This project is created for educational purposes as part of Assignment 9.

---

## 🙏 Acknowledgments

- Firebase for authentication services
- Unsplash for game images
- Framer Motion for animations
- React Router for routing
- Vite for blazing fast development

---

**Happy Gaming! 🎮**
