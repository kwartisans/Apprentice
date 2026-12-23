# Week 8: Advanced Optimization & Deployment
**Dates:** 24 February – 2 March 2027
**Submit by:** Sunday 2 March, 11:59 PM
**Prerequisite:** Week 7 PR merged
**Lab:** 1

## What you will learn
- Application performance: caching with Redis, N+1 query prevention
- Docker: containerising the app and database
- CI/CD pipeline with GitHub Actions
- Deploying to a cloud platform (Railway, Render, or Fly.io)
- API documentation with Swagger/OpenAPI

## Final version of your project (V)

Polish and deploy your full-stack backend:

### Track A — Blogging Platform V
- Add Redis caching for `GET /api/posts` and individual post responses
- Fix any N+1 queries identified by Hibernate's SQL logging
- Containerise with Docker Compose: `app` service + `postgres` service + `redis` service
- Write a GitHub Actions workflow: runs tests on every push to `main`, builds Docker image
- Deploy to Railway or Render — provide a live URL
- Add Swagger UI at `/api-docs`

### Track B — Hospital Healthcare Management System V
- Add caching for doctor lists and appointment summaries
- Optimize appointment queries (use `@EntityGraph` or JOIN FETCH to avoid N+1)
- Docker Compose: `app` + `postgres`
- GitHub Actions CI: run tests, check code style (Checkstyle), build
- Deploy and provide a live URL
- Swagger UI at `/api-docs`

### Track C — Smart E-Commerce System V
- Add Redis caching for product listings and category pages
- Optimize order queries (avoid N+1 on `order_items`)
- Docker Compose: `app` + `postgres` + `redis`
- GitHub Actions CI: test + build + push Docker image to GitHub Container Registry
- Deploy and provide a live URL
- Swagger UI at `/api-docs`

## Requirements (all tracks)
- A working `docker-compose.yml` — `docker compose up` starts the whole app
- GitHub Actions `.github/workflows/ci.yml` that runs tests on every push
- A live deployment URL in your PR description
- Swagger UI accessible at `/api-docs` or `/swagger-ui.html`
- A `README.md` in your project folder with: setup instructions, environment variables needed, and the live URL

## Presentation (Friday 28 February)
15-minute live review with Audace:
- 5 min: architecture walkthrough (layers, security, database design)
- 5 min: live demo of the deployed API (using Postman or Swagger UI)
- 5 min: Q&A — be ready to explain any line of code

## How to submit
1. Branch: `week-08/your-name`
2. Add project to: `week-08-advanced-optimization-deployment/your-name/`
3. PR must include: live URL, Swagger UI screenshot, and passing GitHub Actions CI screenshot
