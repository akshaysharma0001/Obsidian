---
tags:
  - backend
  - roadmap
  - tracker
---

# 🚀 Backend Engineering Mastery Roadmap

> [!tip] How to Use This Roadmap (30 Modules · 3 Priority Levels)
> - **🔴 Priority 1 — Must Master (Modules 1–18, 21–25):** Core daily backend development. Implement practically in code.
> - **🟡 Priority 2 — Advanced Knowledge (Modules 19–20, 26–29):** Understand deeply, draw architecture diagrams, and apply in real projects.
> - **🔵 Priority 3 — Specialization (Module 30 & Advanced Microservices):** Explore based on project and career needs.

```dataviewjs
const page = dv.current() || dv.page(dv.currentFilePath) || dv.page("Todo");
if (!page || !page.file) {
    dv.paragraph("⏳ *Dataview is still indexing this file. Reopen or toggle Reading View in a second.*");
} else {
const tasks = page.file.tasks;

const tFile = app.vault.getAbstractFileByPath(page.file.path);
const cache = tFile ? app.metadataCache.getFileCache(tFile) : null;
const h2Headings = (cache && cache.headings) ? cache.headings.filter(h => h.level === 2) : [];

function getPart(task) {
    let matched = null;
    for (const h of h2Headings) {
        if (h.position.start.line < task.line) {
            matched = h.heading;
        } else {
            break;
        }
    }
    return matched || (task.section && task.section.subpath) || "General";
}

let total = 0;
let done = 0;
let nextTask = null;
const parts = new Map();

for (const t of tasks) {
    const partName = getPart(t);
    if (!parts.has(partName)) {
        parts.set(partName, { total: 0, done: 0 });
    }
    const p = parts.get(partName);
    total += 1;
    p.total += 1;

    if (t.completed) {
        done += 1;
        p.done += 1;
    } else if (!nextTask) {
        nextTask = {
            title: t.text.replace(/#\S+/g, "").trim(),
            section: (t.section && t.section.subpath) || partName
        };
    }
}

const pct = total === 0 ? 0 : (done / total) * 100;

dv.header(2, "📊 Overall Progress");
dv.paragraph(
    '<div style="width:100%; background:var(--background-modifier-border); border-radius:8px; height:24px; overflow:hidden; margin-bottom:10px;">' +
    '<div style="width:' + pct.toFixed(2) + '%; background:var(--interactive-accent); height:100%; transition:width 0.3s ease; display:flex; align-items:center; justify-content:flex-end; padding-right:10px; color:var(--text-on-accent); font-size:12px; font-weight:700; min-width:52px;">' +
    pct.toFixed(1) + '%' +
    '</div></div>'
);

dv.paragraph("**✅ Completed:** `" + done + " / " + total + "` topics · **📌 Remaining:** `" + (total - done) + "`");
if (nextTask) {
    dv.paragraph("**▶️ Up Next:** " + nextTask.title + " — <code>" + nextTask.section + "</code>");
}

dv.header(3, "🗂️ Progress by Part");
const rows = [];
for (const [name, p] of parts.entries()) {
    const pPct = p.total === 0 ? 0 : (p.done / p.total) * 100;
    const status = p.done === p.total ? "✅" : (p.done > 0 ? "🔄" : "⬜");
    const filled = Math.round(pPct / 10);
    const bar = "█".repeat(filled) + "░".repeat(10 - filled);
    rows.push([
        status + " " + name,
        p.done + " / " + p.total,
        "<code>" + bar + "</code> " + pPct.toFixed(0) + "%"
    ]);
}
dv.table(["Part", "Done", "Progress"], rows);
}
```


---
## Part 1 — Backend foundations

### Module 1. Internet and networking fundamentals `🔴 P1`
- **Networking & Addressing**
  - [ ] How the internet works
  - [ ] Client-server architecture
  - [ ] IP addresses (IPv4 and IPv6)
  - [ ] Public vs private IP
  - [ ] Ports and sockets
- **DNS & Web Hosting**
  - [ ] DNS (Domain Name System)
  - [ ] DNS resolution process
  - [ ] Domain names and subdomains
  - [ ] Hosting and web servers
- **Transport & Security Protocols**
  - [ ] TCP and UDP
  - [ ] TCP three-way handshake
  - [ ] HTTP and HTTPS
  - [ ] TLS/SSL handshake
- **Proxies, CDN & Network Edge**
  - [ ] Proxies and reverse proxies
  - [ ] CDN fundamentals
  - [ ] Firewalls
  - [ ] NAT fundamentals
  - [ ] Web communication lifecycle

### Module 2. HTTP protocol and REST API `🔴 P1`
- **HTTP Core & Anatomy**
  - [ ] HTTP request-response lifecycle
  - [ ] HTTP methods (GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD)
  - [ ] HTTP status codes (1xx–5xx)
  - [ ] Request headers
  - [ ] Response headers
  - [ ] Request body
  - [ ] Query parameters
  - [ ] Route parameters
  - [ ] Cookies
