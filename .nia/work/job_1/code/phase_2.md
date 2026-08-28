# Phase 2: Update EntityFactory

## Overview

Update the EntityFactory singleton class to include ItemEntity management.

**Dependencies:** PHASE-1 (ItemEntity.cls must exist)  
**Estimated Effort:** Low

---

## TASK-2.1: Add ItemEntity to EntityFactory.cls

### Description

Modify `src/business/EntityFactory.cls` to add ItemEntity support: USING statement, instance variable, getter method, and cleanup handling.

### File Path

`src/business/EntityFactory.cls`

### Implementation Details

Apply the following changes to the existing file:

#### Change 1: Add USING Statement

**Location:** After line containing `USING business.CustomerEntity.`

**Add:**
```abl
USING business.ItemEntity.
```

#### Change 2: Add Instance Variable

**Location:** After line containing `VAR PRIVATE CustomerEntity objCustomerEntityInstance.`

**Add:**
```abl
VAR PRIVATE ItemEntity objItemEntityInstance.
```

#### Change 3: Add Getter Method

**Location:** After the `GetCustomerEntity()` method, before `ResetInstances()` method

**Add:**
```abl
    /*------------------------------------------------------------------------------
     Purpose: Get the singleton instance of ItemEntity
     Notes:
    ------------------------------------------------------------------------------*/
    METHOD PUBLIC ItemEntity GetItemEntity():
        IF objItemEntityInstance = ? THEN
            objItemEntityInstance = NEW ItemEntity().
        
        RETURN objItemEntityInstance.
    END METHOD.
```

#### Change 4: Update ResetInstances Method

**Location:** Inside `ResetInstances()` method, after CustomerEntity cleanup

**Add:**
```abl
        IF VALID-OBJECT(objItemEntityInstance) THEN
            DELETE OBJECT objItemEntityInstance.
        
        objItemEntityInstance = ?.
```

### Expected Final State

The modified EntityFactory.cls should include:

```abl
USING Progress.Lang.*.
USING business.CustomerEntity.
USING business.ItemEntity.
USING business.EntityFactory.

BLOCK-LEVEL ON ERROR UNDO, THROW.

CLASS business.EntityFactory USE-WIDGET-POOL:
    
    /* Singleton instance of this factory */
    VAR PRIVATE STATIC EntityFactory objInstance.
    
    /* Singleton instances of business entities */
    VAR PRIVATE CustomerEntity objCustomerEntityInstance.
    VAR PRIVATE ItemEntity objItemEntityInstance.
    
    /* ... constructor and GetInstance unchanged ... */
    
    METHOD PUBLIC CustomerEntity GetCustomerEntity():
        /* ... unchanged ... */
    END METHOD.
    
    METHOD PUBLIC ItemEntity GetItemEntity():
        IF objItemEntityInstance = ? THEN
            objItemEntityInstance = NEW ItemEntity().
        
        RETURN objItemEntityInstance.
    END METHOD.
    
    METHOD PUBLIC VOID ResetInstances():
        IF VALID-OBJECT(objCustomerEntityInstance) THEN
            DELETE OBJECT objCustomerEntityInstance.
        
        objCustomerEntityInstance = ?.
        
        IF VALID-OBJECT(objItemEntityInstance) THEN
            DELETE OBJECT objItemEntityInstance.
        
        objItemEntityInstance = ?.
    END METHOD.
    
END CLASS.
```

### Acceptance Criteria

- [ ] USING statement added for `business.ItemEntity`
- [ ] Instance variable `objItemEntityInstance` declared
- [ ] `GetItemEntity()` method returns singleton ItemEntity instance
- [ ] `ResetInstances()` properly cleans up ItemEntity
- [ ] File compiles without errors

---

## Phase Completion Criteria

- [ ] EntityFactory.cls modified with all four changes
- [ ] Pattern matches existing CustomerEntity handling exactly
- [ ] No syntax errors in ABL code
