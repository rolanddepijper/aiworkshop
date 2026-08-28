# Phase 4: Validation and Pull Request

## Overview

Verify the refactored code compiles correctly, create a feature branch, commit changes, and create a pull request for review.

**Dependencies:** PHASE-3 (All code changes must be complete)  
**Estimated Effort:** Low

---

## TASK-4.1: Compile and Verify All ABL Files

### Description

Compile all modified and created ABL files to verify there are no syntax errors.

### Files to Compile

1. `src/business/ItemDataset.i` - Included via other files
2. `src/business/ItemEntity.cls`
3. `src/business/EntityFactory.cls`
4. `src/ItemWin.w`

### Implementation Details

Use the existing build configuration. Run the ABL compiler on each file:

```bash
# Example compilation commands (adjust based on project build system)
# Check build.xml for project-specific compilation commands
ant compile
```

Or if using direct compilation:
```bash
# From project root with PROPATH configured
prowin -b -p src/business/ItemEntity.cls
prowin -b -p src/business/EntityFactory.cls
prowin -b -p src/ItemWin.w
```

### Acceptance Criteria

- [ ] ItemEntity.cls compiles without errors
- [ ] EntityFactory.cls compiles without errors
- [ ] ItemWin.w compiles without errors
- [ ] No unresolved references or missing includes

---

## TASK-4.2: Create Feature Branch

### Description

Create a new feature branch for the refactoring work.

### Implementation Details

```bash
git checkout -b feature/refactor-itemwin-business-entity
```

**Branch naming convention:** `feature/refactor-itemwin-business-entity`

### Acceptance Criteria

- [ ] Feature branch created from main/master
- [ ] Branch name follows project conventions

---

## TASK-4.3: Commit Changes

### Description

Stage and commit all changes with a descriptive commit message.

### Files to Commit

| File | Action |
|------|--------|
| `src/business/ItemDataset.i` | New file |
| `src/business/ItemEntity.cls` | New file |
| `src/business/EntityFactory.cls` | Modified |
| `src/ItemWin.w` | Modified |

### Implementation Details

```bash
# Stage all changes
git add src/business/ItemDataset.i
git add src/business/ItemEntity.cls
git add src/business/EntityFactory.cls
git add src/ItemWin.w

# Commit with descriptive message
git commit -m "Refactor ItemWin.w to use Business Entity pattern

- Create ItemDataset.i with temp-table and dataset definition
- Create ItemEntity.cls with GetItemByNumber, UpdateItem, ValidateItem methods
- Update EntityFactory.cls to provide ItemEntity singleton
- Refactor ItemWin.w to use ItemEntity instead of direct database access
- Move validation logic (price != 0, total value <= 6000) to ItemEntity

Closes #1"
```

### Acceptance Criteria

- [ ] All new and modified files staged
- [ ] Commit message describes changes clearly
- [ ] Commit message references Issue #1

---

## TASK-4.4: Create Pull Request

### Description

Push the feature branch and create a pull request for code review.

### Implementation Details

```bash
# Push feature branch to origin
git push -u origin feature/refactor-itemwin-business-entity

# Create pull request using gh CLI
gh pr create \
  --title "Refactor ItemWin.w to use Business Entity pattern" \
  --body "## Summary

This PR refactors ItemWin.w from legacy fat-client code to use the Business Entity pattern as documented in doc/business-entity-pattern.md.

## Changes

### New Files
- \`src/business/ItemDataset.i\` - Temp-table and dataset definition for Item
- \`src/business/ItemEntity.cls\` - Business entity with CRUD and validation methods

### Modified Files
- \`src/business/EntityFactory.cls\` - Added GetItemEntity() method
- \`src/ItemWin.w\` - Refactored to use ItemEntity instead of direct database access

## Validation Rules Moved to Entity

| Rule | Description |
|------|-------------|
| VAL-001 | Price cannot be zero |
| VAL-002 | Total onhand value (OnHand × Price) cannot exceed 6000 |

## Testing

- [ ] Get Item button retrieves item data correctly
- [ ] Save button validates and saves price changes
- [ ] Validation errors display correctly
- [ ] Item not found errors display correctly

Closes #1"
```

### Acceptance Criteria

- [ ] Feature branch pushed to origin
- [ ] Pull request created with clear description
- [ ] PR references Issue #1
- [ ] PR ready for code review

---

## Phase Completion Criteria

- [ ] All files compile without errors
- [ ] Feature branch created and pushed
- [ ] All changes committed with descriptive message
- [ ] Pull request created and linked to Issue #1
- [ ] Implementation ready for review
