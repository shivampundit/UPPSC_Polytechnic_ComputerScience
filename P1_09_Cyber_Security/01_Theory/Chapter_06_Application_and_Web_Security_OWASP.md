# Chapter 06: Application & Web Security (OWASP)

## Objectives
- Understand common web application risks and mitigations
- Apply secure coding practices aligned with OWASP Top 10
- Integrate security in SDLC and DevSecOps pipelines

## Theory
### OWASP Top Risks (examples)
- Injection (SQL/NoSQL/OS): use parameterized queries; input validation
- Broken Authentication: MFA, secure session mgmt, password policies
- Sensitive Data Exposure: encryption in transit (TLS) and at rest
- XML External Entities (XXE): secure parser configs, disable external entities
- Broken Access Control: enforce server-side checks; least privilege
- Security Misconfiguration: secure defaults, patching, minimal services
- XSS: output encoding, CSP, input validation
- Insecure Deserialization: validate data, avoid unsafe deserializers
- Using Vulnerable Components: inventory, SCA, patch management
- Insufficient Logging & Monitoring: centralized logs, alerts, audit trails

### Secure SDLC & DevSecOps
- Shift-left security: threat modeling, static/dynamic analysis, code reviews
- CI/CD: security gates, dependency scanning, secret detection
- Secure configuration: secrets management, vaults, KMS

### API Security
- Authentication/Authorization: OAuth2/OIDC, JWT best practices
- Rate limiting, input validation, error handling; schema validation

## Key Terms
- OWASP Top 10, CSP, SCA
- Threat modeling, SAST/DAST, Secrets management
- OAuth2/OIDC, JWT, Rate limiting

## Quick Revision
- Validate inputs, encode outputs; prefer prepared statements
- Log meaningful events; monitor and alert on anomalies
- Integrate security checks into CI/CD early

## Exam Tips
- Map risks to controls with concrete examples
- Provide a secure SDLC checklist
- Discuss safe JWT usage and common pitfalls

## Practice Questions
1. Secure a login flow against common attacks.
2. Outline CI/CD security gates for a microservice.
3. Prevent XSS and CSRF for a form submission.
4. Discuss dependency management and vulnerable components handling.
5. Design API auth with OAuth2/OIDC and JWT.
