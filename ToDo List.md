---
title: Web Development Foundation — Weeks 01–13
type: learning-roadmap
status: active
area: Web Development
created: 2026-12-31
tags:
- web-development
- roadmap
- foundations
- revision
---
  
# Web Development Foundation
  
> [!abstract] End goal
> Re-learn and master the foundations from Weeks 1–13. The goal is not merely to finish the syllabus; it is to independently build, debug, explain, and ship a functional full-stack application.
  
> [!important] How to use this roadmap
> - Treat this as **re-learning + mastery**, not passive revision.
> - Tick a topic only after you can explain it and use it.
> - Keep detailed explanations, examples, and code in separate topic notes. This file is the tracker, not your textbook.
> - Use the mastery gate at the end of each week.
> - Revisit important concepts after 1, 3, and 7 days.
  
## Progress dashboard
  
| Phase | Weeks | Focus | Status |
|---|---:|---|---|
| 1 | 01–03 | Core foundations | ⬜ Not started |
| 2 | 04–08 | Backend foundations | ⬜ Not started |
| 3 | 09–13 | Frontend engineering | ⬜ Not started |
| 4 | — | Missing engineering foundations | ⬜ Not started |
| 5 | — | Final full-stack project | ⬜ Not started |
  
---
  
# Phase 1 — Core foundations
  
## Week 01 — HTML, CSS & JavaScript basics
  
**Outcome:** Build semantic, responsive pages and write JavaScript confidently using core language features.
  
### HTML
- [ ] HTML document structure
- [ ] Tags, elements, and attributes
- [ ] Semantic HTML
- [ ] Forms and input types
- [ ] Labels, buttons, and links
- [ ] Tables and lists
- [ ] Block vs inline elements
- [ ] HTML accessibility basics
  
### CSS
- [ ] Selectors and specificity
- [ ] Cascade and inheritance
- [ ] Box model
- [ ] Margin, padding, and border
- [ ] `display`: block, inline, inline-block
- [ ] `position`: static, relative, absolute, fixed, sticky
- [ ] Flexbox
- [ ] CSS Grid
- [ ] Responsive design
- [ ] Media queries
- [ ] Units: `px`, `%`, `rem`, `em`, `vh`, `vw`
- [ ] Pseudo-classes and pseudo-elements
- [ ] CSS transitions and animations
  
### JavaScript fundamentals
- [ ] Variables: `let`, `const`, `var`
- [ ] Primitive and reference types
- [ ] Strings, numbers, booleans, `null`, `undefined`
- [ ] Operators
- [ ] Type coercion
- [ ] Equality: `==` vs `===`
- [ ] Conditional statements
- [ ] Loops
- [ ] Functions
- [ ] Arrow functions
- [ ] Arrays and objects
- [ ] Array methods: `map`, `filter`, `reduce`
- [ ] `Object.keys`, `Object.values`, `Object.entries`
- [ ] Destructuring
- [ ] Spread and rest operators
- [ ] Template literals
  
### Additional gaps
- [ ] Truthy and falsy values
- [ ] Shallow vs deep copy
- [ ] Mutable vs immutable values
- [ ] Pass-by-value and reference behavior
- [ ] Optional chaining
- [ ] Nullish coalescing
- [ ] Error handling: `try/catch`
- [ ] JavaScript modules: `import` / `export`
  
### Mastery gate
- [ ] Build a responsive page from a blank file.
- [ ] Solve small JavaScript problems without copying solutions.
- [ ] Explain the difference between primitive and reference values.
- [ ] Use array and object methods without looking up every syntax.
  
**Related notes:** [[HTML]], [[CSS]], [[JavaScript]], [[JavaScript Data Types]]
  
---
  
## Week 02 — Async JavaScript & Promises
  
**Outcome:** Understand JavaScript's execution model and work confidently with asynchronous operations and APIs.
  
### JavaScript execution
- [ ] Single-threaded nature of JavaScript
- [ ] Synchronous vs asynchronous execution
- [ ] Call stack
- [ ] Execution context
- [ ] Web APIs
- [ ] Callback queue
- [ ] Event loop
- [ ] Microtask queue vs macrotask queue
  