- **Payloads & Caching**
  - [ ] HTTP content types
  - [ ] JSON and multipart/form-data
  - [ ] HTTP caching headers
  - [ ] Cache-Control, ETag, Last-Modified
  - [ ] HTTP statelessness
- **REST API Design**
  - [ ] REST architecture
  - [ ] REST API design principles
  - [ ] Resource naming conventions
  - [ ] API versioning
- **Pagination, Search & Specs**
  - [ ] Pagination (offset and cursor)
  - [ ] Filtering and sorting
  - [ ] Search APIs
  - [ ] Idempotency
  - [ ] HATEOAS fundamentals
  - [ ] OpenAPI / Swagger documentation

### Module 3. JavaScript fundamentals for backend `🔴 P1`
- **Execution, Scope & OOP**
  - [ ] Execution context
  - [ ] Call stack
  - [ ] Lexical environment
  - [ ] Scope and closures
  - [ ] Hoisting
  - [ ] this keyword
  - [ ] Prototypes and inheritance
- **Async JS, Event Loop & Promises**
  - [ ] Event loop
  - [ ] Callback functions
  - [ ] Callback hell
  - [ ] Promises
  - [ ] Promise chaining
  - [ ] async/await
  - [ ] Microtask and macrotask queues
  - [ ] Promise.all()
  - [ ] Promise.allSettled()
  - [ ] Promise.race()
  - [ ] Promise.any()
- **Memory, Errors & Modules**
  - [ ] Error propagation
  - [ ] Shallow vs deep copy
  - [ ] Memory management
  - [ ] Garbage collection
  - [ ] CommonJS vs ES Modules
  - [ ] Dynamic imports

### Module 4. Node.js internals `🔴 P1`
- **Architecture & Event Loop**
  - [ ] What is Node.js?
  - [ ] Node.js architecture
  - [ ] V8 engine
  - [ ] Libuv
  - [ ] Event-driven architecture
  - [ ] Non-blocking I/O
  - [ ] Node.js event loop phases
  - [ ] Thread pool
- **Concurrency & Processes**
  - [ ] Worker threads
  - [ ] Cluster module
  - [ ] Child processes
  - [ ] Process and environment variables
  - [ ] Global objects
- **Buffers, Streams & Core Modules**
  - [ ] Buffer
  - [ ] Streams
  - [ ] Readable and writable streams
  - [ ] Transform streams
  - [ ] Piping and backpressure
  - [ ] EventEmitter
  - [ ] File system module
  - [ ] Path module
  - [ ] HTTP module
  - [ ] Crypto module
- **Process Lifecycle & Profiling**
  - [ ] Process signals
  - [ ] Memory leaks
  - [ ] CPU profiling
  - [ ] Graceful shutdown

---
## Part 2 — TypeScript and backend architecture

### Module 5. TypeScript for backend engineering `🔴 P1`
- **Core Types & Unions**
  - [ ] Type annotations
  - [ ] Type inference
  - [ ] Interfaces
  - [ ] Type aliases
  - [ ] Union types
  - [ ] Intersection types
  - [ ] Literal types
  - [ ] Enums
- **Generics & Utility Types**
  - [ ] Generics
  - [ ] Generic constraints
  - [ ] Utility types
  - [ ] Partial, Pick, Omit, Record
  - [ ] Readonly and Required
- **Narrowing, Functions & OOP**
  - [ ] Type narrowing
  - [ ] Type guards
  - [ ] Discriminated unions
  - [ ] unknown vs any
  - [ ] Never and void
  - [ ] Function overloading
  - [ ] Classes and abstract classes
  - [ ] Access modifiers
  - [ ] Decorators fundamentals
- **Project Config & Backend Typing**
  - [ ] Modules and namespaces
  - [ ] Declaration files
  - [ ] tsconfig configuration
  - [ ] Strict mode
  - [ ] Node.js type definitions
  - [ ] Express request/response typing
  - [ ] Type-safe error handling
  - [ ] Runtime validation vs compile-time types

### Module 6. Express.js and backend framework `🔴 P1`
- **App Setup & Routing**
  - [ ] Express architecture
  - [ ] Express application setup
  - [ ] Routing
  - [ ] Route parameters
  - [ ] Route handlers
- **Middleware Pipeline**
  - [ ] Middleware
  - [ ] Middleware execution order
  - [ ] Application-level middleware
  - [ ] Router-level middleware
  - [ ] Built-in middleware
  - [ ] Third-party middleware
  - [ ] Custom middleware
  - [ ] Error-handling middleware
  - [ ] Async error handling
