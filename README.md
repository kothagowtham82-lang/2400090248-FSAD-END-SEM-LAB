# FSAD End Exam Spring Boot Application

This Spring Boot application manages `Hotel` records using JPA and exposes REST endpoints for create and update operations.

## Package Structure
- `com.klef.fsad.exam.model` - Hotel entity
- `com.klef.fsad.exam.repository` - JPA repository
- `com.klef.fsad.exam.service` - service interface
- `com.klef.fsad.exam.service.impl` - service implementation
- `com.klef.fsad.exam.controller` - REST controller

## Database
- H2 in-memory database
- Database name: `fsadendexam`

## Endpoints
- `POST /api/hotels` - Add hotel
- `PUT /api/hotels/{hotelId}` - Update existing hotel
- `GET /api/hotels/{hotelId}` - Get hotel by id
- `GET /api/hotels` - List all hotels

## Sample Postman Requests

### Add Hotel (POST)
URL: `http://localhost:8080/api/hotels`

Body (JSON):
```
{
  "hotelId": 101,
  "name": "Premier Resort",
  "date": "2026-05-10",
  "status": "Available",
  "location": "Goa",
  "price": 4500.0
}
```

### Update Hotel (PUT)
URL: `http://localhost:8080/api/hotels/101`

Body (JSON):
```
{
  "hotelId": 101,
  "name": "Premier Resort Deluxe",
  "date": "2026-05-12",
  "status": "Booked",
  "location": "Goa",
  "price": 5200.0
}
```

## Notes
- `hotelId` must be provided manually when adding a hotel.
- The application uses `spring.datasource.url=jdbc:h2:mem:fsadendexam`.
