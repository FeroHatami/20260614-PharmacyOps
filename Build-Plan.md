# Build Plan

## Phase 1

FastAPI backend, Next.js frontend, CSV uploads, local JSON storage, sample CSVs, export CSVs.

## Phase 2

Calculate:
available_stock = current_stock - reserved_stock

Stock status:
- critical if available_stock < minimum_stock
- warning if available_stock < target_stock
- healthy if available_stock >= target_stock
- surplus_risk if available_stock > target_stock * 2
- expiry_risk if expiry_or_retest_date is within 60 days

## Phase 3

Supplier comparison by price, delivery, documentation, reliability, payment terms, and risk.

## Phase 4

Warehouse picklist:
queued → picked → packed → pharmacist_check → ready