### Asynchronous JavaScript
- [ ] Callbacks
- [ ] Callback hell
- [ ] Promises
- [ ] Promise lifecycle
- [ ] Promise chaining
- [ ] `Promise.resolve()` / `Promise.reject()`
- [ ] `Promise.all()`
- [ ] `Promise.allSettled()`
- [ ] `Promise.race()`
- [ ] `Promise.any()`
- [ ] `async` / `await`
- [ ] Error handling with `async` / `await`
- [ ] Fetch API
  
### Additional gaps
- [ ] `setTimeout()` and `setInterval()`
- [ ] Microtasks vs timers
- [ ] Sequential vs parallel execution
- [ ] Race conditions
- [ ] Handling failed API requests
- [ ] `AbortController`
- [ ] Promise composition
  
### Mastery gate
- [ ] Predict the output of event-loop examples.
- [ ] Fetch data from an API using `async` / `await`.
- [ ] Handle loading, success, and failure cases.
- [ ] Explain when to use sequential vs parallel requests.
  
**Related notes:** [[JavaScript Event Loop]], [[Promises]], [[Async Await]], [[Fetch API]]
  
---
  
## Week 03 — DOM & Bash
  
**Outcome:** Manipulate the browser DOM, understand browser behavior, and work comfortably in the terminal.
  
### DOM
- [ ] What is the DOM?
- [ ] DOM tree structure
- [ ] How the browser parses HTML
- [ ] DOM selection methods
- [ ] `getElementById()`
- [ ] `querySelector()`
- [ ] `querySelectorAll()`
- [ ] `innerHTML` vs `innerText` vs `textContent`
- [ ] `getAttribute()` and `setAttribute()`
- [ ] Creating and removing elements
- [ ] DOM manipulation
- [ ] Event listeners
- [ ] Event bubbling
- [ ] Event capturing
- [ ] `stopPropagation()`
- [ ] Event delegation
- [ ] Forms and form events
- [ ] `localStorage`
- [ ] `sessionStorage`
- [ ] `JSON.stringify()` and `JSON.parse()`
  
### Additional gaps
- [ ] Browser rendering pipeline
- [ ] Reflow and repaint
- [ ] DOM vs BOM
- [ ] Cookies vs localStorage vs sessionStorage
- [ ] Debouncing and throttling
- [ ] Accessibility and keyboard events
  
### Bash / terminal
- [ ] `pwd`, `cd`, `ls`
- [ ] `mkdir`, `touch`, `rm`
- [ ] `cp`, `mv`
- [ ] `cat`, `less`
- [ ] `grep`
- [ ] Pipes
- [ ] Redirection
- [ ] Environment variables
- [ ] `PATH`
- [ ] Basic shell scripting
  
### Project — Vanilla JavaScript TODO app
- [ ] Build the structure using HTML
- [ ] Style it using CSS
- [ ] Add, complete, and delete tasks using DOM manipulation
- [ ] Persist tasks using localStorage
- [ ] Handle empty and invalid input
- [ ] Make it responsive
- [ ] Build without React or a tutorial walkthrough
  
### Mastery gate
- [ ] Explain event bubbling and event delegation.
- [ ] Build and manipulate DOM elements independently.
- [ ] Explain browser storage options and their trade-offs.
- [ ] Navigate and manipulate files from the terminal.
  
**Related notes:** [[DOM]], [[Browser Rendering]], [[Browser Storage]], [[Bash]]
  
---
  
# Phase 2 — Backend foundations
  
## Week 04 — Node.js, Express & npm
  
**Outcome:** Understand the Node.js runtime and create a basic server using Express.
  
### Node.js
- [ ] What is Node.js?
- [ ] Browser JavaScript vs Node.js
- [ ] What is a JavaScript runtime?
- [ ] V8 engine
- [ ] Node.js architecture
- [ ] CommonJS vs ES Modules
- [ ] Node.js built-in modules
- [ ] File System API
- [ ] Path module
- [ ] Process object
- [ ] Environment variables
- [ ] npm
- [ ] `package.json`
- [ ] `package-lock.json`
- [ ] Dependencies vs devDependencies
- [ ] Installing external packages
- [ ] Fetch vs Axios
  
### Express
- [ ] What is an HTTP server?
- [ ] Creating an Express server
- [ ] Routes
- [ ] Request and response
- [ ] Route parameters
- [ ] Middleware
- [ ] Request lifecycle
- [ ] Error-handling middleware
  
