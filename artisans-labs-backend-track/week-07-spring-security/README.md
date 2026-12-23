# Week 7: Spring Security
**Dates:** 17 February – 23 February 2027
**Submit by:** Friday 21 February, 5:00 PM
**Prerequisite:** Week 6 PR merged
**Lab:** 1

## What you will learn
- Spring Security fundamentals: `SecurityFilterChain`, `UserDetailsService`
- Password hashing with BCrypt
- JWT (JSON Web Token) authentication
- Role-based access control (`@PreAuthorize`, `@RolesAllowed`)
- Securing REST endpoints
- CORS configuration for frontend integration

## Add authentication and authorization to your Week 6 API

### Track A — Blogging Platform Security
- `POST /api/auth/register` — register a new user (hash password with BCrypt)
- `POST /api/auth/login` — return a signed JWT on success
- Protect endpoints: creating/updating/deleting posts requires a valid JWT
- Role-based: `ADMIN` can delete any post; `USER` can only delete their own
- Authors are set automatically from the JWT — users cannot post as someone else
- Refresh token endpoint: `POST /api/auth/refresh`

### Track B — Hospital Management Security
- `POST /api/auth/register` and `POST /api/auth/login` with JWT
- Roles: `ADMIN`, `DOCTOR`, `RECEPTIONIST`
- `ADMIN` can manage doctors and patients
- `DOCTOR` can view and update their own appointments only
- `RECEPTIONIST` can book and cancel appointments but cannot access medical records
- Protect all endpoints — unauthenticated requests return 401

### Track C — E-Commerce Security
- `POST /api/auth/register` and `POST /api/auth/login` with JWT
- Roles: `ADMIN`, `CUSTOMER`
- `ADMIN`: full CRUD on products and categories; can view all orders
- `CUSTOMER`: can browse products and place orders; can only view their own orders
- Cart: users can only access their own cart
- `POST /api/auth/refresh` for token renewal

## Requirements (all tracks)
- JWT signed with a secret key stored in `application.properties` (not hardcoded)
- BCrypt password hashing — no plain-text passwords stored
- All protected endpoints return 401 (not authenticated) or 403 (not authorized) with a JSON error body
- At least one `@PreAuthorize` annotation using `hasRole()` or `hasAuthority()`
- Spring Security integration tests using `@WithMockUser`

## How to submit
1. Branch: `week-07/your-name`
2. Add project to: `week-07-spring-security/your-name/`
3. PR must include a Postman screenshot showing: successful login, JWT usage on a protected route, and a 401 response for an unauthenticated request