- **Request/Response & Config**
  - [ ] Request and response objects
  - [ ] next() function
  - [ ] CORS
  - [ ] Static file serving
  - [ ] Request parsing
  - [ ] Express Router
  - [ ] Express 4 vs Express 5
  - [ ] Express server configuration
  - [ ] API route organization

### Module 7. Backend architecture and design patterns `🔴 P1`
- **System & Folder Architecture**
  - [ ] Monolithic architecture
  - [ ] MVC architecture
  - [ ] Layered architecture
  - [ ] Controller-service-repository pattern
  - [ ] Modular architecture
  - [ ] Feature-based folder structure
  - [ ] Clean architecture
  - [ ] Hexagonal architecture
  - [ ] Domain-driven design (DDD) fundamentals
- **Design Principles (SOLID, DI)**
  - [ ] Separation of concerns
  - [ ] Single responsibility principle
  - [ ] Dependency injection
  - [ ] Dependency inversion
  - [ ] SOLID principles
  - [ ] DRY, KISS and YAGNI
- **Design Patterns**
  - [ ] Repository pattern
  - [ ] Factory pattern
  - [ ] Singleton pattern
  - [ ] Strategy pattern
  - [ ] Observer pattern
  - [ ] Adapter pattern
  - [ ] Decorator pattern
- **DTOs, Config & Scaling Style**
  - [ ] DTO (Data Transfer Object)
  - [ ] Config management
  - [ ] Environment management
  - [ ] Monolith vs microservices

---
## Part 3 — Database engineering

### Module 8. MongoDB fundamentals `🔴 P1`
- **Core Concepts & Setup**
  - [ ] Database, collection and document
  - [ ] BSON vs JSON
  - [ ] MongoDB architecture
  - [ ] MongoDB installation and configuration
  - [ ] MongoDB Atlas
  - [ ] MongoDB Shell (mongosh)
- **CRUD, Queries & Operators**
  - [ ] CRUD operations
  - [ ] Query operators
  - [ ] Comparison operators
  - [ ] Logical operators
  - [ ] Array operators
  - [ ] Projection
  - [ ] Sorting
  - [ ] Limiting and skipping
- **Data Modeling & Validation**
  - [ ] Embedded documents
  - [ ] Nested objects
  - [ ] Array handling
  - [ ] Schema design
  - [ ] Embedding vs referencing
  - [ ] One-to-one relationships
  - [ ] One-to-many relationships
  - [ ] Many-to-many relationships
  - [ ] MongoDB schema validation
  - [ ] BSON data types

### Module 9. Mongoose ODM `🔴 P1`
- **Schemas, Models & Validation**
  - [ ] What is ODM?
  - [ ] Mongoose architecture
  - [ ] Schema creation
  - [ ] Models
  - [ ] Schema types
  - [ ] Required and default values
  - [ ] Custom validators
  - [ ] Getters and setters
  - [ ] Virtual properties
- **Methods, Hooks & Populate**
  - [ ] Instance methods
  - [ ] Static methods
  - [ ] Query helpers
  - [ ] Middleware / hooks
  - [ ] Pre and post hooks
  - [ ] Populate
- **Subdocuments, Queries & Performance**
  - [ ] Nested schemas
  - [ ] Subdocuments
  - [ ] Discriminators
  - [ ] Lean queries
  - [ ] Select and projection
  - [ ] Query chaining
  - [ ] Aggregation with Mongoose
  - [ ] Mongoose transactions
  - [ ] Connection management
  - [ ] Mongoose performance optimization

### Module 10. Advanced MongoDB and database engineering `🔴 P1`
- **Indexing Strategies**
  - [ ] Single-field indexes
  - [ ] Compound indexes
  - [ ] Unique indexes
  - [ ] Sparse indexes
  - [ ] Partial indexes
  - [ ] TTL indexes
  - [ ] Text indexes
  - [ ] Geospatial indexes
  - [ ] Multikey indexes
  - [ ] Index selectivity
  - [ ] Index intersection
- **Query Plans & Performance**
  - [ ] Query execution plans
  - [ ] explain() and executionStats
- **Aggregation Pipeline**
  - [ ] Aggregation pipeline
  - [ ] $match
  - [ ] $group
  - [ ] $project
  - [ ] $lookup
  - [ ] $unwind
  - [ ] $sort
  - [ ] $facet
  - [ ] $bucket
  - [ ] $addFields
  - [ ] $replaceRoot
- **Transactions, Concurrency & Replication**
  - [ ] ACID properties
  - [ ] Atomic operations
  - [ ] Transactions and sessions
  - [ ] Write conflicts
  - [ ] Optimistic concurrency
  - [ ] Pessimistic concurrency fundamentals
  - [ ] Read concern
  - [ ] Write concern
  - [ ] Read preferences
  - [ ] Connection pooling
  - [ ] Replica sets
  - [ ] Sharding
  - [ ] Database backups
  - [ ] Database restoration
  - [ ] Schema migrations
  - [ ] Database monitoring

