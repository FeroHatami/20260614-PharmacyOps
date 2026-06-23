# End2End Pharmacy Ops

Daily Pharmacy Operations Assistant for two pharmacies and one medical cannabis warehouse.

This MVP is a workflow-support layer on top of pharmacy export files. It uses CSV uploads, browser-local storage, operational calculations, approval queues, warehouse task status updates, and CSV exports.

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## What It Helps Answer

1. What is running out?
2. What is overstocked?
3. What should we buy today?
4. Which supplier is best?
5. What should the warehouse prepare today?
6. What needs owner or pharmacist approval?

## MVP Pages

- Daily Pharmacy Ops
- Upload Center
- Inventory
- Buying Plan
- Supplier Comparison
- Warehouse Picklist
- Approvals
- Exports
- Settings

## CSV Inputs

Sample templates are in `sample_data/` and can also be downloaded from the Upload Center.

- `inventory_template.csv`
- `supplier_prices_template.csv`
- `orders_template.csv`

## CSV Outputs

The Exports page generates:

- Reorder plan CSV
- Supplier RFQ CSV
- Purchase draft CSV
- Warehouse picklist CSV

## Privacy And Scope

This app must only use operational data such as SKU, product name, category, stock, batch, expiry/retest date, supplier, prices, shelf location, supplier availability, supplier documentation status, supplier reliability, and warehouse task status.

It must not use patient data, prescriptions, diagnoses, patient names, addresses, or medical advice.

## Not Included In MVP

- Full ERP
- Patient data system
- Prescription handling
- Payment system
- Automatic ordering
- Live pharmacy software integration
- Medical recommendation engine
- Supplier API automation
- Barcode scanning

## Disclaimer

Workflow support only. Final responsibility remains with qualified pharmacy staff. No patient data required.
