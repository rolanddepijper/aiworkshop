# Research Notes: ItemWin Refactoring

## REQ-001: Understand Item Table Schema

### Investigation

The legacy `ItemWin.w` code reveals the following Item table fields in use:

| Field | Type | Usage in Legacy Code |
|-------|------|---------------------|
| `ItemNum` | INTEGER | Primary key for lookup |
| `Price` | DECIMAL | User-editable field |
| `OnHand` | DECIMAL/INTEGER | Used in validation calculation |

### Database Schema Analysis

From `ItemWin.w` query definition:
```abl
&Scoped-define INTERNAL-TABLES Item
&Scoped-define TABLES-IN-QUERY-DEFAULT-FRAME Item
```

Fields used in FIND statements:
- `Item.ItemNum` - INTEGER (primary key)
- `Item.Price` - DECIMAL 
- `Item.OnHand` - Used in calculation: `Item.OnHand * FILL-IN_Price`

### Recommendation

The ItemDataset.i should include at minimum:
- `ItemNum` (INTEGER) - Primary key
- `Price` (DECIMAL)
- `OnHand` (DECIMAL or INTEGER)

For completeness and future extensibility, also include common Item fields:
- `ItemName` (CHARACTER)
- `Allocated` (INTEGER) 
- `ReOrder` (INTEGER)
- `CatDescription` (CHARACTER)

---

## REQ-002: Business Validation Rules

### Current Validation Logic in ItemWin.w

**BUTTON-4 (Save) Handler - Lines 163-183:**

```abl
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
```

### Extracted Validation Rules

| Rule ID | Description | Condition | Error Message |
|---------|-------------|-----------|---------------|
| VAL-001 | Price required | Price = 0 | "Price cannot be empty" |
| VAL-002 | Max total value | OnHand * Price > 6000 | "Total value onhand will be [X], should not be larger than 6000" |

### Design Decision

**Decision**: Move all validation to `ItemEntity.ValidateItem()` method

**Rationale**:
1. Follows established CustomerEntity pattern
2. Centralizes business rules for reuse
3. Makes validation testable independently
4. Keeps UI layer thin

**Implementation**:
```abl
METHOD PUBLIC LOGICAL ValidateItem(INPUT-OUTPUT DATASET dsItem,
                                   OUTPUT errorMessage AS CHARACTER):
    VAR LOGICAL isValid = TRUE.
    VAR DECIMAL dTotal = 0.
    
    FIND FIRST ttItem NO-ERROR.
    IF AVAILABLE ttItem THEN DO:
        /* VAL-001: Price required */
        IF ttItem.Price = 0 THEN DO:
            isValid = FALSE.
            errorMessage = "Price cannot be empty".
            RETURN isValid.
        END.
        
        /* VAL-002: Max total value */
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
```

---

## REQ-003: Pattern Alignment with CustomerEntity

### Comparison: CustomerEntity vs ItemEntity

| Aspect | CustomerEntity | ItemEntity (Planned) |
|--------|---------------|---------------------|
| Base Class | BusinessEntity | BusinessEntity |
| Dataset Include | CustomerDataset.i | ItemDataset.i |
| Data Source | srcCustomer FOR Customer | srcItem FOR Item |
| Primary Get | GetCustomerByNumber() | GetItemByNumber() |
| Validation | ValidateCustomer() | ValidateItem() |
| CRUD Methods | Create/Update/Delete | Update only (per requirements) |

### Key Implementation Details

**Constructor Pattern** (from CustomerEntity.cls):
```abl
CONSTRUCTOR PUBLIC ItemEntity():
    SUPER(DATASET dsItem:HANDLE).

    VAR HANDLE[1] hDataSourceArray = DATA-SOURCE srcItem:HANDLE.
    VAR CHARACTER[1] cSkipListArray = [""].
    
    THIS-OBJECT:ProDataSource = hDataSourceArray.
    THIS-OBJECT:SkipList = cSkipListArray.
END CONSTRUCTOR.
```

