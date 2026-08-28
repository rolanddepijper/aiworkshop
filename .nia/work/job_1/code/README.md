# Issue #1: Refactor ItemWin - Implementation Plan

## Overview

This plan refactors `src/ItemWin.w` from legacy fat-client code to the Business Entity pattern documented in `doc/business-entity-pattern.md`. The refactoring separates UI logic from data access, centralizes business validation, and improves maintainability.

## Current State Analysis

**Legacy ItemWin.w Issues:**
- Direct database access via `FIND FIRST Item` in UI triggers
- Business validation logic embedded in button handlers (price != 0, total value <= 6000)
- Tight coupling between UI and database schema
- No reusable data access layer

## Target Architecture

```mermaid
flowchart TB
    subgraph UI["UI Layer"]
        ItemWin["ItemWin.w"]
    end
    
    subgraph Business["Business Layer"]
        Factory["EntityFactory"]
        ItemEntity["ItemEntity.cls"]
        Dataset["ItemDataset.i"]
    end
    
    subgraph Data["Data Layer"]
        DB[(Item Table)]
    end
    
    ItemWin --> Factory
    Factory --> ItemEntity
    ItemEntity --> Dataset
    ItemEntity --> DB
    
    classDef new stroke:#22c55e,stroke-width:3px
    classDef modified stroke:#f59e0b,stroke-width:3px
    
    class ItemEntity,Dataset new
    class Factory,ItemWin modified

    %% Legend
    subgraph Legend
        N[New Component]:::new
        M[Modified Component]:::modified
    end
```

## Implementation Strategy

The refactoring follows a 4-phase approach:

| Phase | Focus | Description |
|-------|-------|-------------|
| 1 | Infrastructure | Create ItemDataset.i and ItemEntity.cls |
| 2 | Factory Integration | Update EntityFactory.cls to provide ItemEntity |
| 3 | UI Refactoring | Refactor ItemWin.w to use business entity |
| 4 | Validation & PR | Test and create pull request |

## Files Modified/Created

| File | Action | Purpose |
|------|--------|---------|
| `src/business/ItemDataset.i` | CREATE | Temp-table definition for Item |
| `src/business/ItemEntity.cls` | CREATE | Business entity with CRUD + validation |
| `src/business/EntityFactory.cls` | MODIFY | Add GetItemEntity() method |
| `src/ItemWin.w` | MODIFY | Refactor to use ItemEntity |

## Key Decisions

1. **Dataset design**: Mirror Item table fields including `ItemNum`, `ItemName`, `Price`, `OnHand`, `Allocated`, `ReOrder`
2. **Validation location**: Move price and total value validation from UI to `ItemEntity.ValidateItem()` method
3. **Pattern alignment**: Follow existing CustomerEntity pattern exactly for consistency

## Success Criteria

- [ ] ItemWin.w contains no direct database access
- [ ] All business validation is in ItemEntity.cls
- [ ] EntityFactory provides ItemEntity singleton
- [ ] Get Item and Save functionality works correctly
- [ ] Pull request created for review
