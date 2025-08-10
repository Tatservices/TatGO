# TatGO Admin Panel Access Guide

## Step-by-Step Admin Access

### Method 1: Direct Admin URL (Recommended)
1. **Login first**: Visit your main TatGO app URL and add `/api/login`
   ```
   https://your-replit-app-url/api/login
   ```

2. **Complete authentication** with Replit

3. **Access admin panel**: Add `/admin` to your main app URL
   ```
   https://your-replit-app-url/admin
   ```

### Method 2: Through Driver Dashboard
1. Login as any user (customer or driver)
2. If you're a driver, click the "Admin Panel" button in the top-right
3. If you're a customer, manually navigate to `/admin` URL

## Current Admin Panel Features

### Driver Management
- View all 13+ active drivers
- Toggle driver online/offline status
- Real-time driver availability tracking
- Driver profile management

### Booking Management
- View all corporate bookings
- Assign drivers to specific bookings
- Driver selection dropdown
- Booking status tracking

### Analytics Dashboard
- Total drivers count
- Online drivers status
- Active bookings metrics
- System performance overview

### Quick Stats Available
- Total Drivers: 13+
- Online Drivers: Real-time count
- Active Bookings: Live tracking
- System Health: Operational status

## Admin Commands (Backend Management)

```bash
# View all drivers (works without auth)
curl http://localhost:5000/api/drivers/all

# Get system analytics
curl http://localhost:5000/api/analytics/overview

# Assign driver to booking
curl -X POST http://localhost:5000/api/drivers/driver-001/assign \
  -H "Content-Type: application/json" \
  -d '{"bookingId": "user-book-001"}'

# Update driver status
curl -X PUT http://localhost:5000/api/drivers/driver-001/status \
  -H "Content-Type: application/json" \
  -d '{"isOnline": true}'
```

## Database Direct Access
If needed, you can also manage drivers directly via SQL:

```sql
-- View all users and roles
SELECT id, email, first_name, last_name, user_type FROM users;

-- Make someone an admin (if needed)
UPDATE users SET user_type = 'driver' WHERE email = 'your-email@domain.com';

-- View all drivers
SELECT * FROM users WHERE user_type = 'driver';

-- Check booking assignments
SELECT * FROM bookings WHERE status = 'active';
```

## Troubleshooting

### If Admin Panel Won't Load:
1. Ensure you're logged in first via `/api/login`
2. Check that you're using the correct Replit domain (not localhost)
3. Try clearing browser cache and logging in again

### If You Need Admin Privileges:
Your account (45919272) is already set up as a driver, which has admin access.

## Quick Access URLs:
- **Login**: `/api/login`
- **Admin Panel**: `/admin`
- **Driver Dashboard**: `/driver-dashboard`
- **Customer Dashboard**: `/customer-dashboard`