---
## Part 4 — Authentication and application security

### Module 11. Authentication systems `🔴 P1`
- **Auth Models (Session, Cookie, JWT)**
  - [ ] Authentication vs authorization
  - [ ] Session-based authentication
  - [ ] Cookie-based authentication
  - [ ] Token-based authentication
  - [ ] JWT fundamentals
  - [ ] JWT structure
  - [ ] JWT signing and verification
- **Token Lifecycle & Refresh**
  - [ ] Access tokens
  - [ ] Refresh tokens
  - [ ] Token expiration
  - [ ] Refresh token rotation
  - [ ] Token revocation
  - [ ] Token blacklisting
- **Cookie Security & Password Hashing**
  - [ ] Secure cookie configuration
  - [ ] HttpOnly cookies
  - [ ] SameSite cookies
  - [ ] Secure cookie flag
  - [ ] Password hashing
  - [ ] bcrypt
  - [ ] Argon2
  - [ ] Salting
- **MFA, OAuth & Session Management**
  - [ ] Password reset flow
  - [ ] Email verification
  - [ ] OTP authentication
  - [ ] Multi-factor authentication (MFA)
  - [ ] Two-factor authentication (2FA)
  - [ ] OAuth 2.0
  - [ ] OpenID Connect (OIDC)
  - [ ] Google/GitHub login
  - [ ] Single Sign-On (SSO)
  - [ ] Session expiration
  - [ ] Device/session management
  - [ ] Account lockout
  - [ ] Login attempt tracking

### Module 12. Authorization and access control `🔴 P1`
- **Access Control Models**
  - [ ] Role-Based Access Control (RBAC)
  - [ ] Permission-Based Access Control
  - [ ] Attribute-Based Access Control (ABAC)
- **Permissions & Roles**
  - [ ] Resource-level authorization
  - [ ] Ownership-based authorization
  - [ ] Admin and user roles
  - [ ] Dynamic permissions
  - [ ] Role hierarchy
- **Enforcement & Multi-Tenancy**
  - [ ] Route protection
  - [ ] Middleware-based authorization
  - [ ] Multi-tenant authorization
  - [ ] Principle of least privilege

### Module 13. Backend and API security `🔴 P1`
- **OWASP & Injection Attacks**
  - [ ] OWASP Top 10
  - [ ] OWASP API Security Top 10
  - [ ] NoSQL injection
  - [ ] SQL injection fundamentals
  - [ ] Cross-Site Scripting (XSS)
  - [ ] Cross-Site Request Forgery (CSRF)
  - [ ] Server-Side Request Forgery (SSRF)
- **Access, Abuse & DDoS**
  - [ ] Broken access control
  - [ ] Mass assignment vulnerabilities
  - [ ] Insecure direct object references (IDOR)
  - [ ] Brute-force attacks
  - [ ] Denial of Service (DoS)
  - [ ] Distributed DoS (DDoS)
- **Headers, Validation & Rate Limiting**
  - [ ] CORS security
  - [ ] Helmet and security headers
  - [ ] Input validation
  - [ ] Input sanitization
  - [ ] Output encoding
  - [ ] Rate limiting
  - [ ] Request size limits
- **Secrets, Encryption & Auditing**
  - [ ] Secure password policies
  - [ ] Secrets management
  - [ ] Environment variable security
  - [ ] HTTPS/TLS
  - [ ] Data encryption at rest
  - [ ] Data encryption in transit
  - [ ] API key security
  - [ ] Dependency vulnerability scanning
  - [ ] Secure error messages
  - [ ] Audit logs
  - [ ] Security testing

---
## Part 5 — Advanced backend engineering

### Module 14. Redis and caching `🔴 P1`
- **Caching & Redis Data Types**
  - [ ] What is caching?
  - [ ] Cache architecture
  - [ ] Redis architecture
  - [ ] Redis installation
  - [ ] Redis data types
  - [ ] Strings
  - [ ] Lists
  - [ ] Sets
  - [ ] Sorted sets
  - [ ] Hashes
  - [ ] Redis expiration and TTL
- **Caching Patterns & Eviction**
  - [ ] Cache-aside pattern
  - [ ] Read-through caching
  - [ ] Write-through caching
  - [ ] Write-behind caching
  - [ ] Cache invalidation
  - [ ] Cache eviction policies
- **Cache Failure Modes**
  - [ ] LRU and LFU
  - [ ] Cache stampede
  - [ ] Cache penetration
  - [ ] Cache avalanche
- **Persistence, Pub/Sub & Locks**
  - [ ] Distributed caching
  - [ ] Redis persistence
  - [ ] Redis Pub/Sub
  - [ ] Redis Streams fundamentals
  - [ ] Redis transactions
  - [ ] Redis locking
  - [ ] Distributed locks
  - [ ] Redis failure handling

