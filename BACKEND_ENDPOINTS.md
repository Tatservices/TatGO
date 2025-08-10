# TatGO Backend API Endpoints & Data Creation Guide

## Base URL
All endpoints are available at: `http://localhost:5000`

## Authentication Required Endpoints
These endpoints require Replit Auth session (login via `/api/login`):
- All `/api/user/*` endpoints
- All `/api/bookings/*` endpoints  
- All `/api/earnings/*` endpoints
- All `/api/support/*` endpoints

## Public Endpoints (No Auth Required)

### 1. Data Seeding
```bash
# Seed sample data (customers, drivers, bookings)
curl -X POST http://localhost:5000/api/seed-data
```

### 2. Driver Management (Admin)
```bash
# Get all drivers
curl http://localhost:5000/api/drivers/all

# Get available drivers
curl http://localhost:5000/api/drivers/available

# Update driver status
curl -X PUT http://localhost:5000/api/drivers/DRIVER_ID/status \
  -H "Content-Type: application/json" \
  -d '{"isOnline": true}'

# Assign driver to booking
curl -X POST http://localhost:5000/api/drivers/DRIVER_ID/assign \
  -H "Content-Type: application/json" \
  -d '{"bookingId": "BOOKING_ID"}'
```

### 3. Customer Management (Admin)
```bash
# Get all customers
curl http://localhost:5000/api/customers/all
```

### 4. Analytics
```bash
# Get overview analytics
curl http://localhost:5000/api/analytics/overview
```

## Protected Endpoints (Require Authentication)

### User Management
```bash
# Get current user profile
curl http://localhost:5000/api/auth/user

# Update user type (customer/driver)
curl -X POST http://localhost:5000/api/user/update-type \
  -H "Content-Type: application/json" \
  -d '{"userType": "driver"}'
```

### Booking Management
```bash
# Create new booking
curl -X POST http://localhost:5000/api/bookings \
  -H "Content-Type: application/json" \
  -d '{
    "pickupLocation": "12.9716,77.5946",
    "pickupAddress": "MG Road, Bangalore",
    "dropoffLocation": "12.9698,77.7500", 
    "dropoffAddress": "Whitefield, Bangalore",
    "scheduledTime": "2025-01-20T10:00:00.000Z",
    "fare": 50000,
    "vehicleType": "sedan"
  }'

# Get user bookings
curl http://localhost:5000/api/bookings

# Get active booking
curl http://localhost:5000/api/bookings/active

# Get specific booking
curl http://localhost:5000/api/bookings/BOOKING_ID

# Update booking
curl -X PUT http://localhost:5000/api/bookings/BOOKING_ID \
  -H "Content-Type: application/json" \
  -d '{"status": "confirmed"}'
```

### Earnings (Driver Only)
```bash
# Get driver earnings
curl http://localhost:5000/api/earnings

# Get daily stats
curl http://localhost:5000/api/earnings/daily-stats
```

### Support Tickets
```bash
# Create support ticket
curl -X POST http://localhost:5000/api/support/tickets \
  -H "Content-Type: application/json" \
  -d '{
    "category": "booking_issues",
    "subject": "Trip cancellation issue",
    "description": "Need help with cancelled trip refund"
  }'

# Get user support tickets
curl http://localhost:5000/api/support/tickets
```

## Direct Database User Creation

Since you want to create users and drivers directly, you can use the PostgreSQL database commands:

### Create Customer User
```sql
INSERT INTO users (id, email, first_name, last_name, user_type, phone_number) 
VALUES ('customer-001', 'customer@company.com', 'John', 'Smith', 'customer', '+91 98765 43210');
```

### Create Driver User
```sql
INSERT INTO users (id, email, first_name, last_name, user_type, phone_number, vehicle_type, vehicle_number, license_number, is_driver_online) 
VALUES ('driver-001', 'driver@example.com', 'Raj', 'Kumar', 'driver', '+91 98765 43211', 'sedan', 'KA01AB1234', 'DL123456789', true);
```

### Create Sample Booking
```sql
INSERT INTO bookings (id, customer_id, driver_id, status, pickup_location, pickup_address, dropoff_location, dropoff_address, scheduled_time, fare, vehicle_type)
VALUES ('booking-001', 'customer-001', 'driver-001', 'confirmed', '12.9716,77.5946', 'MG Road, Bangalore', '12.9698,77.7500', 'Whitefield, Bangalore', '2025-01-20 10:00:00', 50000, 'sedan');
```

## User Authentication Flow

1. **Login**: Navigate to `/api/login` in browser
2. **Get User**: `GET /api/auth/user` returns current user
3. **Use Protected Endpoints**: All authenticated endpoints work with session

## Sample Data Structure

### User Object
```json
{
  "id": "string",
  "email": "string", 
  "firstName": "string",
  "lastName": "string",
  "userType": "customer" | "driver",
  "phoneNumber": "string",
  "vehicleType": "sedan" | "suv" | "hatchback",
  "vehicleNumber": "string",
  "licenseNumber": "string", 
  "isDriverOnline": boolean,
  "rating": number,
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

### Booking Object
```json
{
  "id": "string",
  "customerId": "string",
  "driverId": "string",
  "status": "pending" | "confirmed" | "in_progress" | "completed" | "cancelled",
  "pickupLocation": "lat,lng",
  "pickupAddress": "string",
  "dropoffLocation": "lat,lng", 
  "dropoffAddress": "string",
  "scheduledTime": "timestamp",
  "estimatedArrival": "timestamp",
  "fare": number,
  "distance": number,
  "vehicleType": "string",
  "vehicleNumber": "string",
  "notes": "string"
}
```

## Error Handling

All endpoints return standard HTTP status codes:
- `200`: Success
- `400`: Bad Request (validation error)
- `401`: Unauthorized (login required)
- `404`: Not Found
- `500`: Internal Server Error

Error Response Format:
```json
{
  "message": "Error description"
}
```

## Testing the API

1. **Seed Database**: `curl -X POST http://localhost:5000/api/seed-data`
2. **Login**: Visit `http://localhost:5000/api/login` in browser
3. **Test Endpoints**: Use curl commands above with session cookies
4. **Check Data**: Use GET endpoints to verify data creation

## Current Issue Fix

The "Failed to update user type" error occurs because:
1. User is not authenticated when trying to update role
2. Need to login first via `/api/login`
3. Then the update endpoint will work

To fix: Navigate to `/api/login` first, then try role switching.