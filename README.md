# 📱 Phone & OTP Submission Website

A simple website to collect phone numbers and OTPs with an admin panel for viewing submissions.

## Features ✨

- 📱 **Simple submission form** - Users can submit phone numbers and OTPs
- 🔐 **Secure admin panel** - Password protected (Password: `9935`)
- 📊 **Dashboard** - View all submissions in a beautiful table
- 🔄 **Real-time sync** - Data updates in real-time
- 📋 **Copy to clipboard** - Quick copy functionality
- 🗑️ **Delete submissions** - Remove individual entries
- 🎨 **Responsive design** - Works on mobile and desktop

## Setup Instructions 🚀

### Step 1: Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a new project" or "Add project"
3. Name your project (e.g., "phone-otp-collector")
4. Click "Create project"

### Step 2: Get Firebase Configuration
1. In Firebase Console, click the gear icon → Project Settings
2. Scroll down to find your Firebase config
3. Copy the configuration object

### Step 3: Update Firebase Config
1. Open `index.html` and find the `firebaseConfig` object
2. Replace it with your Firebase configuration
3. Do the same for `admin.html`

### Step 4: Enable Realtime Database
1. In Firebase Console, go to **Realtime Database**
2. Click "Create Database"
3. Start in **Test mode** (for development)
4. Choose your region and click "Enable"

### Step 5: Set Database Rules (Security)
1. Go to **Realtime Database** → **Rules** tab
2. Replace with:
```json
{
  "rules": {
    "submissions": {
      ".read": false,
      ".write": true,
      ".validate": true
    }
  }
}
```
3. Click "Publish"

### Step 6: Deploy to Netlify
1. Create a GitHub repository with these files
2. Go to [Netlify](https://app.netlify.com/)
3. Click "New site from Git"
4. Connect your GitHub repository
5. Deploy!

**OR** use Netlify CLI:
```bash
npm install -g netlify-cli
netlify deploy
```

## File Structure 📁
```
project64/
├── index.html          # Main submission form
├── admin.html          # Admin dashboard
├── README.md          # This file
└── netlify.toml       # Netlify configuration
```

## Usage 📝

### For Users:
1. Go to your deployed website
2. Enter phone number and OTP
3. Click Submit
4. See success message

### For Admin:
1. Click "Admin Panel" link on the form
2. Enter password: `9935`
3. View all submissions in real-time
4. Copy or delete entries as needed
5. Click Refresh to reload data

## Important Notes ⚠️

- **Security**: This is for basic use. For production, add proper authentication
- **Database**: Free tier has limits. Monitor your usage
- **Password**: Change the admin password from `9935` to something secure
- **Data Privacy**: Users' data is stored in your Firebase database

## Troubleshooting 🔧

### Data not saving?
- Check Firebase Configuration
- Check if Realtime Database is enabled
- Check database rules

### Admin login not working?
- Clear browser cache (Ctrl+Shift+Del)
- Check localStorage is enabled
- Verify password is exactly `9935`

### Deployment issues?
- Make sure all files are in repository
- Check Netlify build logs
- Verify Firebase config is correct

## Support 💬
For issues, check your browser console (F12) for error messages.

---
**Ready to deploy!** Follow the setup steps and deploy to Netlify. 🎉