### Module 15. Background jobs and message queues `🔴 P1`
- **Queue Fundamentals & Brokers**
  - [ ] Synchronous vs asynchronous processing
  - [ ] Background job processing
  - [ ] Queue fundamentals
  - [ ] Producer and consumer
  - [ ] Worker processes
  - [ ] BullMQ
  - [ ] Redis-backed queues
  - [ ] RabbitMQ fundamentals
  - [ ] Apache Kafka fundamentals
  - [ ] Message brokers
- **Retries, Scheduling & DLQ**
  - [ ] Message acknowledgment
  - [ ] Retry mechanisms
  - [ ] Exponential backoff
  - [ ] Delayed jobs
  - [ ] Scheduled jobs
  - [ ] Repeatable jobs
  - [ ] Failed job handling
  - [ ] Dead-letter queues
- **Delivery Guarantees & Event-Driven**
  - [ ] Job prioritization
  - [ ] Concurrency control
  - [ ] Idempotent consumers
  - [ ] At-most-once delivery
  - [ ] At-least-once delivery
  - [ ] Exactly-once processing limitations
  - [ ] Event-driven architecture
  - [ ] Eventual consistency
  - [ ] Transactional outbox pattern

### Module 16. File handling and cloud storage `🔴 P1`
- **Multipart Uploads & Validation**
  - [ ] File upload fundamentals
  - [ ] Multipart/form-data
  - [ ] Multer
  - [ ] Single and multiple uploads
  - [ ] File size restrictions
  - [ ] MIME type validation
  - [ ] File signature validation
- **Cloud Storage & Presigned URLs**
  - [ ] File storage strategies
  - [ ] Local storage
  - [ ] Cloudinary
  - [ ] AWS S3
  - [ ] Object storage
  - [ ] Presigned URLs
  - [ ] Direct client uploads
- **Streaming, Chunking & Media Processing**
  - [ ] Streaming file uploads
  - [ ] Streaming file downloads
  - [ ] Large file uploads
  - [ ] Chunked uploads
  - [ ] Resumable uploads
  - [ ] Image optimization
  - [ ] Image transformations
  - [ ] Video processing fundamentals
  - [ ] Secure file access
  - [ ] File deletion and lifecycle policies

### Module 17. Real-time backend development `🔴 P1`
- **Real-Time Protocols**
  - [ ] Polling
  - [ ] Long polling
  - [ ] Server-Sent Events (SSE)
  - [ ] WebSocket fundamentals
  - [ ] WebSocket handshake
  - [ ] WebSocket lifecycle
- **Socket.IO & Messaging Features**
  - [ ] Socket.IO
  - [ ] Socket events
  - [ ] Rooms and namespaces
  - [ ] Private messaging
  - [ ] Group messaging
  - [ ] Online/offline status
  - [ ] Typing indicators
  - [ ] Read receipts
  - [ ] Real-time notifications
- **Auth, Scaling & Reliability**
  - [ ] Socket authentication
  - [ ] Connection management
  - [ ] Reconnection handling
  - [ ] Socket scaling
  - [ ] Redis adapter for Socket.IO
  - [ ] WebSocket security

### Module 18. API integrations and third-party services `🔴 P1`
- **HTTP Clients & Resilience**
  - [ ] Consuming external APIs
  - [ ] REST API clients
  - [ ] Axios and Fetch
  - [ ] Request timeouts
  - [ ] Retry strategies
- **Webhooks**
  - [ ] Webhook fundamentals
  - [ ] Webhook signature verification
  - [ ] Webhook retries
  - [ ] Webhook idempotency
- **Payments, Email, SMS & Push**
  - [ ] Payment gateway integration
  - [ ] Razorpay integration
  - [ ] Stripe integration
  - [ ] Email services
  - [ ] SMTP
  - [ ] Nodemailer
  - [ ] SMS services
  - [ ] Push notifications
  - [ ] Firebase Cloud Messaging
  - [ ] Google APIs
- **Limits, Versioning & Circuit Breakers**
  - [ ] Third-party API rate limits
  - [ ] API version compatibility
  - [ ] Circuit breakers for external services

---
## Part 6 — Scalability and performance engineering

### Module 19. Concurrency and performance `🟡 P2`
- **Concurrency & Event Loop**
  - [ ] Concurrency vs parallelism
  - [ ] Synchronous vs asynchronous execution
  - [ ] Race conditions
  - [ ] Deadlocks
  - [ ] Thread safety
  - [ ] Event loop blocking
  - [ ] CPU-bound vs I/O-bound tasks
  - [ ] Worker threads
  - [ ] Child processes
  - [ ] Cluster module
- **Memory & Profiling**
  - [ ] Memory management
  - [ ] Memory leaks
  - [ ] Heap and stack
  - [ ] Garbage collection
  - [ ] CPU profiling
  - [ ] Heap snapshots
