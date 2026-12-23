# Week 6: Spring Data
**Dates:** 10 February – 16 February 2027
**Submit by:** Friday 14 February, 5:00 PM
**Prerequisite:** Week 5 PR merged
**Lab:** 1

## What you will learn
- Spring Data JPA: `JpaRepository`, `CrudRepository`
- Entity mapping with `@Entity`, `@Id`, `@GeneratedValue`, `@Column`
- Relationships: `@OneToMany`, `@ManyToOne`, `@ManyToMany`
- Custom JPQL queries with `@Query`
- Pagination and sorting: `Pageable`, `PageRequest`
- Database migrations with Flyway or Liquibase

## Migrate from JDBC to Spring Data JPA

Replace your Week 5 JDBC repositories with Spring Data JPA:

### Track A — Blogging Platform (JPA)
- Map all 5 tables as JPA entities with proper relationships
- Use `JpaRepository` for `UserRepository`, `PostRepository`, `CommentRepository`
- Add a custom `@Query` for: posts by tag, search by title, top 5 most commented
- Add Flyway migrations for schema versioning
- Add pagination to `GET /api/posts` using `Pageable`

### Track B — Hospital Management (JPA)
- Map all 4 tables as JPA entities
- Use `JpaRepository` for all repositories
- Custom queries: appointments by date range, patients by doctor, overdue appointments
- Add Flyway migrations
- Add pagination to `GET /api/patients` and `GET /api/appointments`

### Track C — E-Commerce (JPA)
- Map all 5 tables as JPA entities (note: `order_items` is a join table with extra columns — model it correctly)
- Custom queries: products by category with stock > 0, monthly revenue, low stock alert
- Add Flyway migrations
- Add pagination to `GET /api/products`

## Requirements (all tracks)
- Zero raw JDBC code — all database access via Spring Data
- Flyway migration files in `src/main/resources/db/migration/`
- Lazy vs eager loading chosen deliberately for each relationship
- Integration tests using `@DataJpaTest` for at least 3 repository queries

## How to submit
1. Branch: `week-06/your-name`
2. Add project to: `week-06-spring-data/your-name/`
3. PR must include a screenshot of Flyway migration output on startup and passing `@DataJpaTest` results
