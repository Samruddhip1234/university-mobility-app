# 🔥 Firebase Setup Guide for University Carpool App

## Step 1: Create Firebase Project

### 1.1 Go to Firebase Console
- Visit: https://console.firebase.google.com/
- Click "Add Project"

### 1.2 Project Details
```
Project Name: University Carpool Rental
Organization: (optional)
Location: (Select your region)
```

### 1.3 Enable Google Analytics
- ☑️ Enable Google Analytics for this project
- Select "Create a new Google Analytics account"
- Account Name: University Carpool Analytics

## Step 2: Enable Authentication

### 2.1 Set up Email/Password Auth
1. Go to: Authentication > Sign-in method
2. Click "Email/Password"
3. Toggle ON for "Email/Password"
4. Enable "Email link (passwordless sign-in)" (Optional)
5. Save

### 2.2 Add Custom Claims (For College Email Verification)
1. Go to: Authentication > Users
2. Create test user:
   - Email: test@college.ac.in
   - Password: Test@123

## Step 3: Create Firestore Database

### 3.1 Initialize Firestore
1. Go to: Firestore Database
2. Click "Create database"
3. Choose location: (Select closest to users)
4. Security rules: **Start in test mode** (for development)

### 3.2 Set up Collections
1. Create these collections:
   - users
   - rides
   - ride_bookings
   - vehicles
   - rental_bookings
   - payments
   - chats
   - reviews
   - notifications

### 3.3 Import Security Rules
1. Go to: Firestore > Rules
2. Copy entire content from `firebase/firestore-rules.txt`
3. Publish

## Step 4: Set up Cloud Storage