### Additional gaps
- [ ] npm scripts
- [ ] Node.js event loop
- [ ] Streams and buffers
- [ ] Blocking vs non-blocking I/O
- [ ] Basic project folder structure
  
### Mastery gate
- [ ] Create an Express server from scratch.
- [ ] Create routes and return appropriate responses.
- [ ] Explain how middleware works and why order matters.
- [ ] Explain the roles of `package.json` and `package-lock.json`.
  
**Related notes:** [[Node.js]], [[npm]], [[Express.js]], [[Node.js Event Loop]]
  
---
  
## Week 05 — HTTP fundamentals, Git & middleware
  
**Outcome:** Understand how clients and servers communicate, and use Git safely in collaborative development.
  
### HTTP
- [ ] Client-server architecture
- [ ] Request-response cycle
- [ ] HTTP methods: GET, POST, PUT, PATCH, DELETE
- [ ] Status codes
- [ ] Headers
- [ ] Request body
- [ ] Query parameters
- [ ] URL and URL structure
- [ ] IP addresses
- [ ] Domains and DNS basics
- [ ] HTTP vs HTTPS
- [ ] Stateless nature of HTTP
  
### Express
- [ ] Middleware execution order
- [ ] Custom middleware
- [ ] CORS
- [ ] Preflight requests
- [ ] Request validation
- [ ] Error handling
  
### Git & GitHub
- [ ] `git init`
- [ ] `git clone`
- [ ] `git add`
- [ ] `git commit`
- [ ] `git push`
- [ ] `git pull`
- [ ] `git fetch`
- [ ] Branches
- [ ] Merge
- [ ] Merge conflicts
- [ ] Pull requests
- [ ] `.gitignore`
- [ ] Basic Git workflow
  
### Additional gaps
- [ ] TCP vs UDP basics
- [ ] TLS basics
- [ ] Cookies
- [ ] REST API principles
- [ ] Idempotency
- [ ] API versioning
- [ ] Common HTTP security headers
  
### Mastery gate
- [ ] Explain a complete HTTP request-response cycle.
- [ ] Choose appropriate HTTP methods and status codes.
- [ ] Explain CORS and preflight requests.
- [ ] Create a branch, merge changes, and resolve a practice conflict.
- [ ] Explain the difference between `git fetch` and `git pull`.
  
**Related notes:** [[HTTP]], [[REST APIs]], [[CORS]], [[Git]], [[DNS]], [[TCP and UDP]]
  
---
  
## Week 06 — Authentication & security
  
**Outcome:** Implement a secure authentication flow and understand common web security risks.
  
- [ ] Authentication vs authorization
- [ ] Sessions
- [ ] Cookies
- [ ] JWT structure
- [ ] JWT signing and verification
- [ ] Access tokens
- [ ] Refresh tokens
- [ ] Password hashing
- [ ] bcrypt / Argon2 concepts
- [ ] Protected routes
- [ ] Authentication middleware
- [ ] Frontend-backend integration
- [ ] Login and signup flows
- [ ] Token expiration
- [ ] Logout
- [ ] Secret management
- [ ] Environment variables
  
### Additional gaps
- [ ] CSRF
- [ ] XSS
- [ ] SQL / NoSQL injection basics
- [ ] Secure cookie flags: HttpOnly, Secure, SameSite
- [ ] Rate limiting login attempts
- [ ] Why passwords must never be stored in plain text
  
### Mastery gate
- [ ] Explain authentication vs authorization.
- [ ] Explain the lifecycle of an access token and refresh token.
- [ ] Implement signup and login with password hashing.
- [ ] Protect a backend route.
- [ ] Explain how cookie security flags reduce risk.
- [ ] Never expose secrets in frontend code or version control.
  
**Related notes:** [[Authentication]], [[Authorization]], [[JWT]], [[Web Security]]
  
---
  
## Week 07 — MongoDB & validation
  
**Outcome:** Design and query a database, validate incoming data, and understand basic performance trade-offs.
  
