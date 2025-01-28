### Branching Strategy

This document outlines the branching strategy for our repository to maintain a clean and organized workflow.

---

#### **Branch Naming Convention**
Branches should follow the pattern:
**`<type>/<scope>/<description>`**

**Types**:
- `feature` - For new features or enhancements.
- `fix` - For bug fixes.
- `update` - For updates that do not introduce new features or fixes (e.g., documentation, minor improvements).

**Scope**:
- `fe` - Frontend changes.
- `be` - Backend changes.
- `app` - Changes affecting both frontend and backend.

**Description**:
- Briefly describe the purpose of the branch (use hyphens for spaces).

**Examples**:
- `feature/fe/add-login-form`
- `fix/be/integrate-gorm`
- `update/app/improve-performance`

---

#### **Release Branches**
For release-specific changes, use the format:
**`release/<version>`**

**Examples**:
- `release/v1.0.0`
- `release/v2.3.4`

---

#### **Best Practices**
1. Always create a new branch for your work. Avoid working directly on the main or release branches.
2. Ensure branch names are concise but descriptive.
3. Prefix the branch with the appropriate **type** and **scope** to clarify the purpose and impact of the changes.
