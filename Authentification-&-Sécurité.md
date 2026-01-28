# 🔐 Authentication & Security

This page documents the authentication strategy chosen for the **Foresight** project.  
It focuses on **architectural decisions**, **their rationale**, **the timing of security introduction**, and **the impact on the existing API**.

This document is intentionally **decision-oriented**, not implementation-oriented.

---

## 1. Goals & Constraints

### Goals
- Secure the API without slowing down early development
- Keep the architecture maintainable and evolutive
- Avoid premature complexity
- Prepare a production-ready security model

### Constraints
- Very early MVP phase
- No frontend at this stage
- Business logic still evolving
- Solo / small team development

---

## 2. Authentication Strategy

### Chosen approach
- **JWT-based authentication**
- **Stateless REST API**
- Token transmitted via HTTP header  
  `Authorization: Bearer <token>`

### Why JWT?
- Stateless by design (no server-side session)
- Facilitates horizontal scalability
- Widely adopted industry standard
- Strong integration with Spring Security
- Compatible with future clients (web, mobile, CLI)

### Why not session-based authentication?
- Introduces server-side state
- Harder to scale
- Less suitable for a pure REST API

---

## 3. Mock User Strategy (Early Phase)

### Context
During the first iterations, the main priorities are:
- Validating business logic
- Stabilizing API contracts
- Iterating quickly

Introducing full authentication too early would:
- Increase friction
- Add unnecessary complexity
- Tighten coupling between business logic and security

### Decision
- Use a **mock user** during early development
- Inject a fixed user identity at request level
- No JWT validation at this stage

### Benefits
- Faster development cycles
- Simpler testing
- Clearer business logic
- API designed independently from security concerns

### Limitations
- Not secure
- No real access control
- Strictly temporary

### Exit criteria
The mock user is removed when:
- Core business endpoints are stabilized
- Business rules are validated
- Authentication requirements are clearly defined

---

## 4. Introduction of Spring Security

### Timing
Spring Security is introduced **after**:
- Core business endpoints are implemented
- API contracts are stable
- Authentication flows are clearly defined

### Rationale
Spring Security:
- Adds a complex filter chain
- Impacts the request lifecycle
- Requires well-defined authentication flows

Deferring its introduction allows:
- More accurate configuration
- Less refactoring
- Security aligned with real needs

---

## 5. Target Authentication Flow (Final State)

### Registration
1. User submits credentials
2. Password is hashed (BCrypt)
3. User is persisted
4. A JWT is generated

### Login
1. Credentials are validated
2. A JWT is generated
3. The client stores the token

### Authenticated request
1. Client sends the JWT in the header
2. Token is validated
3. User is injected into the Security Context
4. Request reaches the controller

---

## 6. API Impact

### Public endpoints
- `/api/v1/auth/register`
- `/api/v1/auth/login`
- `/actuator/health`

### Protected endpoints
- All business endpoints
- User-related data
- Accounts, transactions, budgets

### API design principles
- No explicit `userId` passed in secured requests
- User identity comes from the security context
- Clear separation between security and business logic

---

## 7. Security Principles

- Stateless authentication
- No plaintext password storage
- Generic error messages
- Minimal attack surface
- Clear separation of responsibilities

---

## 8. Out of Scope (MVP)

The following features are intentionally excluded:
- Refresh tokens
- Email verification
- Password reset flows
- OAuth2 / social login
- Fine-grained permissions

They may be added later.

---

## 9. Risks & Trade-offs

### Risks
- Mock user may hide security-related issues
- Security testing happens later in the lifecycle

### Mitigation
- Short mock phase
- Clear exit criteria
- Explicit documentation of decisions

---

## 10. Decision Summary

| Topic | Decision |
|------|---------|
Authentication | JWT
Security framework | Spring Security (introduced later)
Early phase | Mock user
Password hashing | BCrypt
Session management | Stateless
Authorization | Basic (roles)

---

## 11. Next Steps

1. Finalize user domain model
2. Implement mock user mechanism
3. Develop business endpoints
4. Introduce Spring Security
5. Replace mock user with JWT-based authentication