### Database fundamentals
- [ ] What is a database?
- [ ] SQL vs NoSQL
- [ ] Database, collection, document
- [ ] MongoDB architecture
- [ ] BSON vs JSON
- [ ] CRUD operations
- [ ] MongoDB queries
- [ ] Filtering and sorting
- [ ] Schema design
- [ ] Relationships
- [ ] Referencing vs embedding
- [ ] Aggregation pipeline
- [ ] Indexes
- [ ] MongoDB Compass
  
### Validation
- [ ] Input validation
- [ ] Zod
- [ ] Schema validation
- [ ] Required and optional fields
- [ ] Custom validation
- [ ] Validation error handling
  
### Additional gaps
- [ ] Database connection lifecycle
- [ ] Unique constraints
- [ ] Data consistency
- [ ] Pagination
- [ ] Query performance
- [ ] Database indexes and trade-offs
  
### Mastery gate
- [ ] Design collections for a small application.
- [ ] Perform CRUD operations independently.
- [ ] Explain embedding vs referencing and when to use each.
- [ ] Validate request data using Zod.
- [ ] Explain why indexes help and what they cost.
  
**Related notes:** [[Databases]], [[MongoDB]], [[Database Indexing]], [[Zod Validation]]
  
---
  
## Week 08 — Backend project
  
**Project:** Course Selling App backend
  
**Outcome:** Build a complete backend independently, from data models to protected APIs.
  
### Core functionality
- [ ] User signup and login
- [ ] Password hashing
- [ ] JWT authentication
- [ ] User and admin roles
- [ ] Course creation
- [ ] Course listing
- [ ] Course updates and deletion
- [ ] Course purchase
- [ ] Protected endpoints
- [ ] Input validation
- [ ] Database relationships
- [ ] Error handling
- [ ] API testing using Postman
- [ ] Proper project structure
  
### Additional engineering gaps
- [ ] Centralized error handling
- [ ] Logging
- [ ] Configuration management
- [ ] API documentation
- [ ] Basic unit testing
- [ ] Pagination and filtering
- [ ] Secure handling of user input
  
### Project completion gate
- [ ] Design API endpoints before implementation.
- [ ] Define database models and relationships.
- [ ] Implement authentication and authorization.
- [ ] Validate every relevant input.
- [ ] Test success and failure cases in Postman.
- [ ] Handle errors consistently.
- [ ] Document important endpoints.
- [ ] Explain the architecture without looking at code.
  
**Related notes:** [[Backend Project — Course Selling App]], [[REST APIs]], [[MongoDB]], [[Authentication]]
  
---
  
# Phase 3 — Frontend engineering
  
## Week 09 — React basics
  
**Outcome:** Build component-based interfaces and understand React's state and data flow.
  
- [ ] Why React?
- [ ] DOM vs Virtual DOM
- [ ] React components
- [ ] Functional components
- [ ] JSX
- [ ] Props
- [ ] State
- [ ] `useState`
- [ ] Event handling
- [ ] Conditional rendering
- [ ] List rendering
- [ ] Keys
- [ ] Component composition
- [ ] Controlled components
- [ ] Forms in React
  
### Additional gaps
- [ ] Reconciliation
- [ ] Component lifecycle concepts
- [ ] One-way data flow
- [ ] Lifting state up
- [ ] State immutability
- [ ] Why direct state mutation is problematic
  
### Mastery gate
- [ ] Build reusable components from scratch.
- [ ] Pass data through props.
- [ ] Manage state and events correctly.
- [ ] Build and validate a controlled form.
- [ ] Explain why React state should be treated immutably.
  
**Related notes:** [[React]], [[JSX]], [[React Props and State]], [[React Reconciliation]]
  
---
  
## Week 10 — React advanced
  
**Outcome:** Build multi-page React applications and connect them to backend APIs.
  
- [ ] Single Page Applications
- [ ] Client-side routing
- [ ] React Router
- [ ] Nested routes
- [ ] Dynamic routes
- [ ] Context API
- [ ] Prop drilling
- [ ] State lifting
- [ ] Provider pattern
- [ ] Connecting frontend to backend
- [ ] API fetching in React
  
### Additional gaps
- [ ] Loading, error, and empty states
- [ ] Protected routes
- [ ] URL parameters
- [ ] Search parameters
- [ ] Component re-rendering
- [ ] React rendering behavior
  