### 4.1 Initialize Storage
1. Go to: Storage
2. Click "Get started"
3. Security rules: Use default (we'll update)

### 4.2 Create Storage Folders
```
gs://project-id.appspot.com/
├── users/
│   ├── {uid}/
│   │   └── profile-photos/
├── rides/
│   └── {rideId}/
├── vehicles/
│   ├── {vehicleId}/
│   │   └── photos/
├── documents/
│   ├── {uid}/
│   │   ├── license/
│   │   └── id/
└── payments/
    └── {paymentId}/
        └── proofs/
```

### 4.3 Update Storage Rules
```firebase
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth.uid == userId;
    }
    match /vehicles/{vehicleId}/{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                      exists(/databases/(default)/documents/vehicles/{vehicleId}/ownerId);
    }
    match /documents/{userId}/{allPaths=**} {
      allow read, write: if request.auth.uid == userId;
    }
  }
}
```

## Step 5: Set up Authentication Providers

### 5.1 Enable Google Sign-in
1. Authentication > Sign-in method
2. Google > Enable
3. Add project name and support email

### 5.2 Configure Email Verification
1. Go to: Project Settings > Templates
2. Customize email verification template:

**Subject:** Verify your email for University Carpool App

**Body:**
```
Hello,

Welcome to University Carpool & Rental Service!

Please verify your college email address to continue:

[LINK]

Your email should be in format: yourname@college.ac.in

If you didn't create this account, please ignore this email.

Best regards,
University Carpool Team
```

## Step 6: Set up Cloud Functions (Optional but Recommended)

### 6.1 Initialize Functions
```bash
firebase init functions
```

### 6.2 Create Essential Functions

**Function 1: Validate College Email**
```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');

const db = admin.firestore();
const auth = admin.auth();

exports.validateCollegeEmail = functions.auth.user().onCreate(async (user) => {
  const email = user.email;
  
  if (!email.endsWith('@college.ac.in')) {
    // Delete user if not college email
    await auth.deleteUser(user.uid);
    throw new Error('Only college emails allowed');
  }
  
  // Create user document
  await db.collection('users').doc(user.uid).set({
    uid: user.uid,
    email: email,
    emailVerified: false,
    name: '',
    phone: '',
    profilePhoto: '',
    userType: 'student',
    createdAt: admin.firestore.FieldValue.serverTimestamp(),
    updatedAt: admin.firestore.FieldValue.serverTimestamp()
  });
});
```

**Function 2: Create Chat on First Message**
```javascript
exports.createChatOnMessage = functions.firestore
  .document('chats/{chatId}/messages/{messageId}')
  .onCreate(async (snap, context) => {
    const message = snap.data();
    const { chatId } = context.params;
    
    // Update last message
    await admin.firestore().collection('chats').doc(chatId).update({
      lastMessage: message.message,
      lastMessageTime: admin.firestore.FieldValue.serverTimestamp()
    });
  });
```

**Function 3: Calculate Ride Ratings Automatically**
```javascript
exports.updateUserRating = functions.firestore
  .document('reviews/{reviewId}')
  .onCreate(async (snap) => {
    const review = snap.data();
    const { revieweeId } = review;
    
    const reviewsSnapshot = await admin.firestore()
      .collection('reviews')
      .where('revieweeId', '==', revieweeId)
      .get();
    
    let totalRating = 0;
    reviewsSnapshot.forEach(doc => {
      totalRating += doc.data().rating;
    });
    
    const averageRating = totalRating / reviewsSnapshot.size;
    
    await admin.firestore().collection('users').doc(revieweeId).update({
      overallRating: averageRating,
      totalReviews: reviewsSnapshot.size
    });
  });
```

## Step 7: Deploy

```bash
# Deploy functions
firebase deploy --only functions

# Deploy firestore rules
firebase deploy --only firestore:rules

# Deploy storage rules
firebase deploy --only storage
```

## Step 8: Get Your Firebase Config

1. Go to: Project Settings (⚙️ icon)
2. Scroll to: "Your apps"
3. Click: "</> Web"
4. Copy the config object
5. Paste in `firebase/firebase-config.js`

## Step 9: Set up Environment Variables

Create `.env` file:
```env
REACT_APP_FIREBASE_API_KEY=YOUR_API_KEY
REACT_APP_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your-project-id
REACT_APP_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=YOUR_SENDER_ID
REACT_APP_FIREBASE_APP_ID=YOUR_APP_ID
```

## Step 10: Set up Firestore Indexes

Firebase will auto-create indexes when needed, but for production, pre-create:

1. Go to: Firestore > Indexes
2. Create composite indexes from `firebase/firestore-schema.md`

## Step 11: Testing

### Test Email Verification Flow
1. Sign up with test@college.ac.in
2. Should receive verification email
3. Verify email
4. Check `users` collection for `emailVerified: true`

### Test Ride Creation
1. Create a test ride in Firestore
2. Check rides collection
3. Verify structure matches schema

## Step 12: Enable Hosting (Optional)

```bash
firebase init hosting
firebase deploy --only hosting
```

## ✅ Verification Checklist

- [ ] Firebase project created
- [ ] Authentication enabled (Email/Password, Google)
- [ ] Firestore database created
- [ ] All collections created
- [ ] Security rules deployed
- [ ] Cloud Storage enabled
- [ ] Cloud Functions deployed
- [ ] Firebase config saved
- [ ] Environment variables set
- [ ] Email verification working
- [ ] Test ride created successfully

## 🎉 You're Ready!

Your Firebase backend is now ready for Flutterflow integration!

## Common Issues & Fixes

### Issue: "Email not in allowed domain"
**Fix:** Update `firestore-rules.txt` to match your college domain:
```
request.resource.data.email.matches('.*@your-college\\.ac\\.in')
```

### Issue: "Cloud Functions timeout"
**Fix:** Increase timeout in `firebase.json`:
```json
{
  "functions": {
    "timeout": 540,
    "memory": 512
  }
}
```

### Issue: "Storage permission denied"
**Fix:** Check storage rules and auth state

## Support
For Firebase help: https://firebase.google.com/support
