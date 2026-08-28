# Phase 3: Refactor ItemWin.w UI

## Overview

Refactor the ItemWin.w window to use the ItemEntity business entity instead of direct database access. This is the main transformation of the legacy fat-client code.

**Dependencies:** PHASE-2 (EntityFactory must provide GetItemEntity)  
**Estimated Effort:** Medium

---

## TASK-3.1: Add USING Statements and Dataset Include

### Description

Add the required USING statements and dataset include to the definitions section of ItemWin.w.

### File Path

`src/ItemWin.w`

### Implementation Details

**Location:** In the `_CUSTOM _DEFINITIONS C-Win` code block, after the line `CREATE WIDGET-POOL.`

**Replace this block:**
```abl
/* ***************************  Definitions  ************************** */

/* Parameters Definitions ---                                           */

/* Local Variable Definitions ---                                       */
```

**With:**
```abl
/* ***************************  Definitions  ************************** */

/* Include business entity classes */
USING business.ItemEntity FROM PROPATH.
USING business.EntityFactory FROM PROPATH.

/* Parameters Definitions ---                                           */

/* Local Variable Definitions ---                                       */

/* Include dataset definitions */
{business/ItemDataset.i}
```

### Acceptance Criteria

- [ ] USING statement for `business.ItemEntity` added
- [ ] USING statement for `business.EntityFactory` added
- [ ] Include for `{business/ItemDataset.i}` added

**Fix Applied (20260828):** USING statements must come before all compilable statements in ABL. Moved USING statements to appear immediately after file header comments and before `CREATE WIDGET-POOL` statement (previously they were after CREATE WIDGET-POOL). Affected file: `src/ItemWin.w`

---

## TASK-3.2: Remove Legacy Database Query Definitions

### Description

Remove or disable the legacy database-aware preprocessor definitions that are no longer needed.

### File Path

`src/ItemWin.w`

### Implementation Details

**Location:** In the `_UIB-PREPROCESSOR-BLOCK` section

**Find and comment out these lines:**
```abl
/* Internal Tables (found by Frame, Query & Browse Queries)             */
&Scoped-define INTERNAL-TABLES Item

/* Definitions for FRAME DEFAULT-FRAME                                  */
&Scoped-define QUERY-STRING-DEFAULT-FRAME FOR EACH Item SHARE-LOCK
&Scoped-define OPEN-QUERY-DEFAULT-FRAME OPEN QUERY DEFAULT-FRAME FOR EACH Item SHARE-LOCK.
&Scoped-define TABLES-IN-QUERY-DEFAULT-FRAME Item
&Scoped-define FIRST-TABLE-IN-QUERY-DEFAULT-FRAME Item
```

**Replace with:**
```abl
/* Internal Tables - Legacy database definitions removed for Business Entity pattern */
/* &Scoped-define INTERNAL-TABLES Item */

/* Definitions for FRAME DEFAULT-FRAME - Legacy query removed */
/* &Scoped-define QUERY-STRING-DEFAULT-FRAME FOR EACH Item SHARE-LOCK */
/* &Scoped-define OPEN-QUERY-DEFAULT-FRAME OPEN QUERY DEFAULT-FRAME FOR EACH Item SHARE-LOCK. */
/* &Scoped-define TABLES-IN-QUERY-DEFAULT-FRAME Item */
/* &Scoped-define FIRST-TABLE-IN-QUERY-DEFAULT-FRAME Item */
```

**Also locate and comment out the Query definition section:**
```abl
/* Query definitions                                                    */
&ANALYZE-SUSPEND
DEFINE QUERY DEFAULT-FRAME FOR 
      Item SCROLLING.
&ANALYZE-RESUME
```

**Replace with:**
```abl
/* Query definitions - Legacy query removed for Business Entity pattern */
/* &ANALYZE-SUSPEND
DEFINE QUERY DEFAULT-FRAME FOR 
      Item SCROLLING.
&ANALYZE-RESUME */
```

