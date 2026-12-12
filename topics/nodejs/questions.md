# Node.js Interview Questions

## Event Loop

- Explain the Event Loop.
- Explain the phases of the Event Loop.
- Difference between setTimeout and setImmediate.
- What is process.nextTick()?
- What is the Microtask Queue?
- What is the Event Queue?
- How does Node.js handle concurrency?
- How does Node.js achieve non-blocking I/O?
- Difference between synchronous and asynchronous operations.

## Scaling

- How would you scale a Node.js application?
- How would you handle 10,000 requests per second?
- PM2 Cluster Mode vs Kubernetes Scaling.
- What happens when Node.js runs on multiple instances?
- What bottlenecks do you expect while scaling?

## Session Management

- How would you implement session management?
- JWT vs Session-based Authentication.
- How would you implement maximum 3 active sessions per user?
- How would you invalidate a user session?
- How would you implement logout from all devices?
- Why can't in-memory sessions work in distributed systems?
- How would Redis help with session management?

## Caching

- Explain cache invalidation.
- What is Cache Aside Pattern?
- What is Write Through Cache?
- What is Write Back Cache?
- What strategies exist for cache eviction?
- How do you prevent stale cache data?
- When would you use Redis caching?

## APIs

- REST vs GraphQL.
- How do you version APIs?
- How do you secure APIs?
- How do you handle rate limiting?
- How would you implement API pagination?

## Security

- JWT Authentication flow.
- OAuth vs JWT.
- Preventing SQL Injection.
- Preventing XSS attacks.
- Preventing CSRF attacks.

## Performance

- How do you diagnose memory leaks?
- How do you improve API response time?
- How would you profile a Node.js application?
- What is event loop blocking?