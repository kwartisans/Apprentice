# Week 5: Spring Web Fundamentals
**Dates:** 3 February – 9 February 2027
**Submit by:** Friday 7 February, 5:00 PM
**Prerequisite:** Week 4 PR merged
**Lab:** 1

## What you will learn
- Spring Boot project setup (Spring Initializr)
- REST controllers with `@RestController`, `@GetMapping`, `@PostMapping`, etc.
- Request/response with `@RequestBody`, `@PathVariable`, `@RequestParam`
- Dependency injection with `@Service`, `@Repository`, `@Autowired`
- Global exception handling with `@ControllerAdvice`
- Validating request bodies with Bean Validation (`@Valid`, `@NotNull`, `@Size`)

## Convert your Week 4 project to a Spring Boot REST API

Take your Week 4 database project and expose it via HTTP:

### Track A — Blogging Platform REST API
Endpoints to implement:
- `GET /api/posts` — list all published posts (paginated)
- `GET /api/posts/{id}` — get a single post with its comments
- `POST /api/posts` — create a post (requires auth header for now, just validate it exists)
- `PUT /api/posts/{id}` — update a post
- `DELETE /api/posts/{id}` — delete a post
- `POST /api/posts/{id}/comments` — add a comment
- `GET /api/tags` and `GET /api/tags/{name}/posts` — list posts by tag

### Track B — Hospital Management REST API
Endpoints to implement:
- `GET /api/patients` / `POST /api/patients` / `GET /api/patients/{id}` / `PUT /api/patients/{id}`
- `GET /api/doctors` / `POST /api/doctors`
- `POST /api/appointments` — book an appointment
- `GET /api/appointments?doctorId={id}&date={date}` — filter appointments
- `PUT /api/appointments/{id}/status` — update appointment status

### Track C — E-Commerce REST API
Endpoints to implement:
- `GET /api/products` (with `?category=` filter and pagination)
- `GET /api/products/{id}` / `POST /api/products` / `PUT /api/products/{id}` / `DELETE /api/products/{id}`
- `POST /api/orders` — place an order (validate stock availability)
- `GET /api/orders/{id}` — get order with items
- `GET /api/users/{id}/orders` — order history for a user

## Requirements (all tracks)
- Spring Boot 3.x with Spring Web and Spring Data JDBC (or JPA)
- All endpoints return JSON
- `@Valid` on all POST/PUT request bodies with meaningful error messages
- Global exception handler returns structured error responses: `{ "status": 404, "error": "Not found", "message": "..." }`
- Test with Postman or HTTPie — export your collection and commit it

## How to submit
1. Branch: `week-05/your-name`
2. Add project to: `week-05-spring-web-fundamentals/your-name/`
3. PR must include a Postman collection screenshot showing at least 5 successful requests
