# Week 4: Database Fundamentals
**Dates:** 27 January – 2 February 2027
**Submit by:** Friday 31 January, 5:00 PM
**Prerequisite:** Week 3 PR merged
**Lab:** 1

## What you will learn
- Relational database design (tables, keys, relationships)
- SQL: SELECT, INSERT, UPDATE, DELETE, JOIN
- JDBC for connecting Java to a database
- Database migrations
- Switching from file I/O to SQL persistence

## Start a new project (keep your Week 1–3 project; this is a new one)

Pick ONE of the following for weeks 4 and 8:

### Track A — Blogging Platform I
Design and build a blogging platform backend with JDBC + PostgreSQL (or MySQL):

**Database schema:**
- `users`: id, username, email, password_hash, created_at
- `posts`: id, user_id (FK), title, content, published, created_at
- `comments`: id, post_id (FK), user_id (FK), content, created_at
- `tags`: id, name
- `post_tags`: post_id (FK), tag_id (FK)

**Java layer:**
- Repository classes using JDBC: `UserRepository`, `PostRepository`, `CommentRepository`
- Service classes with business logic: `BlogService`, `UserService`
- A console runner that seeds data and runs sample queries

**Required queries:** Posts by user, posts by tag, comment count per post, most recent 10 posts

### Track B — Hospital Healthcare Management System I
Design and build a hospital management backend:

**Database schema:**
- `patients`: id, name, dob, gender, phone, created_at
- `doctors`: id, name, specialization, phone
- `appointments`: id, patient_id (FK), doctor_id (FK), appointment_date, status, notes
- `medical_records`: id, patient_id (FK), doctor_id (FK), diagnosis, treatment, record_date

**Required queries:** Appointments by doctor, patient history, upcoming appointments, doctors by specialization

### Track C — Smart E-Commerce System I
Design and build an e-commerce backend:

**Database schema:**
- `users`: id, name, email, role (customer/admin)
- `products`: id, name, description, price, stock, category_id
- `categories`: id, name
- `orders`: id, user_id (FK), total, status, created_at
- `order_items`: id, order_id (FK), product_id (FK), quantity, unit_price

**Required queries:** Orders by customer, products by category, low stock alert, revenue by month

## Requirements (all tracks)
- JDBC with prepared statements (no raw string SQL queries)
- Database schema exported as a `.sql` file committed to your repo
- At least 5 JOIN queries demonstrated
- Maven project with a `database.properties` config file (use `.gitignore` for credentials)

## How to submit
1. Branch: `week-04/your-name`
2. Add project to: `week-04-database-fundamentals/your-name/`
3. PR must include a screenshot of your schema in a DB viewer (e.g., DBeaver) and console query output
