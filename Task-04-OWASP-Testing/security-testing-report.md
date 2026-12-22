# Task 04 – OWASP Web Testing Lab

## 1. Objective

To understand common web application security risks, review important security controls, and document observations with appropriate recommendations.


## 2. Practice Environment

- **Learning Platform:** PortSwigger Web Security Academy
- **Environment:** Hosted browser-based training environment
- **Training Lab:** File Path Traversal – Simple Case
- **Testing Scope:** Assigned training exercises only
- **Local Installation:** Not performed

**Authorised Target:** Assigned PortSwigger training lab instance only.

**Scope Restrictions:**
- No scanning of PortSwigger infrastructure.
- No testing of other users' accounts.
- No testing of unrelated websites or systems.
- Activities limited to the assigned training exercise.

**Scope and Safety:**

All learning activities are restricted to the assigned training exercises.

**Note:** This is a hosted training environment and does not satisfy the original local isolated lab requirement unless an alternative is approved by the internship mentor.

## 3. Security Testing Areas

### A. Authentication Review

**Learning Platform:** PortSwigger Web Security Academy

**Topics Studied:**
1. Authentication concepts.
2. Difference between authentication and authorization.
3. Common authentication vulnerabilities.
4. Impact of vulnerable authentication.
5. Authentication security practices.

**Security Recommendations:**
1. Use strong authentication mechanisms.
2. Implement secure session management.
3. Provide appropriate login error messages.
4. Protect user credentials.
5. Use multi-factor authentication where appropriate.

**Learning Status:** Reviewed.

**Practical Testing Status:** Not performed.

**Confirmed Vulnerabilities:** None reported.

### B. Access Control Review

**Learning Platform:** PortSwigger Web Security Academy

**Topics Studied:**
1. Access control concepts.
2. Vertical access control.
3. Horizontal access control.
4. Context-dependent access control.

**Security Recommendations:**
1. Restrict access based on user permissions.
2. Deny access by default.
3. Verify permissions on the server.
4. Protect users' personal information.
5. Apply authorization checks to every protected resource.

**Learning Status:** Reviewed.

**Practical Testing Status:** Not performed.

**Confirmed Vulnerabilities:** None reported.

### C. Input Handling Review

**Learning Resource:** OWASP Input Validation Cheat Sheet

**Topics Studied:**
1. Input validation strategies.
2. Syntax and semantic validation.
3. Allowlist validation.
4. Server-side validation.
5. File upload validation.
6. Safe handling of user input.
7. Data type, format, and length validation.

**Security Recommendations:**
1. Validate all user inputs.
2. Check data types, formats, and lengths.
3. Use allowlist validation where appropriate.
4. Perform validation on the server.
5. Display clear error messages for invalid inputs.
6. Use secure file upload handling.
7. Use parameterized database queries where applicable.

**Learning Status:** Reviewed.

**Practical Testing Status:** Not performed.

**Confirmed Vulnerabilities:** None reported.

**Conclusion:** Studied input validation techniques and their importance in preventing malformed data and common web application security issues.

### D. Security Headers Review

**Learning Resource:** OWASP HTTP Headers Cheat Sheet

**Topics Studied:**
1. Content-Security-Policy (CSP).
2. Strict-Transport-Security (HSTS).
3. X-Content-Type-Options.
4. Referrer-Policy.
5. X-Frame-Options.

**Purpose of Security Headers:**

Security headers help browsers enforce security policies and protect web applications against common security threats.

**Security Recommendations:**
1. Configure a suitable Content Security Policy.
2. Enforce HTTPS using HSTS where appropriate.
3. Configure X-Content-Type-Options: nosniff.
4. Set an appropriate Referrer-Policy.
5. Restrict framing using CSP frame-ancestors or an appropriate X-Frame-Options policy.

**Learning Status:** Reviewed.

**Practical Testing Status:** Not performed.

**Confirmed Vulnerabilities:** None reported.

**Conclusion:** Studied HTTP security headers and their role in improving web application security.

---

## 4. Security Findings Summary

The following table records the current testing status. No vulnerabilities have been confirmed through practical testing.

| Security Area | Severity | Evidence | Root Cause | Remediation |
|---|---|---|---|---|
| Authentication | Not assessed | No practical evidence collected | Not determined | Review authentication controls |
| Access Control | Not assessed | No practical evidence collected | Not determined | Enforce permission checks |
| Input Handling | Not assessed | No practical evidence collected | Not determined | Validate user input |
| Security Headers | Not assessed | No response headers collected | Not determined | Configure appropriate security headers |

**Finding Status:** No confirmed security findings at this stage.

Severity ratings will be assigned only after an issue is identified and verified.

---

## 5. Business Impact

Weak web application security controls may result in:

1. Exposure of sensitive user information.
2. Unauthorised access to application resources.
3. Improper handling of user-submitted information.
4. Increased risk of common web application attacks.
5. Loss of user trust and application reliability.

---

## 6. Overall Security Recommendations

1. Implement secure authentication and session management.
2. Enforce server-side access permissions.
3. Validate and safely process user input.
4. Configure appropriate HTTP security headers.
5. Follow secure coding practices.
6. Conduct regular security reviews in authorised testing environments.

---

## 7. Evidence Register

| Evidence | Description | Status |
|---|---|---|
| Learning Progress | PortSwigger learning-path completion screenshot | Available |
| Authentication | Practical authentication testing evidence | Pending |
| Access Control | Practical access-control testing evidence | Pending |
| Input Handling | Practical input-validation evidence | Pending |
| Security Headers | Actual HTTP response-header evidence | Pending |

Evidence must be collected from the authorised training environment. Learning screenshots alone do not establish that practical security tests were performed.

---

## 8. Conclusion

This project documents the study of important web application security concepts, including authentication, access control, input validation, and HTTP security headers.

The learning materials provided an understanding of common security weaknesses and appropriate prevention techniques.

Practical testing and vulnerability verification remain pending. Further testing must be conducted in an approved authorised environment, and all findings must be supported by genuine evidence.

---

## 9. Author Details

**Student Name:** JAGADIESHWARAN SOMAYA.M

**Date:** 22 December 2026

**Signature:** Jagadiesh
