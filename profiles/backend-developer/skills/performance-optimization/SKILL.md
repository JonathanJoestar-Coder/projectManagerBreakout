---
name: "performance-optimization"
description: "Profile, benchmark, and optimize backend systems for throughput, latency, and resource efficiency"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [backend, performance, optimization, profiling, benchmarking]
    category: backend-development
---

# Performance Optimization Skill

Systematically identify and eliminate bottlenecks. Profile before optimizing. Measure impact after changes.

## When This Skill Activates

Use this skill when the user:
- Asks to "make it faster" (but without specifics)
- Wants to load test the system
- Needs guidance on caching strategy
- Asks about database optimization
- Wants to reduce API latency
- Needs help scaling the system

## The Profiling Process

**Before optimizing anything, answer:**
1. What is currently slow? (endpoint? query? specific operation?)
2. How slow is it? (current latency, target latency)
3. How much traffic? (requests/sec, concurrent users)
4. What's the bottleneck? (CPU, database, network, memory?)

### Step 1: Measure Baseline
```bash
# Response time distribution
curl -w "@curl-format.txt" -o /dev/null -s https://api.example.com/endpoint
# Sample output: time_total: 0.250 (250ms)

# Concurrent load test
ab -n 1000 -c 100 https://api.example.com/endpoint
# Results: Requests/sec, mean time per request, failed requests
```

### Step 2: Profile to Find Bottleneck
```bash
# Database query times
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'john@example.com';
# Output: Seq Scan (slow) vs Index Scan (fast)

# Application profiling (language-specific)
# Python: cProfile, py-spy
# Node: node --prof, clinic
# Go: pprof
```

### Step 3: Optimize Targeted Bottleneck
### Step 4: Measure Impact
```bash
# Compare before/after
Before: 250ms
After: 50ms
Improvement: 5x faster
```

## Common Optimization Strategies

### Database Optimization

**1. Indexes**
```sql
-- SLOW: Full table scan
SELECT * FROM users WHERE email = 'john@example.com';
-- Scans 1M rows to find 1

-- FAST: With index
CREATE INDEX idx_email ON users(email);
-- Now: B-tree lookup finds in ~10 rows
```

**2. Query Optimization**
```sql
-- SLOW: N+1 queries
SELECT * FROM posts;
-- Then for each post: SELECT * FROM comments WHERE post_id = ?
-- (1 + N queries)

-- FAST: Join
SELECT p.*, c.* FROM posts p
LEFT JOIN comments c ON p.id = c.post_id
-- (1 query)
```

**3. Denormalization (Carefully)**
```sql
-- If querying posts with comment count is frequent, cache it
ALTER TABLE posts ADD COLUMN comment_count INT DEFAULT 0;
-- Update when comments are added/removed
-- Query becomes fast: SELECT * FROM posts WHERE comment_count > 0
```

### Caching

**3. Application-Level Caching**
```python
# SLOW: Query database every time
def get_user(user_id):
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
# Response: 50ms (database latency)

# FAST: Cache in memory
cache = {}
def get_user(user_id):
    if user_id not in cache:
        cache[user_id] = db.query(...)
    return cache[user_id]
# Response: <1ms (memory access)

# Trade-off: Stale data (need invalidation strategy)
```

**4. HTTP Caching**
```
Response headers:
Cache-Control: public, max-age=3600
ETag: "abc123"

Client caches response. Next request: If-None-Match: "abc123"
Server responds 304 Not Modified (no body sent).
```

**5. Database Connection Pool**
```python
# SLOW: Create new connection for each request
db = connect_to_database()  # 100ms per connection
# With 1k requests/sec = 100s of connection time alone

# FAST: Reuse connections from pool
pool = ConnectionPool(min_size=10, max_size=100)
db = pool.get_connection()  # <1ms
```

## Optimization Checklist

| Optimization | Effort | Benefit | When to Use |
|--------------|--------|---------|------------|
| Add index | Low | High | Slow queries |
| Query join (vs N+1) | Low | High | Multiple queries |
| Cache query results | Medium | High | Frequent, slow queries |
| Connection pooling | Low | Medium | High request volume |
| Async processing | Medium | High | Long-running tasks |
| CDN for static assets | Low | Medium | Frequently accessed files |
| Database replication | High | Medium | Read-heavy workload |
| Load balancing | Medium | High | High traffic |
| Rate limiting | Low | High | Abuse prevention |

## Load Testing Checklist

Before production deployment:

```bash
# Tool: Apache Bench (simple)
ab -n 10000 -c 100 https://api.example.com/endpoint

# Tool: wrk (fast, scriptable)
wrk -t4 -c100 -d30s https://api.example.com/endpoint

# Tool: k6 (comprehensive, realistic scenarios)
k6 run load-test.js
```

**Report:**
- Requests/sec throughput
- P50, P95, P99 latency (percentiles matter)
- Error rate (should be 0% at target load)
- Resource usage (CPU, memory, database connections)
- Bottleneck identification

## Performance Targets

| Metric | Target | Acceptable | Poor |
|--------|--------|-----------|------|
| API response | <100ms | <500ms | >1s |
| Page load (P95) | <2.5s | <4s | >6s |
| Throughput | 1000 req/s | 500 req/s | <100 req/s |
| Error rate | <0.1% | <1% | >1% |
| Database latency | <10ms | <50ms | >100ms |

## Monitoring for Performance

Ongoing monitoring (not just one-time optimization):

```
Metric: API response time
Threshold: Alert if P95 > 500ms
Action: Page on-call engineer, investigate

Metric: Database connection pool saturation
Threshold: Alert if >80% full
Action: Increase pool size or optimize queries

Metric: Error rate
Threshold: Alert if >1%
Action: Check logs for failures
```

## Common Pitfalls

- ❌ Optimizing without profiling (guessing where the bottleneck is)
- ❌ Premature optimization (optimizing code that's never called)
- ❌ Caching without invalidation (serving stale data indefinitely)
- ❌ Over-indexing (slows writes, wastes storage)
- ❌ Ignoring database tuning (application-level fixes can't fix bad queries)
- ❌ No monitoring (optimization complete, but performance degrades over time)
