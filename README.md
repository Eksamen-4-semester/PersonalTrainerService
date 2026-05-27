# TrainerBookingService

A microservice for managing personal trainer bookings. The service allows gym members and staff of FitLife to book a personal trainer for a specific time slot, cancel existing bookings, and retrieve booking information to see their booking history.

## Endpoints

- `POST /api/TrainerBooking` - Create a new trainer booking
- `DELETE /api/TrainerBooking/{bookingId}` - Cancel a booking
- `GET /api/TrainerBooking` - Get all bookings (Admin, Trainer)
- `GET /api/TrainerBooking/{bookingId}` - Get a specific booking
- `GET /api/TrainerBooking/member/{memberId}` - Get all bookings for a specific member
- `GET /api/TrainerBooking/trainer/{trainerId}` - Get all bookings for a specific trainer


## Technologies

- **C#**
- **ASP.NET Core**
- **MongoDB**
- **NLog**
- **VaultSharp**
- **Docker**
- **Loki**
- **JWT Authentication**
- **Role-Based Authorization**