- **Query, API & Payload Optimization**
  - [ ] Database query optimization
  - [ ] N+1 query problem
  - [ ] API response optimization
  - [ ] Payload optimization
  - [ ] Compression
  - [ ] Gzip and Brotli
  - [ ] Pagination optimization
  - [ ] Connection pooling
- **Load & Stress Benchmarking**
  - [ ] Load testing
  - [ ] Stress testing
  - [ ] Performance benchmarking

### Module 20. Scaling and distributed systems `🟡 P2`
- **Scaling & Load Balancing**
  - [ ] Vertical scaling
  - [ ] Horizontal scaling
  - [ ] Stateless architecture
  - [ ] Stateful architecture
  - [ ] Load balancing
  - [ ] Reverse proxy
  - [ ] Nginx fundamentals
  - [ ] Layer 4 vs Layer 7 load balancing
  - [ ] Round-robin
  - [ ] Least connections
  - [ ] Sticky sessions
  - [ ] Node.js clustering
  - [ ] Multi-instance deployment
- **Distributed Systems & Consistency**
  - [ ] Distributed systems fundamentals
  - [ ] CAP theorem
  - [ ] Consistency models
  - [ ] Strong consistency
  - [ ] Eventual consistency
  - [ ] Distributed transactions
  - [ ] Two-phase commit fundamentals
  - [ ] Saga pattern
  - [ ] Distributed locking
- **Resilience & Fault Tolerance**
  - [ ] Service discovery
  - [ ] Fault tolerance
  - [ ] High availability
  - [ ] Redundancy
  - [ ] Failover
  - [ ] Graceful degradation
  - [ ] Circuit breaker pattern
  - [ ] Bulkhead pattern
  - [ ] Retry and timeout patterns
  - [ ] Backpressure
  - [ ] Idempotency in distributed systems

---
## Part 7 — Testing and code quality

### Module 21. Backend testing `🔴 P1`
- **Testing Pyramid & Types**
  - [ ] Why testing is important
  - [ ] Testing pyramid
  - [ ] Unit testing
  - [ ] Integration testing
  - [ ] End-to-end testing
  - [ ] API testing
  - [ ] Regression testing
  - [ ] Smoke testing
  - [ ] Load testing
  - [ ] Stress testing
- **Tools & Frameworks**
  - [ ] Jest
  - [ ] Vitest
  - [ ] Supertest
  - [ ] Postman
  - [ ] Playwright
  - [ ] k6
- **Mocking, Test DB & Isolation**
  - [ ] Mocking and stubbing
  - [ ] Spies
  - [ ] Dependency mocking
  - [ ] Test database setup
  - [ ] Test fixtures
  - [ ] Test isolation
  - [ ] Database cleanup
- **Security, Webhooks & CI**
  - [ ] Authentication testing
  - [ ] Authorization testing
  - [ ] Error scenario testing
  - [ ] Webhook testing
  - [ ] Coverage reports
  - [ ] CI test automation

### Module 22. Code quality and maintainability `🔴 P1`
- **Linting, Formatting & Reviews**
  - [ ] ESLint
  - [ ] Prettier
  - [ ] TypeScript strict mode
  - [ ] Naming conventions
  - [ ] Code reviews
- **Git Workflows & Versioning**
  - [ ] Git branching strategies
  - [ ] Git merge and rebase
  - [ ] Pull requests
  - [ ] Semantic versioning
  - [ ] Dependency management
  - [ ] npm and pnpm
  - [ ] Lock files
  - [ ] Package management security
- **Refactoring & Documentation**
  - [ ] Refactoring
  - [ ] Technical debt
  - [ ] Documentation
  - [ ] API documentation
  - [ ] Architecture documentation
  - [ ] Code maintainability
  - [ ] Reusable modules
  - [ ] Dependency management and upgrades

---
## Part 8 — DevOps and production deployment

### Module 23. Docker and containerization `🔴 P1`
- **Containers, Images & Dockerfile**
  - [ ] Virtual machines vs containers
  - [ ] Docker architecture
  - [ ] Docker Engine
  - [ ] Docker images
  - [ ] Docker containers
  - [ ] Dockerfile
  - [ ] Docker commands
  - [ ] Image layers
- **Volumes, Networking & Compose**
  - [ ] Docker volumes
  - [ ] Bind mounts
  - [ ] Docker networking
  - [ ] Container ports
  - [ ] Docker Compose
  - [ ] Multi-container applications
- **Optimization, Security & Orchestration**
  - [ ] Multi-stage builds
  - [ ] Docker optimization
  - [ ] Docker security
  - [ ] Container health checks
  - [ ] Container orchestration fundamentals
  - [ ] Kubernetes fundamentals

