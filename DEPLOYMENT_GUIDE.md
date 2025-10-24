# 🚀 Deployment Guide - GameHub

## Prerequisites
- ✅ Firebase project configured
- ✅ `.env` file created with Firebase credentials
- ✅ All features tested locally
- ✅ Git repository initialized with 10+ commits

---

## Option 1: Deploy to Netlify (Recommended)

### Step 1: Build the Project
```bash
npm run build
```
This creates a `dist` folder with production files.

### Step 2: Deploy via Netlify CLI

**Install Netlify CLI:**
```bash
npm install -g netlify-cli
```

**Login to Netlify:**
```bash
netlify login
```

**Deploy:**
```bash
netlify deploy --prod
```

Select the `dist` folder when prompted.

### Step 3: Configure Environment Variables

1. Go to Netlify Dashboard → Your Site → Site Settings
2. Navigate to "Build & Deploy" → "Environment Variables"
3. Add all your Firebase environment variables:
   - `VITE_API_KEY`
   - `VITE_AUTH_DOMAIN`
   - `VITE_PROJECT_ID`
   - `VITE_STORAGE_BUCKET`
   - `VITE_SENDER_ID`
   - `VITE_APP_ID`

### Step 4: Update Firebase Authorized Domains

1. Go to Firebase Console → Authentication → Settings
2. Scroll to "Authorized domains"
3. Click "Add domain"
4. Add your Netlify domain (e.g., `your-app.netlify.app`)

### Step 5: Trigger Redeploy

After adding environment variables, trigger a new deploy in Netlify dashboard.

---

## Option 2: Deploy to Vercel

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Deploy
```bash
vercel
```

Follow the prompts and select your project settings.

### Step 3: Add Environment Variables
```bash
vercel env add VITE_API_KEY
vercel env add VITE_AUTH_DOMAIN
# ... add all other variables
```

### Step 4: Redeploy
```bash
vercel --prod
```

### Step 5: Update Firebase
Add your Vercel domain to Firebase authorized domains.

---

## Option 3: Deploy to Firebase Hosting

### Step 1: Install Firebase CLI
```bash
npm install -g firebase-tools
```

### Step 2: Login
```bash
firebase login
```

### Step 3: Initialize Firebase Hosting
```bash
firebase init hosting
```

Select:
- Use existing project (your Firebase project)
- Public directory: `dist`
- Configure as single-page app: `Yes`
- Set up automatic builds: `No`

### Step 4: Build and Deploy
```bash
npm run build
firebase deploy
```

---

## Post-Deployment Checklist

### ✅ Test All Features
- [ ] Homepage loads correctly
- [ ] Banner animations work
- [ ] All games display properly
- [ ] Login with email/password works
- [ ] Google login works
- [ ] Registration works
- [ ] Forgot password sends email
- [ ] Protected routes redirect to login
- [ ] Game details page loads
- [ ] Profile page shows user info
- [ ] Update profile works
- [ ] All Reviews page filters/sorts
- [ ] Logout works
- [ ] 404 page shows for invalid routes
- [ ] Page titles change dynamically
- [ ] Responsive on mobile/tablet/desktop

### ✅ Update README
Replace placeholders in README.md:
- Live URL
- GitHub repository URL
- Your name and email

### ✅ Final Git Push
```bash
git add .
git commit -m "Update README with deployment URLs"
git push origin main
```

---

## Common Issues & Solutions

### Issue: Blank page after deployment
**Solution:** Check if environment variables are set correctly in hosting platform.

### Issue: 404 on page refresh
**Solution:** Ensure `_redirects` file exists in `public` folder and `netlify.toml` is configured.

### Issue: Firebase authentication not working
**Solution:** Add deployment domain to Firebase authorized domains.

### Issue: Images not loading
**Solution:** Check if image URLs are accessible and not blocked by CORS.

---

## Performance Optimization

After deployment, check:
- Lighthouse score (aim for 90+)
- Page load time (should be < 3s)
- Mobile responsiveness
- SEO basics

---

## Submission Checklist

Before submitting your assignment:

- [ ] Live site is accessible
- [ ] GitHub repository is public
- [ ] README has live URL and repo URL
- [ ] 10+ meaningful commits visible
- [ ] All features work on live site
- [ ] Responsive on all devices
- [ ] Firebase authentication works
- [ ] Environment variables are secure
- [ ] No console errors on live site

---

**Congratulations! Your GameHub is now live! 🎉**