**Also locate and comment out the Query rebuild information:**
```abl
&ANALYZE-SUSPEND _QUERY-BLOCK FRAME DEFAULT-FRAME
/* Query rebuild information for FRAME DEFAULT-FRAME
     _TblList          = "sports.Item"
     _Query            is OPENED
*/  /* FRAME DEFAULT-FRAME */
&ANALYZE-RESUME
```

**Replace with:**
```abl
/* &ANALYZE-SUSPEND _QUERY-BLOCK FRAME DEFAULT-FRAME */
/* Query rebuild information removed for Business Entity pattern */
/* &ANALYZE-RESUME */
```

### Acceptance Criteria

- [ ] Legacy INTERNAL-TABLES definition commented out
- [ ] Legacy QUERY-STRING definitions commented out
- [ ] DEFINE QUERY statement commented out
- [ ] Query rebuild information block commented out

---

## TASK-3.3: Refactor "Get Item" Button Handler

### Description

Replace direct database access in BUTTON-3 (Get Item) handler with ItemEntity method calls.

### File Path

`src/ItemWin.w`

### Implementation Details

**Location:** In the `_CONTROL BUTTON-3 C-Win` code block

**Find this code:**
```abl
ON CHOOSE OF BUTTON-3 IN FRAME DEFAULT-FRAME /* Get Item */
DO:
  ASSIGN FILL-IN_ItemNum. 
  FIND FIRST Item WHERE Item.ItemNum = INTEGER(FILL-IN_ItemNum) NO-LOCK NO-ERROR.
  IF AVAILABLE Item THEN
  DO:
     FILL-IN_Price = Item.Price.
     DISPLAY FILL-IN_Price WITH FRAME {&frame-name}.
  END.
  ELSE
     MESSAGE 'Item not found' VIEW-AS ALERT-BOX.

END.
```

**Replace with:**
```abl
ON CHOOSE OF BUTTON-3 IN FRAME DEFAULT-FRAME /* Get Item */
DO:
  VAR INTEGER iItemNumber = INTEGER(FILL-IN_ItemNum:SCREEN-VALUE).
  VAR EntityFactory objFactory = EntityFactory:GetInstance().
  VAR ItemEntity objItemEntity = objFactory:GetItemEntity().
  VAR LOGICAL lItemFound = objItemEntity:GetItemByNumber(iItemNumber, OUTPUT DATASET dsItem).
  
  /* Update the UI based on results */
  IF lItemFound THEN DO:
    /* Find the item record in the temp-table */
    FIND FIRST ttItem NO-ERROR.
    IF AVAILABLE ttItem THEN DO:
      /* Set the price field and display it */
      FILL-IN_Price = ttItem.Price.
      DISPLAY FILL-IN_Price WITH FRAME {&frame-name}.
    END.
  END.
  ELSE 
    MESSAGE "Item not found" VIEW-AS ALERT-BOX.
END.
```

### Acceptance Criteria

- [ ] No direct FIND statement for Item table
- [ ] Uses EntityFactory:GetInstance() to get factory
- [ ] Uses factory:GetItemEntity() to get entity
- [ ] Uses GetItemByNumber with OUTPUT DATASET dsItem
- [ ] Reads Price from ttItem temp-table
- [ ] Error handling preserved

---

## TASK-3.4: Refactor "Save" Button Handler

### Description

Replace direct database access and inline validation in BUTTON-4 (Save) handler with ItemEntity method calls.

### File Path

`src/ItemWin.w`

### Implementation Details

**Location:** In the `_CONTROL BUTTON-4 C-Win` code block

