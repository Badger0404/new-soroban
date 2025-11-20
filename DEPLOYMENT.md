# Firebase Deployment Guide

This guide covers deploying the Soroban Mental Arithmetic application to Firebase Hosting (Free Tier).

## Prerequisites

- Firebase account (free)
- Firebase CLI installed globally
- Built Next.js application (static export)

## Step 1: Install Firebase CLI

```bash
npm install -g firebase-tools
```

Verify installation:
```bash
firebase --version
```

## Step 2: Login to Firebase

```bash
firebase login
```

This will open your browser for Google authentication.

## Step 3: Initialize Firebase Project

Navigate to your project directory:
```bash
cd saroban
```

Initialize Firebase:
```bash
firebase init
```

Select the following options:
1. **Which Firebase features do you want to set up?**
   - [x] Hosting
   - [x] Firestore (if you want online leaderboards)

2. **Select a Firebase project:**
   - Create a new project OR select existing project

3. **What do you want to use as your public directory?**
   - Enter: `out`

4. **Configure as a single-page app (rewrite all urls to /index.html)?**
   - Yes

5. **Set up automatic builds and deploys with GitHub?**
   - No (or Yes if you want CI/CD)

6. **File out/index.html already exists. Overwrite?**
   - No

## Step 4: Configure Firestore (Optional)

If you want online leaderboards:

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Select your project
3. Click "Firestore Database" in left sidebar
4. Click "Create database"
5. Start in production mode
6. Choose location (closest to your users)

Deploy security rules:
```bash
firebase deploy --only firestore:rules
```

## Step 5: Enable Authentication (Optional)

For online leaderboards:

1. Go to Firebase Console → Authentication
2. Click "Get started"
3. Enable "Anonymous" provider
4. Save

## Step 6: Build Your Application

```bash
npm run build
```

This creates an optimized static build in the `out/` directory.

Verify build:
```bash
ls out/
# You should see index.html, _next/, etc.
```

## Step 7: Deploy to Firebase

```bash
firebase deploy --only hosting
```

You'll see output like:
```
✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/YOUR_PROJECT/overview
Hosting URL: https://YOUR_PROJECT.web.app
```

## Step 8: Test Your Deployment

Visit the Hosting URL shown in the deployment output.

Test:
- ✅ Home page loads
- ✅ Navigation works
- ✅ Training modes function
- ✅ Voice features work (enable microphone permission)
- ✅ PWA install prompt appears
- ✅ Install as PWA on mobile

## Custom Domain (Optional)

### Add Custom Domain

1. Go to Firebase Console → Hosting
2. Click "Add custom domain"
3. Enter your domain (e.g., `soroban.yourdomain.com`)
4. Verify ownership (add TXT record to DNS)
5. Add A/AAAA records provided by Firebase

DNS configuration example:
```
Type: A
Name: soroban
Value: 151.101.1.195

Type: A
Name: soroban
Value: 151.101.65.195
```

SSL certificate is provisioned automatically (may take up to 24 hours).

## CI/CD with GitHub Actions (Optional)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Firebase

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build
        run: npm run build
        
      - name: Deploy to Firebase
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          channelId: live
          projectId: YOUR_PROJECT_ID
```

Add Firebase service account secret to GitHub:
1. Generate service account in Firebase Console
2. Add to GitHub repo → Settings → Secrets → Actions
3. Name: `FIREBASE_SERVICE_ACCOUNT`

## Monitoring

### Check Deployment Status

```bash
firebase hosting:sites:list
```

### View Logs

Go to Firebase Console → Hosting → Usage tab

### Analytics (Optional)

Enable Google Analytics in Firebase Console for visitor tracking.

## Rollback

### List Releases

```bash
firebase hosting:clone PROJECT_ID:TARGET --only hosting
```

### Rollback to Previous Version

```bash
firebase hosting:rollback
```

Or use Firebase Console → Hosting → Release history → Rollback

## Free Tier Limits

Firebase Free (Spark) Plan includes:
- **Hosting**: 10 GB storage, 360 MB/day transfer
- **Firestore**: 1 GB storage, 50K reads/20K writes per day
- **Authentication**: Unlimited users

For the Soroban app, this is sufficient for ~1000-5000 daily users.

## Troubleshooting

**Build fails:**
```bash
rm -rf .next out node_modules
npm install
npm run build
```

**Deploy fails:**
```bash
firebase logout
firebase login
firebase deploy --only hosting
```

**404 errors after deploy:**
- Check `firebase.json` rewrites configuration
- Ensure `out/` directory exists and contains files
- Verify all routes are included in static export

**PWA not working:**
- Ensure HTTPS (Firebase Hosting uses HTTPS by default)
- Check `manifest.json` is accessible at `/manifest.json`
- Verify service worker is registered

**Firestore permission denied:**
- Check security rules are deployed
- Verify authentication is enabled
- Test rules in Firebase Console → Firestore → Rules → Playground

## Performance Optimization

### Enable Compression

Already configured in `firebase.json`:
```json
{
  "headers": [
    {
      "source": "**/*.@(js|css)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

### CDN

Firebase Hosting automatically uses Google's global CDN. No additional configuration needed.

## Cost Estimation

Typical monthly costs for 10,000 users:
- Hosting: Free (within limits)
- Firestore: Free (with 50% read cache hit)
- Total: $0-5/month

## Support

For Firebase-specific issues:
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Support](https://firebase.google.com/support)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/firebase)

## Next Steps

1. Set up monitoring and analytics
2. Configure custom domain
3. Enable Cloud Functions for advanced features
4. Set up automated backups for Firestore
5. Implement A/B testing with Firebase Remote Config

---

Happy deploying! 🚀
