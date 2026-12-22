
# Task 03 – Attack Surface Diagram

## Objective
To visually represent the observed components of the authorised practice application and identify potential security risks.

## Application Architecture

```mermaid
flowchart TD
    A[Student / Tester] --> B[Web Browser]
    B --> C[PortSwigger Hosted Training Lab]
    C --> D[Practice Shopping Website]
    D --> E[Product Image Display]
    E --> F[Potential Path Traversal Risk]
```

## Component Description

| Component | Observation |
|---|---|
| Web Browser | Used to access the training application |
| Training Lab | Assigned PortSwigger exercise |
| Shopping Website | Practice application |
| Product Images | Visible application feature |
| Path Traversal | Potential vulnerability described by the lab |

## Risk Hypothesis

Improper validation of image file paths could potentially allow access to files outside the intended directory.

## Recommended Security Controls

1. Validate file paths.
2. Restrict access to approved directories.
3. Use secure file permissions.
4. Avoid accepting unrestricted file paths from users.

## Scope

Only the assigned PortSwigger training lab is included.

No public infrastructure scanning or third-party testing was performed.

## Conclusion

The application components and potential risk area have been represented in an attack-surface diagram.