**Find this code:**
```abl
ON CHOOSE OF BUTTON-4 IN FRAME DEFAULT-FRAME /* Save */
DO:
  VAR DECIMAL dTotal.
  FIND FIRST Item WHERE Item.ItemNum = INTEGER(FILL-IN_ItemNum) EXCLUSIVE-LOCK NO-ERROR.
  IF AVAILABLE Item THEN
  DO:
     ASSIGN FILL-IN_Price.
     IF FILL-IN_Price = 0 THEN
     DO:
         MESSAGE 'Price cannot be empty' VIEW-AS ALERT-BOX.
         RETURN NO-APPLY. 
     END.
     dTotal = Item.OnHand * FILL-IN_Price.
     IF dTotal > 6000 THEN
     DO:
         MESSAGE 'Total value onhand will be ' dTotal 
                 ', should not be larger than 6000' VIEW-AS ALERT-BOX.
         RETURN NO-APPLY.
     END.
     Item.Price = FILL-IN_Price.    
  END.
  ELSE
     MESSAGE 'Item not found' VIEW-AS ALERT-BOX.

END.
```

**Replace with:**
```abl
ON CHOOSE OF BUTTON-4 IN FRAME DEFAULT-FRAME /* Save */
DO:
  VAR INTEGER iItemNumber = INTEGER(FILL-IN_ItemNum:SCREEN-VALUE).
  VAR EntityFactory objFactory = EntityFactory:GetInstance().
  VAR ItemEntity objItemEntity = objFactory:GetItemEntity().
  VAR LOGICAL lItemFound = objItemEntity:GetItemByNumber(iItemNumber, OUTPUT DATASET dsItem).
  VAR CHARACTER cErrorMessage = "".
  VAR LOGICAL isValid = TRUE.
  
  /* Get form data */
  ASSIGN FILL-IN_Price.
  
  IF lItemFound THEN DO:
    /* Find the item record in the temp-table */
    FIND FIRST ttItem NO-ERROR.
    IF AVAILABLE ttItem THEN DO:
      /* Enable change tracking */
      TEMP-TABLE ttItem:TRACKING-CHANGES = TRUE.
      
      /* Update the price */
      ttItem.Price = FILL-IN_Price.
      
      /* Validate the data */
      isValid = objItemEntity:ValidateItem(DATASET dsItem BY-REFERENCE, OUTPUT cErrorMessage).
      
      IF isValid THEN DO:
        /* Save changes if the data is valid */
        objItemEntity:UpdateItem(DATASET dsItem BY-REFERENCE).
      END.
      ELSE
        MESSAGE cErrorMessage VIEW-AS ALERT-BOX.
    END.
  END.
  ELSE
    MESSAGE "Item not found" VIEW-AS ALERT-BOX.
END.
```

### Acceptance Criteria

- [ ] No direct FIND statement for Item table
- [ ] No inline validation logic (delegated to ValidateItem)
- [ ] Uses EntityFactory:GetInstance() to get factory
- [ ] Uses factory:GetItemEntity() to get entity  
- [ ] Uses GetItemByNumber with OUTPUT DATASET dsItem
- [ ] Enables TRACKING-CHANGES before modifying ttItem
- [ ] Calls ValidateItem with DATASET BY-REFERENCE
- [ ] Calls UpdateItem with DATASET BY-REFERENCE on validation success
- [ ] Displays validation error message from entity

---

## TASK-3.5: Update enable_UI Procedure (Optional Cleanup)

### Description

Remove the legacy query opening from enable_UI if it references the removed query.

### File Path

`src/ItemWin.w`

### Implementation Details

**Location:** In the `enable_UI` procedure

**Find this line (if present):**
```abl
  {&OPEN-QUERY-DEFAULT-FRAME}
  GET FIRST DEFAULT-FRAME.
```

**Replace with:**
```abl
  /* Legacy query removed - Business Entity pattern used instead */
```

### Acceptance Criteria

- [ ] Legacy query open statement removed or commented
- [ ] No runtime errors from missing query

---

## Phase Completion Criteria

- [ ] All USING statements and includes added
- [ ] Legacy database definitions commented out
- [ ] Both button handlers refactored to use ItemEntity
- [ ] No direct database access remains in UI code
- [ ] All validation delegated to ItemEntity.ValidateItem()