### Module 24. CI/CD and cloud deployment `🔴 P1`
- **Environments & Linux/SSH**
  - [ ] Development environment
  - [ ] Staging environment
  - [ ] Production environment
  - [ ] Environment configuration
  - [ ] Linux fundamentals
  - [ ] Linux commands
  - [ ] SSH
  - [ ] Process management
  - [ ] Linux permissions
  - [ ] Bash scripting fundamentals
- **Nginx, DNS & SSL**
  - [ ] Server configuration
  - [ ] Nginx configuration
  - [ ] Domain configuration
  - [ ] DNS configuration
  - [ ] SSL certificates
  - [ ] HTTPS setup
  - [ ] Reverse proxy setup
- **CI/CD & Deployment Strategies**
  - [ ] GitHub Actions
  - [ ] CI pipelines
  - [ ] CD pipelines
  - [ ] Automated builds
  - [ ] Automated testing
  - [ ] Automated deployment
  - [ ] Deployment strategies
  - [ ] Rolling deployments
  - [ ] Blue-green deployments
  - [ ] Canary deployments
  - [ ] Rollbacks
  - [ ] Database migration deployment
- **AWS & Managed Cloud Services**
  - [ ] AWS fundamentals
  - [ ] EC2
  - [ ] S3
  - [ ] IAM
  - [ ] CloudWatch
  - [ ] Load Balancers
  - [ ] MongoDB Atlas deployment
  - [ ] Managed Redis
  - [ ] Cloud cost optimization

### Module 25. Logging, monitoring and production operations `🔴 P1`
- **Structured Logging & Tracing**
  - [ ] Application logging
  - [ ] Structured logging
  - [ ] Winston
  - [ ] Pino
  - [ ] Log levels
  - [ ] Request logging
  - [ ] Correlation IDs
  - [ ] Request tracing
  - [ ] Distributed tracing
- **Error Tracking, Metrics & APM**
  - [ ] Error tracking
  - [ ] Sentry
  - [ ] Metrics
  - [ ] Prometheus
  - [ ] Grafana
  - [ ] Application Performance Monitoring (APM)
- **Health Probes & Resource Monitoring**
  - [ ] Health check endpoints
  - [ ] Readiness probes
  - [ ] Liveness probes
  - [ ] Uptime monitoring
  - [ ] CPU monitoring
  - [ ] Memory monitoring
  - [ ] Database monitoring
- **Alerting, Incidents & Disaster Recovery**
  - [ ] Alerting
  - [ ] Incident management
  - [ ] Root cause analysis
  - [ ] Disaster recovery
  - [ ] Backup strategies
  - [ ] Recovery Time Objective (RTO)
  - [ ] Recovery Point Objective (RPO)
  - [ ] Production troubleshooting
  - [ ] Postmortems

---
## Part 9 — System design and architecture

### Module 26. Low-Level Design (LLD) `🟡 P2`
- **OOP & Design Principles**
  - [ ] Object-Oriented Programming (OOP)
  - [ ] Classes and objects
  - [ ] Encapsulation
  - [ ] Abstraction
  - [ ] Inheritance
  - [ ] Polymorphism
  - [ ] Composition vs inheritance
  - [ ] SOLID principles
- **UML Diagrams & Architecture**
  - [ ] UML class diagrams
  - [ ] Sequence diagrams
  - [ ] Component diagrams
  - [ ] Design patterns in practice
  - [ ] Class responsibility
  - [ ] Interface design
  - [ ] Extensible code architecture
- **Practical LLD Case Studies**
  - [ ] Designing reusable services
  - [ ] Designing notification systems
  - [ ] Designing payment modules
  - [ ] Designing booking systems

### Module 27. High-Level Design (HLD) `🟡 P2`
- **Requirements & Estimation**
  - [ ] What is system design?
  - [ ] Functional requirements
  - [ ] Non-functional requirements
  - [ ] Capacity estimation
  - [ ] Traffic estimation
  - [ ] Storage estimation
  - [ ] Bandwidth estimation
  - [ ] Latency and throughput
  - [ ] Availability and reliability
  - [ ] Scalability
  - [ ] Architecture diagrams
- **Databases, Caching & Messaging**
  - [ ] Database selection
  - [ ] SQL vs NoSQL
  - [ ] Database partitioning
  - [ ] Sharding strategies
  - [ ] Replication strategies
  - [ ] Caching strategies
  - [ ] CDN architecture
  - [ ] Message queue architecture
- **Gateways, Trade-offs & Microservices**
  - [ ] API Gateway
  - [ ] Load balancer design
  - [ ] Consistency and availability trade-offs
  - [ ] Fault tolerance
  - [ ] Data partitioning
  - [ ] Event-driven architecture
  - [ ] Microservices communication
  - [ ] Synchronous vs asynchronous communication
  - [ ] Cost and performance trade-offs

