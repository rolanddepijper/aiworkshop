# Phase 1: Create Item Business Entity Infrastructure

## Overview

Create the foundational components for the Item business entity: the dataset definition include file and the business entity class.

**Dependencies:** None  
**Estimated Effort:** Medium

---

## TASK-1.1: Create ItemDataset.i Include File

### Description

Create the temp-table and dataset definition for the Item entity at `src/business/ItemDataset.i`.

### File Path

`src/business/ItemDataset.i`

### Implementation Details

Create the file with the following exact content:

```abl
/*------------------------------------------------------------------------
  File        : ItemDataset.i
  Purpose     : Dataset definition for Item entity
  Syntax      : 
  Description : 
  Author(s)   : 
  Created     : 
  Notes       : 
----------------------------------------------------------------------*/

/* Define temp-table for Item with BEFORE-TABLE for change tracking */
DEFINE TEMP-TABLE ttItem BEFORE-TABLE bttItem
    FIELD ItemNum AS INTEGER INITIAL "0" LABEL "Item Num"
    FIELD ItemName AS CHARACTER LABEL "Item Name"
    FIELD Price AS DECIMAL FORMAT "->,>>>,>>9.99" INITIAL "0" LABEL "Price"
    FIELD OnHand AS INTEGER INITIAL "0" LABEL "On Hand"
    FIELD Allocated AS INTEGER INITIAL "0" LABEL "Allocated"
    FIELD ReOrder AS INTEGER INITIAL "0" LABEL "Reorder Point"
    FIELD CatDescription AS CHARACTER LABEL "Category"
    INDEX ItemNum IS PRIMARY UNIQUE ItemNum ASCENDING.

/* Define dataset for Item */
DEFINE DATASET dsItem FOR ttItem.
```

### Acceptance Criteria

- [ ] File exists at `src/business/ItemDataset.i`
- [ ] Temp-table `ttItem` defined with BEFORE-TABLE `bttItem`
- [ ] All fields match Item table schema (ItemNum, ItemName, Price, OnHand, Allocated, ReOrder, CatDescription)
- [ ] Primary index on ItemNum defined as UNIQUE
- [ ] Dataset `dsItem` defined containing `ttItem`

---

## TASK-1.2: Create ItemEntity.cls Business Entity Class

### Description

Create the business entity class for Item at `src/business/ItemEntity.cls` following the pattern established by CustomerEntity.cls.

### File Path

`src/business/ItemEntity.cls`

### Implementation Details

Create the file with the following exact content:

```abl
/*------------------------------------------------------------------------
  File        : ItemEntity
  Purpose     : Business Entity for Item data access
  Syntax      : 
  Description : 
  Author(s)   : 
  Created     : 
  Notes       : 
----------------------------------------------------------------------*/

USING Progress.Lang.*.
USING OpenEdge.BusinessLogic.BusinessEntity.

BLOCK-LEVEL ON ERROR UNDO, THROW.

CLASS business.ItemEntity INHERITS BusinessEntity USE-WIDGET-POOL:
    
    /* Include dataset definition */
    {business/ItemDataset.i}
    
    /* Define data sources */
    DEFINE DATA-SOURCE srcItem FOR Item.
    
    /*------------------------------------------------------------------------------
     Purpose: Constructor for ItemEntity
     Notes:
    ------------------------------------------------------------------------------*/
    CONSTRUCTOR PUBLIC ItemEntity():
        SUPER(DATASET dsItem:HANDLE).

        VAR HANDLE[1] hDataSourceArray = DATA-SOURCE srcItem:HANDLE.
        VAR CHARACTER[1] cSkipListArray = [""].
        
        /* Data Source for each table in dataset */
        THIS-OBJECT:ProDataSource = hDataSourceArray.
        /* Skip-list entry for each table in dataset */
        THIS-OBJECT:SkipList = cSkipListArray.
    END CONSTRUCTOR.
    
    /*------------------------------------------------------------------------------
     Purpose: Get item by item number
     Notes:
    ------------------------------------------------------------------------------*/
    METHOD PUBLIC LOGICAL GetItemByNumber(INPUT ipiItemNum AS INTEGER,
                                          OUTPUT DATASET dsItem):
        VAR CHARACTER cFilter.
        VAR LOGICAL lFound = FALSE.
        
        /* Build filter for item number */
        cFilter = "WHERE Item.ItemNum = " + STRING(ipiItemNum).
        
        /* Read data using filter */
        THIS-OBJECT:ReadData(cFilter).

        /* Check if item was found */
        lFound = CAN-FIND(FIRST ttItem).
        
        RETURN lFound.
    END METHOD.
    
    /*------------------------------------------------------------------------------
     Purpose: Update item data
     Notes:
    ------------------------------------------------------------------------------*/
    METHOD PUBLIC VOID UpdateItem(INPUT-OUTPUT DATASET dsItem):
        /* Update data in database */
        THIS-OBJECT:UpdateData(DATASET dsItem BY-REFERENCE).
    END METHOD.
    
    /*------------------------------------------------------------------------------
     Purpose: Validate item data
     Notes: Implements validation rules:
            VAL-001: Price cannot be zero
            VAL-002: Total onhand value (OnHand * Price) cannot exceed 6000
    ------------------------------------------------------------------------------*/
    METHOD PUBLIC LOGICAL ValidateItem(INPUT-OUTPUT DATASET dsItem,
                                       OUTPUT errorMessage AS CHARACTER):
        VAR LOGICAL isValid = TRUE.
        VAR DECIMAL dTotal = 0.
        
        /* Find the first item in the dataset */
        FIND FIRST ttItem NO-ERROR.
        IF AVAILABLE ttItem THEN DO:
            /* VAL-001: Price cannot be zero */
            IF ttItem.Price = 0 THEN DO:
                isValid = FALSE.
                errorMessage = "Price cannot be empty".
                RETURN isValid.
            END.
            
            /* VAL-002: Total onhand value validation */
            dTotal = ttItem.OnHand * ttItem.Price.
            IF dTotal > 6000 THEN DO:
                isValid = FALSE.
                errorMessage = "Total value onhand will be " + STRING(dTotal) 
                             + ", should not be larger than 6000".
                RETURN isValid.
            END.
        END.
        
        RETURN isValid.
    END METHOD.

END CLASS.
```

### Acceptance Criteria

- [ ] File exists at `src/business/ItemEntity.cls`
- [ ] Class inherits from `OpenEdge.BusinessLogic.BusinessEntity`
- [ ] Includes `{business/ItemDataset.i}`
- [ ] Data source `srcItem` defined for Item table
- [ ] Constructor passes dataset handle to SUPER and sets ProDataSource/SkipList
- [ ] `GetItemByNumber()` method implemented with `OUTPUT DATASET dsItem` parameter
- [ ] `UpdateItem()` method implemented with `INPUT-OUTPUT DATASET dsItem` parameter
- [ ] `ValidateItem()` method implements both validation rules (price != 0, total <= 6000)

---

## Phase Completion Criteria

- [ ] Both files created in `src/business/` directory
- [ ] Files follow exact patterns from CustomerEntity.cls and CustomerDataset.i
- [ ] No syntax errors in ABL code