### Mastery gate
- [ ] Build a multi-page React application.
- [ ] Implement nested and dynamic routes.
- [ ] Fetch data from a backend API.
- [ ] Handle loading, error, and empty states.
- [ ] Explain when Context API is useful and when it is not.
  
**Related notes:** [[React Router]], [[React Context]], [[API Integration]]
  
---
  
## Week 11 — Hooks & state management
  
**Outcome:** Use hooks correctly and choose appropriate approaches for local, global, and server state.
  
### React hooks
- [ ] `useState`
- [ ] `useEffect`
- [ ] `useRef`
- [ ] `useMemo`
- [ ] `useCallback`
- [ ] Custom hooks
- [ ] Dependency arrays
- [ ] Cleanup functions
- [ ] `useDebounce`
- [ ] `useFetch`
  
### State management
- [ ] Why state management?
- [ ] Local vs global state
- [ ] Context API
- [ ] Recoil
- [ ] Atoms
- [ ] Selectors
- [ ] `atomFamily`
- [ ] `selectorFamily`
- [ ] State subscriptions
  
### Additional gaps
- [ ] Stale closures
- [ ] Infinite `useEffect` loops
- [ ] Race conditions in data fetching
- [ ] When NOT to use `useMemo` / `useCallback`
- [ ] State management vs server-state management
- [ ] React DevTools
  
### Mastery gate
- [ ] Explain the purpose of each core hook.
- [ ] Use effects with correct dependencies and cleanup.
- [ ] Build at least one useful custom hook.
- [ ] Diagnose a stale-closure or effect-loop bug.
- [ ] Distinguish client state from server state.
- [ ] Explain the trade-offs of the state-management tool used.
  
**Related notes:** [[React Hooks]], [[useEffect]], [[React State Management]], [[Stale Closures]]
  
---
  
## Week 12 — UI/UX primitives
  
**Outcome:** Build consistent, reusable, accessible UI components.
  
- [ ] UI vs UX
- [ ] Design systems
- [ ] Component architecture
- [ ] Reusable components
- [ ] Buttons
- [ ] Inputs
- [ ] Modals
- [ ] Dialogs
- [ ] Dropdowns
- [ ] Tooltips
- [ ] Cards
- [ ] Tables
- [ ] Sidebars
- [ ] Navigation
- [ ] Form design
- [ ] Spacing systems
- [ ] Typography
- [ ] Color systems
- [ ] Responsive layouts
  
### Additional gaps
- [ ] Accessibility (ARIA basics)
- [ ] Keyboard navigation
- [ ] Focus management
- [ ] Semantic components
- [ ] Responsive design principles
- [ ] Loading skeletons
- [ ] Empty states
- [ ] Error states
- [ ] Component variants
  
### Mastery gate
- [ ] Build reusable UI primitives.
- [ ] Keep spacing, typography, and colors consistent.
- [ ] Make components keyboard accessible.
- [ ] Implement focus management for dialogs.
- [ ] Design loading, empty, and error states.
  
**Related notes:** [[UI UX]], [[Design Systems]], [[Web Accessibility]], [[Component Architecture]]
  
---
  
## Week 13 — Tailwind CSS
  
**Outcome:** Build responsive interfaces efficiently with utility-first CSS and reusable component patterns.
  
- [ ] Utility-first CSS
- [ ] Tailwind installation and configuration
- [ ] Responsive breakpoints
- [ ] Flexbox
- [ ] Grid
- [ ] Spacing
- [ ] Typography
- [ ] Colors
- [ ] Borders
- [ ] Shadows
- [ ] Positioning
- [ ] Hover and focus states
- [ ] Dark mode
- [ ] Reusable components
- [ ] Ref arrays
- [ ] Building sidebars
  
### Additional gaps
- [ ] Tailwind class composition
- [ ] Conditional classes
- [ ] Component variants
- [ ] Reusable design tokens
- [ ] Responsive-first thinking
- [ ] Tailwind + shadcn/ui
- [ ] CSS debugging using browser DevTools
  
### Mastery gate
- [ ] Recreate a responsive layout from a reference.
- [ ] Build reusable component styles.
- [ ] Implement responsive navigation or a sidebar.
- [ ] Use variants and conditional classes cleanly.
- [ ] Debug layout issues using browser DevTools.
  
