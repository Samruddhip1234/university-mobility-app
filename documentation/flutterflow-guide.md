# 📱 Flutterflow Setup Guide

## What is Flutterflow?
Flutterflow is a **visual development platform** that integrates with Firebase, allowing you to build apps without writing code (or with minimal code).

## Step 1: Create Flutterflow Project

1. Go to: https://www.flutterflow.io/
2. Sign up (Free tier available)
3. Create New Project
   - Name: University Carpool Rental
   - Template: Start from scratch
   - Platform: iOS + Android + Web

## Step 2: Connect to Firebase

1. In Flutterflow: Project Settings > Firebase
2. Click "Connect to Firebase"
3. Select your Firebase project
4. Authenticate
5. Flutterflow will auto-import your Firestore collections

## Step 3: Create Pages

### Authentication Screens
1. **Splash/Onboarding**
   - Logo
   - App name
   - Get Started button

2. **Signup Page**
   - Email input (with @college.ac.in validation)
   - Password input
   - Full Name input
   - Phone input
   - Agreement checkbox
   - Sign Up button
   - Link to Login

3. **Email Verification**
   - Send OTP button
   - OTP input (6 digits)
   - Timer (10 mins)
   - Resend button

4. **Login Page**
   - Email input
   - Password input
   - Remember me checkbox
   - Sign In button
   - Forgot Password link
   - Sign Up link

### Main App Screens

5. **Home/Dashboard**
   - Welcome message
   - Quick action buttons (Find Ride, Rent Vehicle)
   - Recent bookings
   - Upcoming trips

6. **Search Rides**
   - From location input
   - To location input
   - Date picker
   - Time picker
   - Passenger count
   - Search button
   - Available rides list

7. **Ride Details**
   - Driver info (photo, name, rating)
   - Vehicle details
   - Route on map
   - Pricing
   - Passenger list
   - Book button

8. **Ride Booking/Payment**
   - Booking summary
   - Payment details
   - QR code for GPay
   - Copy UPI ID button
   - Payment status

9. **Live Ride Tracking**
   - Map with driver location
   - Driver info
   - ETA
   - Contact buttons
   - Cancel button

10. **Search Vehicles**
    - Pickup location
    - Dropoff location
    - Dates
    - Vehicle list
    - Filter options

11. **Vehicle Details**
    - Photos gallery
    - Specifications
    - Features list
    - Pricing breakdown
    - Reviews
    - Book button

12. **Rental Checkout**
    - Booking summary
    - Price breakdown
    - Add-on options
    - Payment
    - Terms checkbox
    - Confirm button

13. **My Bookings**
    - Active bookings
    - Completed bookings
    - Cancelled bookings
    - Filter tabs

14. **Profile**
    - Profile photo
    - User info
    - Statistics
    - Badges
    - Edit button
    - Settings
    - Logout

15. **Chat/Messages**
    - Chat list
    - Message input
    - Send button
    - Real-time updates

16. **Notifications**
    - Notification list
    - Mark as read
    - Delete

17. **Help & Support**
    - FAQ search
    - Contact options
    - Report issue

## Step 4: Configure Collections in Flutterflow

1. In Flutterflow: Data > Firestore Collections
2. For each collection, map the fields:

### Users Collection Example
```
Field Name        Type      Display
────────────────────────────────────
uid               String    
email             String    ✓ (Show in list)
name              String    ✓
phone             String
profilePhoto      String    (Image field)
userType          String
emailVerified     Boolean
upiId             String
overallRating     Double    ✓
totalReviews      Int
createdAt         DateTime
```

Repeat for all collections: rides, vehicles, bookings, etc.

## Step 5: Build UI Components

### Reusable Components

1. **RideCard Component**
   - Driver avatar
   - Driver name & rating
   - Vehicle info
   - Route (From → To)
   - Price
   - Seats available

2. **VehicleCard Component**
   - Vehicle image
   - Make/Model
   - Price per day
   - Rating
   - Available count

3. **UserRating Component**
   - Star rating (1-5)
   - Review text
   - Timestamp
   - User avatar

4. **MapWidget Component**
   - Leaflet integration
   - Route display
   - Markers
   - ETA

## Step 6: Set up Backend Logic with Flutterflow Actions

### Action: Sign Up User
```
1. Validate email (@college.ac.in)
2. Create user with Firebase Auth
3. Create user document in Firestore
4. Send verification email
5. Navigate to email verification screen
```

### Action: Search Rides
```
1. Get user location
2. Firestore query:
   - Where: pickupLocation matches
   - Where: status == 'active'
   - Order by: departureTime
   - Limit: 20
3. Display results in list
```

### Action: Book Ride
```
1. Validate payment details
2. Generate GPay link
3. Create ride_booking document
4. Update ride seatsBooked
5. Create payment record
6. Show payment status
7. Generate payment QR code
```

### Action: Confirm Payment
```
1. Update payment status to 'confirmed'
2. Notify driver
3. Enable ride tracking
4. Update bookingStatus
```

## Step 7: Add Real-time Features

### Real-time Updates (Using Firestore listeners)

1. **Ride Tracking**
   - Listen to driver location updates
   - Update map in real-time
   - Show ETA

2. **Chat Messages**
   - Listen to messages collection
   - Real-time message display
   - Unread count

3. **Notifications**
   - Listen to user notifications
   - Show badge count

## Step 8: Mobile-Specific Features

### iOS & Android Only
- Location permissions
- Push notifications
- Camera access (for documents)
- Photo gallery access
- Background location tracking

## Step 9: Test the App

### Local Testing
1. Click "Run" in Flutterflow
2. Test all flows:
   - Sign up with college email
   - Search for rides
   - Book a ride
   - Make payment
   - Track ride

### Production Build
1. Flutterflow > Build > Production
2. iOS: Uses Xcode
3. Android: APK or Play Store
4. Web: Firebase Hosting

## Step 10: Deploy

### Deploy to Firebase Hosting (Web)
```
Flutterflow > Publish > Firebase Hosting
```

### Deploy to App Stores
```
Flutterflow > Publish > iOS App Store
Flutterflow > Publish > Google Play Store
```

## Flutterflow Best Practices

1. ✅ Use Components for reusable UI
2. ✅ Use Actions for business logic
3. ✅ Use app state for global variables
4. ✅ Optimize Firestore queries
5. ✅ Use pagination for large lists
6. ✅ Test on actual devices
7. ✅ Monitor Firestore usage
8. ✅ Use error handling in actions

## Common Issues

### Issue: Collections not appearing
**Fix:** Make sure Firestore rules allow read access

### Issue: Slow queries
**Fix:** Add Firestore indexes (Flutterflow will suggest)

### Issue: Payment flow not working
**Fix:** Ensure all fields match payment schema

## Need Help?
- Flutterflow Docs: https://docs.flutterflow.io/
- Firebase Docs: https://firebase.google.com/docs
- Community: https://community.flutterflow.io/
