# Firestore Database Schema

## Collections Structure

### 1. **users** Collection
Store all user profiles

```json
{
  "uid": "auth_user_id",
  "name": "Samruddhip Patel",
  "email": "samruddhip@college.ac.in",
  "phone": "+91-9876543210",
  "collegeId": "REG-2024-001",
  "profilePhoto": "url_to_image",
  "bio": "Engineering student, love carpooling",
  
  // User Type
  "userType": "student", // student, driver, owner, admin
  
  // Verification
  "emailVerified": true,
  "emailVerificationTime": "2026-05-10T10:00:00Z",
  "phoneVerified": true,
  "idVerified": false,
  
  // Payment Details
  "upiId": "9876543210@okhdfcbank",
  "upiVerified": true,
  "bankName": "HDFC Bank",
  
  // Ratings
  "overallRating": 4.8,
  "totalReviews": 24,
  "ridesCompleted": 32,
  "rentalCompleted": 5,
  
  // Account Status
  "isActive": true,
  "createdAt": "2026-01-15T10:00:00Z",
  "updatedAt": "2026-05-10T10:00:00Z",
  "lastLoginAt": "2026-05-10T09:30:00Z"
}
```

### 2. **rides** Collection
Active and completed rides

```json
{
  "rideId": "RDE-2026-05-10-001",
  "driverId": "user_uid_123",
  "driverName": "Raj Kumar",
  "driverRating": 4.8,
  "driverPhoto": "url",
  
  // Vehicle Details
  "vehicleModel": "Maruti Swift",
  "vehicleColor": "White",
  "registrationNumber": "DL-01-AB-1234",
  "seatsTotal": 4,
  "seatsBooked": 2,
  "seatsAvailable": 2,
  
  // Route
  "pickupLocation": "Delhi University Gate",
  "pickupLatitude": 28.5921,
  "pickupLongitude": 77.2064,
  "dropoffLocation": "Connaught Place",
  "dropoffLatitude": 28.6139,
  "dropoffLongitude": 77.2090,
  "distanceKm": 12.5,
  "durationMinutes": 30,
  
  // Timing
  "departureTime": "2026-05-10T08:15:00Z",
  "arrivalTime": "2026-05-10T08:45:00Z",
  "date": "2026-05-10",
  
  // Pricing
  "pricePerSeat": 50,
  "currency": "INR",
  
  // Rules
  "noSmoking": true,
  "musicAllowed": true,
  "detourAllowed": false,
  "petsFriendly": false,
  
  // Status
  "status": "active", // active, completed, cancelled
  "passengers": [
    { "userId": "uid_1", "name": "Passenger 1", "status": "confirmed" },
    { "userId": "uid_2", "name": "Passenger 2", "status": "pending" }
  ],
  
  "createdAt": "2026-05-10T08:00:00Z"
}
```

### 3. **ride_bookings** Collection
Individual ride bookings

```json
{
  "bookingId": "RDE-2026-05-10-001-P1",
  "rideId": "RDE-2026-05-10-001",
  "passengerId": "user_uid_456",
  "passengerName": "Samruddhip Patel",
  "driverId": "user_uid_123",
  
  // Payment
  "amount": 100,
  "currency": "INR",
  "paymentStatus": "pending", // pending, confirmed, failed
  "paymentMethod": "UPI",
  "paymentTo": "9876543210@okhdfcbank",
  "paymentTime": "2026-05-10T08:10:00Z",
  "driverConfirmed": false,
  
  // Ride Details
  "pickupLocation": "Delhi University Gate",
  "dropoffLocation": "Connaught Place",
  "departureTime": "2026-05-10T08:15:00Z",
  
  // Status
  "bookingStatus": "confirmed", // pending, confirmed, completed, cancelled
  "createdAt": "2026-05-10T08:05:00Z",
  "updatedAt": "2026-05-10T08:10:00Z"
}
```

### 4. **vehicles** Collection
Vehicles available for rental

```json
{
  "vehicleId": "VEH-001",
  "ownerId": "user_uid_789",
  "ownerName": "Priya Singh",
  "ownerRating": 4.9,
  
  // Vehicle Details
  "make": "Maruti Suzuki",
  "model": "Swift",
  "year": 2020,
  "color": "White",
  "registrationNumber": "DL-01-AB-5678",
  "fuelType": "Petrol",
  "transmission": "Manual",
  "capacity": 5,
  "mileage": "15 km/L",
  
  // Pricing
  "dailyRate": 1200,
  "hourlyRate": 150,
  "currency": "INR",
  
  // Features
  "airConditioning": true,
  "powerSteering": true,
  "powerWindows": true,
  "airbags": true,
  "abs": true,
  "bluetooth": true,
  
  // Availability
  "isAvailable": true,
  "unavailableDates": ["2026-05-12", "2026-05-13"],
  
  // Photos
  "photos": ["url1", "url2", "url3"],
  
  // Rating
  "rating": 4.7,
  "totalRentals": 156,
  
  "createdAt": "2026-01-10T10:00:00Z"
}
```

### 5. **rental_bookings** Collection
Individual vehicle rental bookings

```json
{
  "bookingId": "RNT-2026-05-10-001",
  "vehicleId": "VEH-001",
  "renterId": "user_uid_456",
  "renterName": "Samruddhip Patel",
  "ownerId": "user_uid_789",
  
  // Dates
  "pickupDate": "2026-05-10",
  "pickupTime": "10:00",
  "dropoffDate": "2026-05-12",
  "dropoffTime": "10:00",
  "durationDays": 2,
  
  // Locations
  "pickupLocation": "City Center",
  "dropoffLocation": "Airport",
  
  // Payment
  "dailyRate": 1200,
  "rentalDays": 2,
  "subtotal": 2400,
  "taxes": 432,
  "totalAmount": 2832,
  "securityDeposit": 5000,
  "currency": "INR",
  
  "paymentStatus": "pending", // pending, confirmed, completed
  "paymentMethod": "UPI",
  "paymentTime": "2026-05-10T10:15:00Z",
  
  // Status
  "bookingStatus": "confirmed", // pending, confirmed, active, completed, cancelled
  "pickupConfirmed": false,
  "dropoffConfirmed": false,
  
  // Document
  "licenseNumber": "DL-1234567890",
  "licenseExpiry": "2027-05-10",
  
  "createdAt": "2026-05-10T10:00:00Z"
}
```

## Indexes to Create

```
1. rides: driverId, status, departureTime
2. rides: pickupLatitude, pickupLongitude (for geo queries)
3. ride_bookings: passengerId, bookingStatus
4. ride_bookings: driverId, paymentStatus
5. rental_bookings: renterId, bookingStatus
6. rental_bookings: ownerId, bookingStatus
7. vehicles: ownerId, isAvailable
8. reviews: revieweeId, rating
9. chats: participants (array)
```