**Dataset Parameter Pattern**:
- READ operations: `OUTPUT DATASET dsItem` (NOT BY-REFERENCE)
- WRITE operations: `INPUT-OUTPUT DATASET dsItem BY-REFERENCE`

---

## REQ-004: EntityFactory Update Pattern

### Current Factory Structure

```abl
CLASS business.EntityFactory USE-WIDGET-POOL:
    VAR PRIVATE STATIC EntityFactory objInstance.
    VAR PRIVATE CustomerEntity objCustomerEntityInstance.
    
    METHOD PUBLIC CustomerEntity GetCustomerEntity():
        IF objCustomerEntityInstance = ? THEN
            objCustomerEntityInstance = NEW CustomerEntity().
        RETURN objCustomerEntityInstance.
    END METHOD.
END CLASS.
```

### Required Changes

1. Add USING statement: `USING business.ItemEntity.`
2. Add instance variable: `VAR PRIVATE ItemEntity objItemEntityInstance.`
3. Add getter method: `GetItemEntity()`
4. Update `ResetInstances()` to clean up ItemEntity

---

## REQ-005: UI Refactoring Approach

### Get Item Button Refactoring

**Before:**
```abl
FIND FIRST Item WHERE Item.ItemNum = INTEGER(FILL-IN_ItemNum) NO-LOCK NO-ERROR.
IF AVAILABLE Item THEN
    FILL-IN_Price = Item.Price.
```

**After:**
```abl
VAR EntityFactory objFactory = EntityFactory:GetInstance().
VAR ItemEntity objItemEntity = objFactory:GetItemEntity().
VAR LOGICAL lFound = objItemEntity:GetItemByNumber(
    INTEGER(FILL-IN_ItemNum), OUTPUT DATASET dsItem).

IF lFound THEN DO:
    FIND FIRST ttItem.
    FILL-IN_Price = ttItem.Price.
END.
```

### Save Button Refactoring

**Before:**
```abl
FIND FIRST Item WHERE Item.ItemNum = ... EXCLUSIVE-LOCK NO-ERROR.
IF AVAILABLE Item THEN
    /* inline validation */
    Item.Price = FILL-IN_Price.
```

**After:**
```abl
/* Fetch current data */
lFound = objItemEntity:GetItemByNumber(iItemNum, OUTPUT DATASET dsItem).
IF lFound THEN DO:
    FIND FIRST ttItem.
    TEMP-TABLE ttItem:TRACKING-CHANGES = TRUE.
    ttItem.Price = FILL-IN_Price.
    
    /* Validate */
    isValid = objItemEntity:ValidateItem(
        INPUT-OUTPUT DATASET dsItem BY-REFERENCE, OUTPUT cErrorMessage).
    
    IF isValid THEN
        objItemEntity:UpdateItem(INPUT-OUTPUT DATASET dsItem BY-REFERENCE).
    ELSE
        MESSAGE cErrorMessage VIEW-AS ALERT-BOX.
END.
```

---

## Assumptions

1. **ASM-001**: The Item table exists in the `sports` database (confirmed from QUERY definition)
2. **ASM-002**: Only `Price` field is user-editable; `ItemNum` is read-only lookup key
3. **ASM-003**: Create/Delete operations not required (only Get and Update per UI)
4. **ASM-004**: The OnHand field type is compatible with DECIMAL for multiplication
5. **ASM-005**: No concurrent editing concerns - standard optimistic locking acceptable

---

## Open Questions (Resolved)

| Question | Resolution |
|----------|------------|
| What fields are in Item table? | Inferred from legacy code: ItemNum, Price, OnHand minimum |
| Should validation be in UI or Entity? | Entity - per business-entity-pattern.md |
| Need Create/Delete for Item? | No - legacy UI only has Get/Save |
