# TatGO Corporate Transport Management API Documentation

## Overview
TatGO is a B2B corporate transport management platform where:
1. **Corporate clients** submit transport bookings
2. **TAT company** assigns drivers with commercial rates  
3. **Real-time tracking** for customers to see driver location and details
4. **No billing calculations** - company handles commercials separately

## Authentication
All authenticated routes require Replit Auth session cookie.

### Auth Endpoints
```
GET /api/login - Start OAuth login flow
GET /api/logout - Logout and end session
GET /api/callback - OAuth callback handler
GET /api/auth/user - Get current user profile
```

## User Management

### User Types
- `customer` - Corporate clients who book transport
- `driver` - Professional drivers who accept assignments

### User Schema
```typescript
interface User {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  profileImageUrl?: string;
  userType: 'customer' | 'driver';
  phoneNumber?: string;
  isDriverOnline?: boolean; // Only for drivers
  vehicleType?: string;      // Only for drivers
  vehicleNumber?: string;    // Only for drivers
  licenseNumber?: string;    // Only for drivers
  rating?: number;           // Only for drivers
  createdAt: Date;
  updatedAt: Date;
}
```

### User Endpoints
```
POST /api/user/update-type
Body: { userType: 'customer' | 'driver' }
Updates user role between customer and driver
```

## Booking Management

### Booking Schema
```typescript
interface Booking {
  id: string;
  customerId: string;
  driverId?: string;
  status: 'pending' | 'confirmed' | 'in_progress' | 'completed' | 'cancelled';
  pickupLocation: string;      // GPS coordinates
  pickupAddress: string;       // Human-readable address
  dropoffLocation: string;     // GPS coordinates  
  dropoffAddress: string;      // Human-readable address
  scheduledTime: Date;
  estimatedArrival?: Date;
  actualPickupTime?: Date;
  actualDropoffTime?: Date;
  fare: number;               // In INR paisa (₹100 = 10000)
  distance?: number;          // In kilometers
  vehicleType?: string;       // sedan, suv, hatchback, luxury
  vehicleNumber?: string;
  notes?: string;
  createdAt: Date;
  updatedAt: Date;
}

interface BookingWithDetails extends Booking {
  customer: User;
  driver?: User;
}
```

### Booking Endpoints
```
POST /api/bookings
Body: InsertBooking (customerId auto-added from session)
Creates new corporate transport booking

GET /api/bookings
Returns: BookingWithDetails[]
Gets all bookings for current user

GET /api/bookings/active  
Returns: BookingWithDetails | null
Gets current active booking for user

GET /api/bookings/:id
Returns: BookingWithDetails
Gets specific booking by ID

PUT /api/bookings/:id
Body: Partial<Booking>
Updates booking details
```

## Driver Management (TAT Internal)

### Driver Endpoints
```
GET /api/drivers/available
Returns: User[]
Gets all online drivers available for assignment

GET /api/drivers/all
Returns: User[] 
Gets all registered drivers

POST /api/drivers/:driverId/assign
Body: { bookingId: string }
Assigns driver to specific booking

PUT /api/drivers/:driverId/status
Body: { isOnline: boolean }
Updates driver online/offline status
```

## Customer Management

### Customer Endpoints
```
GET /api/customers/all
Returns: User[]
Gets all registered corporate customers
```

## Analytics & Reporting

### Analytics Endpoints
```
GET /api/analytics/overview
Returns: {
  totalCustomers: number;
  totalDrivers: number;
  onlineDrivers: number;
  totalBookings: number;
}
Dashboard analytics for management
```

## Earnings (Driver Only)

### Earnings Schema
```typescript
interface Earning {
  id: string;
  driverId: string;
  bookingId: string;
  amount: number;      // Total fare in paisa
  commission?: number; // Platform commission
  netAmount?: number;  // Driver payout
  date: Date;
  status: 'pending' | 'paid';
}
```

### Earnings Endpoints
```
GET /api/earnings
Returns: Earning[]
Gets earnings for current driver

GET /api/earnings/daily-stats
Returns: {
  totalTrips: number;
  totalEarnings: number;
  totalHours: number;
}
Gets daily statistics for driver
```

## Support System

### Support Ticket Schema
```typescript
interface SupportTicket {
  id: string;
  userId: string;
  category: 'booking_issues' | 'payment_problems' | 'report_issue' | 'general';
  subject: string;
  description: string;
  status: 'open' | 'in_progress' | 'resolved' | 'closed';
  priority: 'low' | 'medium' | 'high';
  createdAt: Date;
  updatedAt: Date;
}
```

### Support Endpoints
```
POST /api/support/tickets
Body: InsertSupportTicket
Creates new support ticket

GET /api/support/tickets
Returns: SupportTicket[]
Gets support tickets for current user
```

## Development & Testing

### Sample Data
```
POST /api/seed-data
Seeds database with sample customers, drivers, and bookings
```

## Frontend Design Guidelines

### Customer Dashboard Should Show:
1. **Real-time Tracking Component** - Live driver location and ETA
2. **Corporate Booking Form** - Company details, pickup/dropoff, vehicle selection
3. **Active Trip Status** - Current booking with driver details
4. **Booking History** - Past corporate transport requests
5. **Driver Information** - Photo, name, phone, vehicle details, rating

### Driver Dashboard Should Show:
1. **Trip Assignments** - Bookings assigned by TAT management
2. **Online/Offline Toggle** - Availability status
3. **Current Trip** - Active booking details and navigation
4. **Earnings Summary** - Daily/weekly earnings overview
5. **Trip History** - Completed assignments

### Admin Dashboard (TAT Management) Should Show:
1. **Pending Assignments** - Corporate bookings awaiting driver assignment
2. **Available Drivers** - Online drivers ready for assignment
3. **Assignment Interface** - Drag-and-drop or click to assign drivers
4. **Analytics Overview** - Key metrics and statistics
5. **Real-time Operations** - Live status of all bookings and drivers

### Theme Support
- Light/Dark mode toggle
- BMW-inspired color scheme
- Mobile-first responsive design
- Corporate professional aesthetics

### Real-time Features (Future Enhancement)
- WebSocket for live location updates
- Push notifications for booking status
- Live chat between customers and drivers
- Real-time driver assignment notifications

## Error Handling
All endpoints return standard HTTP status codes:
- 200: Success
- 400: Bad Request (validation errors)
- 401: Unauthorized (login required)
- 403: Forbidden (access denied)
- 404: Not Found
- 500: Internal Server Error

Error Response Format:
```json
{
  "message": "Error description",
  "errors": [] // Optional validation errors
}
```