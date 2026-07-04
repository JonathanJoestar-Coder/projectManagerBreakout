---
name: "data-model"
description: "Design database schemas with normalization, constraints, and integrity guarantees"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [backend, database, schema, data-model, sql]
    category: backend-development
---

# Data Model Skill

Design schemas that are normalized, performant, and maintainable. Define constraints and relationships that preserve data integrity.

## When This Skill Activates

Use this skill when the user:
- Needs to design a database schema
- Wants to audit an existing schema for issues
- Asks about normalization or data integrity
- Needs migration strategy for schema changes
- Wants guidance on indexing strategy

## Normalization: The Basics

**1NF (First Normal Form):** Each cell contains one value (not lists)
```sql
-- BAD: tags column contains comma-separated values
CREATE TABLE articles (
  id INT PRIMARY KEY,
  title VARCHAR(255),
  tags VARCHAR(500)  -- e.g., "react,javascript,frontend"
);

-- GOOD: separate junction table
CREATE TABLE article_tags (
  article_id INT,
  tag_id INT,
  PRIMARY KEY (article_id, tag_id)
);
```

**2NF (Second Normal Form):** No partial dependencies (non-key columns depend on full primary key)
```sql
-- BAD: author_name depends only on author_id, not (article_id, author_id)
CREATE TABLE articles (
  id INT PRIMARY KEY,
  title VARCHAR(255),
  author_id INT,
  author_name VARCHAR(255)  -- redundant
);

-- GOOD: separate authors table
CREATE TABLE authors (
  id INT PRIMARY KEY,
  name VARCHAR(255)
);

CREATE TABLE articles (
  id INT PRIMARY KEY,
  title VARCHAR(255),
  author_id INT FOREIGN KEY REFERENCES authors(id)
);
```

**3NF (Third Normal Form):** No transitive dependencies (non-key columns depend only on primary key)
```sql
-- BAD: country depends on city, not directly on id
CREATE TABLE users (
  id INT PRIMARY KEY,
  city VARCHAR(100),
  country VARCHAR(100)
);

-- GOOD: separate tables
CREATE TABLE countries (id INT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE cities (id INT PRIMARY KEY, name VARCHAR(100), country_id INT);
CREATE TABLE users (id INT PRIMARY KEY, city_id INT);
```

## Schema Design Template

```markdown
# Database Schema: [SystemName]

## Entity-Relationship Diagram
[ASCII art or description of relationships]

## Entities & Tables

### users
Primary table for user accounts.

| Column | Type | Constraints | Description |
|--------|------|-----------|-------------|
| id | INT | PK, AUTO_INCREMENT | Unique identifier |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email |
| password_hash | VARCHAR(255) | NOT NULL | Bcrypt hash |
| name | VARCHAR(255) | NOT NULL | Full name |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | Account creation |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT NOW() ON UPDATE | Last modification |

**Indexes:**
- PRIMARY KEY (id)
- UNIQUE (email)
- INDEX (created_at) -- for time-range queries

### posts
Blog posts written by users.

| Column | Type | Constraints | Description |
|--------|------|-----------|-------------|
| id | INT | PK, AUTO_INCREMENT | Unique identifier |
| user_id | INT | FK → users.id, NOT NULL | Post author |
| title | VARCHAR(255) | NOT NULL | Post title |
| content | LONGTEXT | NOT NULL | Post body |
| status | ENUM('draft','published','archived') | NOT NULL, DEFAULT 'draft' | Visibility |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | Creation time |
| published_at | TIMESTAMP | NULL | Publication time |

**Indexes:**
- PRIMARY KEY (id)
- FOREIGN KEY (user_id)
- INDEX (user_id, status) -- find published posts by user
- INDEX (published_at) -- recent posts query

### comments
Comments on posts.

| Column | Type | Constraints | Description |
|--------|------|-----------|-------------|
| id | INT | PK, AUTO_INCREMENT | Unique identifier |
| post_id | INT | FK → posts.id, NOT NULL | Parent post |
| user_id | INT | FK → users.id, NOT NULL | Comment author |
| content | TEXT | NOT NULL | Comment text |
| created_at | TIMESTAMP | NOT NULL, DEFAULT NOW() | Creation time |

**Indexes:**
- PRIMARY KEY (id)
- FOREIGN KEY (post_id)
- FOREIGN KEY (user_id)
- INDEX (post_id, created_at) -- comments on a post, ordered by time

## Relationships

- users → posts: 1-to-many (one user writes many posts)
- users → comments: 1-to-many (one user writes many comments)
- posts → comments: 1-to-many (one post has many comments)

## Constraints & Integrity

- **Not Null:** Required fields (email, password, title, etc.)
- **Unique:** Email must be unique per user
- **Foreign Keys:** Enforce referential integrity (can't delete user if posts exist)
- **Check Constraints:** status IN ('draft','published','archived')
- **Cascade Rules:** DELETE CASCADE on posts if user deleted (or RESTRICT to prevent)

## Indexing Strategy

**When to Index:**
- Columns in WHERE clauses (frequently filtered)
- Columns in ORDER BY (frequently sorted)
- Columns in JOIN ON (frequently joined)
- Columns in GROUP BY (aggregation queries)

**Avoid Over-Indexing:**
- Each index slows writes (INSERT, UPDATE, DELETE)
- Balance read performance vs write overhead
- Test with real query patterns

**Composite Indexes:**
- Index (user_id, status) for query: "Find published posts by user"
- Order matters: filter first (user_id), then sort (status)

## Migration Strategy

For schema changes in production:

1. **Backward compatible changes (safe):**
   - Add nullable column
   - Add column with default value
   - Remove unused column (after code stops using it)

2. **Breaking changes (risky):**
   - Rename column (requires code update simultaneously)
   - Change data type
   - Add NOT NULL column to existing table (old rows have NULL)

**Safe migration process:**
```sql
-- Step 1: Add new column (backward compatible)
ALTER TABLE users ADD COLUMN is_active BOOLEAN DEFAULT TRUE;

-- Step 2: Update code to use new column
-- (deploy in parallel)

-- Step 3: Stop using old column in code
-- (deploy)

-- Step 4: Remove old column
ALTER TABLE users DROP COLUMN old_column;
```

## Testing Checklist

- [ ] Schema is normalized (no data duplication)
- [ ] Foreign keys are defined (referential integrity)
- [ ] Indexes are on frequently queried columns
- [ ] Constraints prevent invalid data (NOT NULL, UNIQUE, CHECK)
- [ ] Cascade rules are clear (DELETE CASCADE vs RESTRICT)
- [ ] Migration scripts tested on production-like data
- [ ] Backup strategy documented
- [ ] Query performance validated with real data volumes

## Common Pitfalls

- ❌ Denormalization without justification (causes data inconsistency)
- ❌ Missing indexes on frequently queried columns (slow queries)
- ❌ Over-indexing (slows writes, wastes storage)
- ❌ No constraints (garbage data enters database)
- ❌ Breaking migrations (causes downtime, data loss)
- ❌ Vague column names (a_date, val1, status -- unclear what they mean)