### Module 28. Microservices and advanced architecture `🟡 P2`
- **Service Boundaries & DDD**
  - [ ] Monolith vs microservices
  - [ ] Modular monolith
  - [ ] Microservices architecture
  - [ ] Service boundaries
  - [ ] Bounded contexts
  - [ ] Domain-driven design
- **Communication & Discovery**
  - [ ] API Gateway pattern
  - [ ] Service-to-service communication
  - [ ] REST-based communication
  - [ ] gRPC fundamentals
  - [ ] Message-based communication
  - [ ] Service discovery
  - [ ] Centralized configuration
  - [ ] Centralized logging
  - [ ] Distributed tracing
- **Data Consistency (Saga, CQRS, Outbox)**
  - [ ] Database per service
  - [ ] Saga pattern
  - [ ] Transactional outbox
  - [ ] Event sourcing
  - [ ] CQRS
  - [ ] Strangler pattern
  - [ ] Anti-corruption layer
- **Resilience, Ops & Trade-offs**
  - [ ] Service resilience
  - [ ] Microservices deployment
  - [ ] Microservices security
  - [ ] Microservices testing
  - [ ] Kubernetes and orchestration
  - [ ] When NOT to use microservices

---
## Part 10 — Real-world backend engineering practices
These are cross-cutting topics that you should apply throughout your learning.

### Module 29. Business logic and industry workflows `🟡 P2`
- **Commerce, Orders & Payments**
  - [ ] E-commerce workflows
  - [ ] Order lifecycle management
  - [ ] Inventory management
  - [ ] Payment processing
  - [ ] Refund and cancellation workflows
  - [ ] Booking and reservation systems
- **Subscriptions & Multi-Tenant SaaS**
  - [ ] Subscription management
  - [ ] Recurring payments
  - [ ] Multi-tenancy
  - [ ] SaaS architecture
  - [ ] Organization and team management
- **Auditing, Privacy & Search**
  - [ ] Audit trails
  - [ ] Soft delete vs hard delete
  - [ ] Data retention policies
  - [ ] Data privacy
  - [ ] GDPR fundamentals
  - [ ] Financial transaction integrity
  - [ ] Idempotent business operations
  - [ ] Notification preferences
  - [ ] Search architecture

### Module 30. Advanced and specialized backend topics `🔵 P3`
- **APIs & Streaming (GraphQL, gRPC, Kafka)**
  - [ ] GraphQL
  - [ ] GraphQL schemas and resolvers
  - [ ] GraphQL mutations and queries
  - [ ] DataLoader and N+1 problems
  - [ ] gRPC
  - [ ] Protocol Buffers
  - [ ] Apache Kafka
- **Search, Geo & Edge/Serverless**
  - [ ] Stream processing
  - [ ] Elasticsearch / OpenSearch
  - [ ] Full-text search
  - [ ] Geospatial queries
  - [ ] Multi-region architecture
  - [ ] Edge computing fundamentals
  - [ ] Serverless architecture
  - [ ] AWS Lambda
  - [ ] Cloud Functions
  - [ ] API Gateway services
- **IaC, K8s & Secrets**
  - [ ] Infrastructure as Code
  - [ ] Terraform fundamentals
  - [ ] Kubernetes advanced concepts
- **Migrations, Flags, Rate Limiting & Data**
  - [ ] Secrets vaults
  - [ ] Zero-downtime migrations
  - [ ] Feature flags
  - [ ] A/B testing infrastructure
  - [ ] Rate limiting algorithms (Token Bucket, Leaky Bucket, Fixed Window, Sliding Window)
  - [ ] Distributed scheduling
  - [ ] Data consistency and reconciliation
  - [ ] Data pipelines and ETL fundamentals

---
## Part 11 — Practical projects (must build)
*Theory complete karne ke baad in projects mein concepts implement karne hain:*

- **Foundation Builds (Levels 1–3)**
  - [ ] **Level 1: Authentication API** — *JWT, cookies, RBAC* #project
  - [ ] **Level 2: Blog backend** — *CRUD, pagination, search* #project
  - [ ] **Level 3: E-commerce backend** — *Orders, payments, inventory* #project
- **Real-Time & Queue Systems (Levels 4–6)**
  - [ ] **Level 4: Chat application** — *WebSockets, Redis* #project
  - [ ] **Level 5: Notification system** — *Queues, workers, events* #project
  - [ ] **Level 6: URL shortener** — *Caching, indexing, analytics* #project
- **Production & Distributed Scale (Levels 7–10)**
  - [ ] **Level 7: Booking system** — *Transactions, concurrency* #project
  - [ ] **Level 8: SaaS backend** — *Multi-tenancy, subscriptions* #project
  - [ ] **Level 9: Video processing platform** — *S3, streaming, workers* #project
  - [ ] **Level 10: Scalable social media backend** — *Distributed systems, feeds, caching* #project
