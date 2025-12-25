# 12-Month Path to World-Class Software Engineering

**Start Date:** December 26, 2025  
**End Date:** December 26, 2026  
**Non-Negotiable Rules:**
1. Code every single day (exceptions: genuine emergencies only)
2. Every learning item must produce working code committed to GitHub
3. No jumping ahead - complete each phase before moving forward
4. Monthly code review with senior friend (scheduled in advance)
5. No new resources/courses unless explicitly planned here

---

## Phase 1: Go Fundamentals (Months 1-2)
**Goal:** Write idiomatic Go without tutorials. Understand concurrency deeply.

### Month 1: Core Language
- [ ] [Tour of Go](https://go.dev/tour/) - Complete all sections
  - Build: CLI calculator (arithmetic + variables)
  - Repo: `go-calculator`
  - **Due: Week 1**

- [ ] [Go by Example](https://gobyexample.com/) - All 80+ examples
  - Build after every 10 examples without looking
  - Repo: `go-examples-practice`
  - **Due: Week 2-3**

- [ ] [Effective Go](https://go.dev/doc/effective_go) - Read completely
  - Refactor your calculator using effective Go patterns
  - **Due: Week 3**

- [ ] Build: **File Parser CLI**
  - Reads CSV, outputs JSON
  - Handles errors properly
  - Unit tests included
  - Repo: `csv-to-json`
  - **Due: Week 4**

**Deliverable:** 2 working CLI tools, 50+ commits

---

### Month 2: Concurrency & HTTP
- [ ] [Concurrency in Go](https://www.oreilly.com/library/view/concurrency-in-go/9781491941294/) - Chapters 1-4
  - Take notes, write examples
  - **Due: Week 1-2**

- [ ] Build: **Concurrent URL Fetcher**
  - Fetches 20 URLs concurrently
  - Uses goroutines, channels, context
  - Timeout handling, error aggregation
  - Repo: `concurrent-fetcher`
  - **Due: Week 2**

- [ ] Build: **REST API - Task Manager**
  - CRUD operations (in-memory storage first)
  - HTTP handlers, middleware
  - Proper error handling, logging
  - Repo: `task-api`
  - **Due: Week 3-4**

- [ ] Add PostgreSQL to Task Manager
  - Connection pooling
  - Prepared statements
  - Migration system
  - **Due: Week 4**

**Deliverable:** 2 working projects, understand goroutines/channels deeply

**Code Review #1 with senior friend:** Task API with database

---

## Phase 2: Data Structures & Real Projects (Months 3-4)
**Goal:** Build algorithmic thinking. Ship production-ready code.

### Month 3: DSA Foundation
- [ ] [Grokking Algorithms](https://www.manning.com/books/grokking-algorithms) - Chapters 1-6
  - Implement each algorithm in Go
  - Repo: `dsa-go`
  - **Due: Week 1-2**

- [ ] [NeetCode Roadmap](https://neetcode.io/roadmap) - Arrays & Hashing (15 problems)
  - Solve in Go
  - Write tests for each
  - Document time/space complexity
  - Repo: `leetcode-go`
  - **Due: Week 2-3**

- [ ] Build: **URL Shortener Service**
  - Hash generation, collision handling
  - PostgreSQL storage
  - Rate limiting
  - Analytics (click tracking)
  - Repo: `short-url`
  - **Due: Week 3-4**

**Deliverable:** URL shortener deployed on Railway/Fly.io

---

### Month 4: Production-Ready Code
- [ ] [Let's Go](https://lets-go.alexedwards.net/) - Complete book
  - Follow along, then rebuild without book
  - **Due: Week 1-3**

- [ ] Build: **Invoice Generator API**
  - PDF generation
  - Email sending
  - Authentication (JWT)
  - User accounts, invoice history
  - Proper logging, error handling
  - Repo: `invoice-api`
  - **Due: Week 3-4**

- [ ] Deploy Invoice API
  - Docker container
  - Environment variables
  - Health check endpoint
  - **Due: Week 4**

**Deliverable:** Invoice API deployed and usable

**Code Review #2 with senior friend:** Invoice API

---

## Phase 3: Systems Thinking (Months 5-6)
**Goal:** Understand distributed systems, networking, deployment.

### Month 5: Networking & Docker
- [ ] [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/index.php) - Chapters 1-3
  - Focus on HTTP, TCP, DNS
  - Build simple examples
  - **Due: Week 1-2**

- [ ] [Docker Deep Dive](https://www.docker.com/101-tutorial) - Official tutorial
  - Containerize all previous projects
  - Write Dockerfiles, docker-compose
  - **Due: Week 2**

- [ ] Build: **Server Health Monitor**
  - Pings multiple endpoints
  - Stores uptime history
  - Email alerts on downtime
  - Simple dashboard (HTML + htmx)
  - Repo: `server-monitor`
  - **Due: Week 3-4**

**Deliverable:** Monitoring tool running in Docker

---

### Month 6: Advanced Go & Distributed Systems
- [ ] [Let's Go Further](https://lets-go-further.alexedwards.net/) - Complete book
  - API versioning, rate limiting, background jobs
  - **Due: Week 1-3**

- [ ] [Designing Data-Intensive Applications](https://dataintensive.net/) - Chapters 1-5
  - Focus on: replication, partitioning, transactions
  - Take detailed notes
  - **Due: Week 2-4**

- [ ] NeetCode - Trees & Graphs (20 problems)
  - Repo: `leetcode-go`
  - **Due: Week 3-4**

- [ ] Build: **Distributed Key-Value Store** (simplified)
  - In-memory KV store
  - HTTP API
  - Replication between 3 nodes
  - Leader election (simple)
  - Repo: `kv-store`
  - **Due: Week 4**

**Deliverable:** Working distributed KV store

**Code Review #3 with senior friend:** KV store architecture

---

## Phase 4: Real-Time & Python AI (Months 7-8)
**Goal:** WebRTC basics, Python integration, microservices.

### Month 7: WebRTC & LiveKit Basics
- [ ] [WebRTC for the Curious](https://webrtcforthecurious.com/) - Read completely
  - Understand: ICE, STUN, TURN, SDP
  - **Due: Week 1**

- [ ] [LiveKit Docs](https://docs.livekit.io/) - Go SDK tutorials
  - Token generation
  - Room creation
  - Publishing/subscribing tracks
  - **Due: Week 1-2**

- [ ] Build: **Simple Video Chat**
  - Go backend (LiveKit integration)
  - React frontend (basic)
  - 1-on-1 video/audio
  - Repo: `video-chat-app`
  - **Due: Week 2-4**

**Deliverable:** Working video chat demo

---

### Month 8: Python AI Integration
- [ ] Python Async Basics
  - FastAPI tutorial
  - Async/await patterns
  - **Due: Week 1**

- [ ] Build: **Speech-to-Text Microservice**
  - Python FastAPI
  - Whisper integration (local or API)
  - Accepts audio, returns transcript
  - Repo: `stt-service`
  - **Due: Week 2**

- [ ] Build: **AI Processing Pipeline**
  - Go orchestrator
  - Python STT service
  - Basic LLM tagging (OpenAI API)
  - Store results in PostgreSQL
  - Repo: `ai-pipeline`
  - **Due: Week 3-4**

**Deliverable:** Working AI pipeline (audio → transcript → tags)

**Code Review #4 with senior friend:** AI pipeline architecture

---

## Phase 5: Enterprise Patterns (Months 9-10)
**Goal:** Authentication, observability, Kubernetes basics.

### Month 9: Auth & Security
- [ ] OAuth 2.0 / JWT deep dive
  - Implement from scratch (learning)
  - Then use proper library
  - **Due: Week 1**

- [ ] Build: **Auth Service**
  - User registration, login
  - JWT tokens, refresh tokens
  - Role-based access control (RBAC)
  - Password reset flow
  - Repo: `auth-service`
  - **Due: Week 2-3**

- [ ] Add Auth to Previous Projects
  - Invoice API
  - Video chat app
  - **Due: Week 4**

**Deliverable:** Reusable auth service

---

### Month 10: Observability & Kubernetes
- [ ] [Prometheus Docs](https://prometheus.io/docs/introduction/overview/) - Basics
  - Metrics, exporters, PromQL
  - **Due: Week 1**

- [ ] [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
  - Pods, services, deployments
  - **Due: Week 1-2**

- [ ] Add Observability to AI Pipeline
  - Prometheus metrics
  - Grafana dashboards
  - Structured logging
  - **Due: Week 2-3**

- [ ] Deploy AI Pipeline to Kubernetes
  - Local cluster (minikube)
  - Multiple services
  - Health checks
  - **Due: Week 4**

**Deliverable:** AI pipeline running on Kubernetes with monitoring

**Code Review #5 with senior friend:** Kubernetes deployment

---

## Phase 6: Talcr MVP (Months 11-12)
**Goal:** Build production-grade call monitoring system.

### Month 11: Core Features
- [ ] **Architecture Design**
  - System design document
  - Database schema
  - API contracts
  - Review with senior friend
  - **Due: Week 1**

- [ ] **SIP Integration Research**
  - FreePBX/Asterisk experimentation
  - LiveKit SIP connection
  - Call capture testing
  - Repo: `sip-experiments`
  - **Due: Week 1-2**

- [ ] **Talcr Backend v1**
  - Go backend orchestrator
  - LiveKit room management
  - Audio stream mirroring (SIP → LiveKit)
  - Basic call recording
  - PostgreSQL schema
  - Repo: `talcr-backend`
  - **Due: Week 2-4**

**Deliverable:** Backend that captures and mirrors calls

---

### Month 12: Frontend & Deployment
- [ ] **React Frontend**
  - Junior dashboard (listen to live calls)
  - Real-time streaming (LiveKit client)
  - Call history/playback
  - Repo: `talcr-frontend`
  - **Due: Week 1-2**

- [ ] **AI Features**
  - Live transcription
  - Call scoring (basic)
  - Keyword detection
  - **Due: Week 2-3**

- [ ] **Production Deployment**
  - Docker Compose / Kubernetes
  - TLS certificates
  - Internal subdomain
  - Monitoring & logging
  - **Due: Week 3-4**

- [ ] **Demo & Documentation**
  - Record demo video
  - Write deployment guide
  - API documentation
  - Share with sales contact
  - **Due: Week 4**

**Deliverable:** Talcr MVP deployed and demoable

**Final Code Review with senior friend:** Complete system

---

## Continuous (Throughout 12 Months)

### Weekly
- [ ] Blog post (alternating: technical / personal growth)
  - Start Month 3
  - Repo: Personal blog or dev.to

### Monthly
- [ ] Code review session with senior friend (scheduled in advance)
- [ ] Review progress, adjust if needed
- [ ] NeetCode problems (10-15 per month from Month 3 onwards)

### Reading (Fill gaps between building)
- [ ] [The Go Programming Language](https://www.gopl.io/) - Reference as needed
- [ ] [Writing an Interpreter in Go](https://interpreterbook.com/) - Months 5-7
- [ ] [UNIX and Linux System Administration Handbook](https://admin.com/) - Months 8-10
- [ ] [Modern Operating Systems](https://www.pearson.com/store/p/modern-operating-systems/P100000150867) - Months 9-11

---

## Success Metrics

### Every Month
- 20+ commits per week minimum
- 1 working project deployed
- Can explain what you built without looking at code

### Quarter 1 (Months 1-3)
- 4 deployed projects
- Comfortable writing Go without tutorials
- Pass technical screening for mid-level Go role

### Quarter 2 (Months 4-6)
- Shipped production-ready API
- Understand distributed systems fundamentals
- Can design system architecture

### Quarter 3 (Months 7-9)
- Built real-time application
- Integrated multiple services
- Production auth & security

### Quarter 4 (Months 10-12)
- Talcr MVP running
- Sales demo ready
- Senior friend approves your code quality

---

## Emergency Breaks

If you miss 3 days in a row:
1. Stop everything
2. Assess what went wrong
3. Adjust schedule if needed
4. Message senior friend for accountability

If a project takes 2x estimated time:
- That's normal, don't panic
- Finish it anyway
- Adjust next phase timeline
- Learn from estimation errors

If you want to add new resources:
- NO. Finish what's here first.
- After 6 months, additions can be discussed.

---

## The Contract

I commit to:
- Coding every day for 365 days
- No shortcuts or jumping ahead
- Finishing every project listed here
- Being honest when I struggle
- Respecting my senior friend's time
- Shipping working code, not perfect code

Signed: Godswill Umukoro  
Date: December 26, 2025

---
