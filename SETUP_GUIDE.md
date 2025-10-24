# GameHub - Quick Setup Guide

## 🚀 Getting Started (3 Easy Steps)

### Step 1: Install Dependencies
```bash
cd gamehub
npm install
```

### Step 2: Setup Firebase
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project (or use existing)
3. Enable Authentication:
   - Go to Authentication > Sign-in method
   - Enable **Email/Password**
   - Enable **Google**
4. Get your config:
   - Go to Project Settings > General
   - Scroll to "Your apps" > Web app
   - Copy the config values

5. Create `.env` file in the root (copy from `.env.example`):
```env
VITE_API_KEY=your_actual_api_key_here
VITE_AUTH_DOMAIN=your_actual_auth_domain_here
VITE_PROJECT_ID=your_actual_project_id_here
VITE_STORAGE_BUCKET=your_actual_storage_bucket_here
VITE_SENDER_ID=your_actual_sender_id_here
VITE_APP_ID=your_actual_app_id_here
```

### Step 3: Run the Project
```bash
npm run dev
```

Open http://localhost:5173 in your browser 🎮

---

## 📁 Project Structure
```
gamehub/
├─ src/
│  ├─ components/     # Reusable UI components
│  ├─ pages/          # Route pages
│  ├─ routes/         # Private route wrapper
│  ├─ context/        # Auth context
│  ├─ firebase/       # Firebase config
│  └─ main.jsx        # Entry point
├─ public/
├─ games.json         # Game data
└─ package.json
```

---

## ✨ Features Implemented
- ✅ Firebase Authentication (Email/Password + Google)
- ✅ Protected Routes (Game Details, Profile, Update Profile)
- ✅ Password Reset via Email
- ✅ Profile Update (Name + Photo)
- ✅ Responsive Design
- ✅ Framer Motion Animations
- ✅ Dynamic Title Updates
- ✅ Newsletter Subscription Form

---

## 🔥 Build for Production
```bash
npm run build
```

The `dist` folder will contain your production-ready files.

---

## 📝 Important Notes
- Don't commit `.env` file (already in .gitignore)
- Add your deployment domain to Firebase authorized domains
- Replace placeholder images in `games.json` with real game images
- Make at least 10 commits for your assignment

---

## 🎯 Assignment Checklist
- [x] Email/Password authentication
- [x] Google authentication
- [x] Protected routes
- [x] Profile page
- [x] Update profile functionality
- [x] Forgot password feature
- [x] Responsive design
- [x] Dynamic page titles
- [x] Error handling
- [x] Modern UI with animations

---

Good luck with your assignment! 🚀
