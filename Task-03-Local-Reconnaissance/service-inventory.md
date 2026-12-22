# Task 03 – Service Inventory

## Objective
To identify and document the visible components and potential security risks of the authorised practice application.

## Target Details

- Application: PortSwigger Web Security Academy
- Training Lab: File Path Traversal – Simple Case
- Environment: Hosted practice environment
- Testing Scope: Assigned lab only

## Service and Feature Inventory

| Component | Observation | Status |
|---|---|---|
| Web application | Practice shopping website | Identified |
| Product images | Images displayed on the application | Identified |
| Image display functionality | Covered by the path traversal exercise | Identified |
| Network services and ports | Not independently verified | Unknown |
| Server software and version | Not independently verified | Unknown |
| HTTP headers | Not independently verified | Unknown |
| Application routes | Not independently verified | Unknown |

## Potential Risk Hypothesis

The lab description identifies a potential file path traversal vulnerability in product image display functionality.

**Potential impact:** Unauthorised access to files if the application does not properly validate file paths.

## Safety Restrictions

- No public network scanning.
- No third-party system testing.
- No automated scanning performed.
- Only the assigned training environment is in scope.

## Conclusion

The available application features and potential security risk were documented. Technical service details remain unverified.
