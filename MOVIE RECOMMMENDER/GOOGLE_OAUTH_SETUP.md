# Google OAuth Setup Guide

## Step 1: Create Google OAuth Credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable the Google+ API
4. Go to "Credentials" → "Create Credentials" → "OAuth 2.0 Client IDs"
5. Set Application type to "Web application"
6. Add Authorized JavaScript origins:
   - `http://localhost:3000` (for frontend)
   - `http://127.0.0.1:3000`
7. Add Authorized redirect URIs:
   - `http://localhost:3000/auth.html`
8. Copy the Client ID

## Step 2: Update Your Code

Replace `YOUR_GOOGLE_CLIENT_ID` in these files with your actual Client ID:

1. **Frontend**: `frontend/auth.html` (line with `client_id`)
2. **Backend**: `AuthController.java` (line with `setAudience`)

## Step 3: Test the Integration

1. Start your Spring Boot application
2. Open `auth.html` in browser
3. Click "Continue with Google" button
4. Complete Google authentication
5. User will be automatically created and logged in

## Benefits of Google OAuth

✅ **No password management** - Google handles security
✅ **Faster login** - One-click authentication  
✅ **Better UX** - Users don't need to remember passwords
✅ **Secure** - Industry-standard OAuth 2.0
✅ **Auto user creation** - New users created automatically