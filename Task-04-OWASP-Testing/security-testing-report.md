# Task 04 – OWASP Web Testing Lab

## 1. Objective

To review common web application security risks and document findings with suitable security improvements.

## 2. Practice Environment

- Application: OWASP Juice Shop / Approved Training Lab
- Environment: To be confirmed
- Authorised target: To be confirmed
- Testing scope: Authorised training application only

## 3. Security Testing Areas

### A. Authentication
Review login, logout and authentication behaviour.

### Authentication Review

**Learning Platform:** PortSwigger Web Security Academy

**Topics Reviewed:**
- Authentication concepts
- Authentication vs Authorization
- Common authentication vulnerabilities
- Impact of vulnerable authentication
- Authentication security practices

**Security Recommendations:**
1. Use strong authentication mechanisms.
2. Implement secure session management.
3. Provide appropriate login error messages.
4. Protect user credentials.
5. Use multi-factor authentication where appropriate.

**Practical Testing Status:** Pending.

**Confirmed Vulnerabilities:** None reported.

### B. Access Control
Review whether users can access only the information permitted to them.


### Access Control Review

**Learning Platform:** PortSwigger Web Security Academy

**Topics Reviewed:**
- Access control concepts
- Vertical access control
- Horizontal access control
- Context-dependent access control

**Security Recommendations:**
1. Restrict access based on user permissions.
2. Deny access by default.
3. Verify permissions on the server.
4. Protect users' personal information.

**Practical Testing Status:** Pending.

**Confirmed Vulnerabilities:** None reported.

### C. Input Handling
Review form validation and how the application handles invalid input.

### D. Security Headers
Review the security-related HTTP response headers.

## 4. Findings Table

| Area | Severity | Evidence | Root Cause | Remediation |
|---|---|---|---|---|
| Authentication | Pending | Not tested | Not determined | Review authentication controls |
| Access Control | Pending | Not tested | Not determined | Enforce permission checks |
| Input Handling | Pending | Not tested | Not determined | Validate user input |
| Security Headers | Pending | Not tested | Not determined | Configure appropriate security headers |

## 5. Business Impact

Security weaknesses may expose user information, allow unauthorised access or affect application reliability.

## 6. Security Recommendations

1. Use secure authentication practices.
2. Enforce server-side access permissions.
3. Validate and safely process user input.
4. Configure suitable security headers.

## 7. Conclusion

This report documents the planned security review. Actual findings, evidence and severity ratings will be added only after testing the approved training application.

## 8. Author Details

Student Name: JAGADIESHWARAN SOMAYA.M

Date: 22 December 2026

Signature:Jagadiesh