**Related notes:** [[Tailwind CSS]], [[shadcn ui]], [[Responsive Design]], [[Browser DevTools]]
  
---
  
# Phase 4 — Missing engineering foundations
  
> [!note] Why this phase exists
> These topics strengthen the gaps that are easy to miss when following a course week by week. They are not all equally urgent; prioritize the ones that support the projects and concepts above.
  
## JavaScript internals
- [ ] Scope
- [ ] Lexical environment
- [ ] Closures
- [ ] Hoisting
- [ ] Temporal Dead Zone (TDZ)
- [ ] `this` keyword
- [ ] Prototypes
- [ ] Prototypal inheritance
  
## Browser
- [ ] Rendering pipeline
- [ ] Event loop
- [ ] Browser storage
- [ ] Caching
- [ ] CORS
  
## Networking
- [ ] DNS
- [ ] TCP
- [ ] TLS
- [ ] HTTP/1.1 vs HTTP/2 vs HTTP/3
  
## Backend
- [ ] REST principles
- [ ] Validation
- [ ] Logging
- [ ] Error handling
- [ ] API security
  
## Database
- [ ] Indexing
- [ ] Normalization basics
- [ ] Transactions
- [ ] Query optimization
  
## React
- [ ] Reconciliation
- [ ] Rendering
- [ ] Stale closures
- [ ] Performance optimization
  
## Testing
- [ ] Unit testing
- [ ] Integration testing
- [ ] End-to-end (E2E) testing
- [ ] Mocking
  
## Engineering practices
- [ ] Debugging
- [ ] Git workflows
- [ ] Code quality
- [ ] Clean architecture
  
## Accessibility
- [ ] Semantic HTML
- [ ] ARIA
- [ ] Keyboard navigation
  
## Security
- [ ] XSS
- [ ] CSRF
- [ ] Injection
- [ ] Authentication security
  
---
  
# Phase 5 — Final mastery & project
  
## Mastery checklist — use for every important topic
  
- [ ] **Explain:** Explain the concept without looking at notes.
- [ ] **Why:** Explain why the concept exists and what problem it solves.
- [ ] **How:** Describe how it works internally at an appropriate depth.
- [ ] **Code:** Implement it without following a tutorial.
- [ ] **Debug:** Identify and fix common errors.
- [ ] **Apply:** Use it in a real project.
- [ ] **Recall:** Re-test after 1, 3, and 7 days.
  
## Final full-stack application
  
- [ ] Plan the application and define its core features.
- [ ] Design the database schema.
- [ ] Design API endpoints.
- [ ] Build the backend independently.
- [ ] Build the frontend independently.
- [ ] Connect frontend and backend.
- [ ] Implement authentication and authorization.
- [ ] Integrate MongoDB.
- [ ] Validate user input.
- [ ] Handle loading, error, and empty states.
- [ ] Make the UI responsive and accessible.
- [ ] Test important functionality.
- [ ] Debug independently.
- [ ] Write a useful README and API documentation.
- [ ] Push clean code to GitHub.
- [ ] Explain the complete application architecture.
  
---
  
# Study & revision log
  
Use this section to record actual study sessions. Add a new entry each time you study.
  
## Session template
  
```markdown
### YYYY-MM-DD — Topic
- What I learned:
- What I could explain without notes:
- What I implemented:
- What confused me:
- What I need to revisit:
- Next recall: +1 day / +3 days / +7 days
```
  
---
  
# Notebook allocation reference
  
For the 400-page notebook, the approximate allocation is:
  
| Pages | Subject |
|---|---|
| 1–35 | HTML, CSS, JavaScript basics |
| 36–65 | JS internals + Async JS |
| 66–80 | DOM + Browser |
| 81–105 | Node.js + HTTP + Express |
| 106–125 | Auth + MongoDB |
| 126–150 | React + Hooks |
| 151–165 | UI/UX + Tailwind |
| 166–180 | Testing + Security + missing gaps |
  
> [!tip] Note-taking rule
> These page ranges are approximate, not strict limits. Write only what helps you understand, recall, explain, or implement a concept. Do not sacrifice understanding to fit a page allocation.
  
---
  
# Final reminder
  
> **The target is not to mark all 13 weeks complete. The target is to use these foundations to build a functional full-stack application independently, without relying on a step-by-step tutorial.**