# RideShare Backend API

A ride-sharing backend service built with Spring Boot, MongoDB, and JWT authentication.

## Tech Stack

- Java 17
- Spring Boot 3.2.0
- MongoDB
- Spring Security with JWT
- Jakarta Validation

## Features

- User registration and authentication (JWT-based)
- Role-based access control (USER and DRIVER roles)
- Ride request and management system
- Input validation
- Global exception handling

## API Endpoints

### Authentication (Public)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and get JWT token |

### Rides

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/api/v1/rides` | USER | Request a new ride |
| GET | `/api/v1/user/rides` | USER | Get all rides for logged-in user |
| GET | `/api/v1/driver/rides/requests` | DRIVER | View all pending ride requests |
| POST | `/api/v1/driver/rides/{id}/accept` | DRIVER | Accept a ride request |
| POST | `/api/v1/rides/{id}/complete` | USER/DRIVER | Mark ride as completed |

## Setup

### Prerequisites

- Java 17+
- MongoDB running on `localhost:27017`
- Maven

### Running the Application

```bash
./mvnw spring-boot:run
```

The server starts on port **8081**.

## API Usage Examples

### Register a User

```bash
curl -X POST http://localhost:8081/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"1234","role":"ROLE_USER"}'
```

### Register a Driver

```bash
curl -X POST http://localhost:8081/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"driver1","password":"abcd","role":"ROLE_DRIVER"}'
```

### Login

```bash
curl -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"1234"}'
```

### Create a Ride (as USER)

```bash
curl -X POST http://localhost:8081/api/v1/rides \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"pickupLocation":"Koramangala","dropLocation":"Indiranagar"}'
```

### View Pending Rides (as DRIVER)

```bash
curl -X GET http://localhost:8081/api/v1/driver/rides/requests \
  -H "Authorization: Bearer <token>"
```

### Accept a Ride (as DRIVER)

```bash
curl -X POST http://localhost:8081/api/v1/driver/rides/{rideId}/accept \
  -H "Authorization: Bearer <token>"
```

### Complete a Ride

```bash
curl -X POST http://localhost:8081/api/v1/rides/{rideId}/complete \
  -H "Authorization: Bearer <token>"
```

## Project Structure

```
src/main/java/com/example/rideshare/
├── config/          # Security and JWT filter configuration
├── controller/      # REST API controllers
├── dto/             # Request/Response DTOs
├── exception/       # Custom exceptions and global handler
├── model/           # MongoDB document entities
├── repository/      # MongoDB repositories
├── service/         # Business logic
└── util/            # JWT utility class
```

## Configuration

Edit `src/main/resources/application.properties`:

```properties
server.port=8081
spring.data.mongodb.uri=mongodb://localhost:27017/rideshare
jwt.secret=your-secret-key
jwt.expiration=86400000
```
