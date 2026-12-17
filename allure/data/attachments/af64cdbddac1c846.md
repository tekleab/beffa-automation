# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: cross-module/api-contract-schema.spec.ts >> API Contract & Runtime Schema Validation @cross-module @smoke >> Vendor API response matches strict schema contract
- Location: tests/cross-module/api-contract-schema.spec.ts:78:7

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: true
Received: false
```

# Test source

```ts
  1   | import { isolatedTest as test, expect } from "../../lib/fixtures/isolated-fixtures";
  2   | import {
  3   |   InvoiceSchema,
  4   |   BillSchema,
  5   |   CustomerSchema,
  6   |   VendorSchema,
  7   |   AccountSchema,
  8   |   WarehouseSchema,
  9   |   LocationSchema,
  10  |   EmployeeSchema
  11  | } from "../../lib/schemas";
  12  | 
  13  | test.describe('API Contract & Runtime Schema Validation @cross-module @smoke', () => {
  14  |   test.setTimeout(60000);
  15  | 
  16  |   test("Sales Invoice API response matches strict schema contract", async ({ app, salesContext, validateSchema }) => {
  17  |     const inv = await app.api.sales.createStandaloneInvoiceAPI({
  18  |       customerId: salesContext.customerId,
  19  |       itemId: salesContext.itemId,
  20  |       quantity: 1,
  21  |       unitPrice: 500,
  22  |       locationId: salesContext.locationId,
  23  |       warehouseId: salesContext.warehouseId
  24  |     });
  25  | 
  26  |     expect(inv.success).toBe(true);
  27  |     expect(inv.id).toBeDefined();
  28  | 
  29  |     const rawInvoice = await app.api.sales.getInvoiceAPI(inv.id);
  30  |     const validation = validateSchema(rawInvoice, InvoiceSchema, {
  31  |       endpoint: `/api/invoices/${inv.id}`,
  32  |       label: "Single Invoice GET Contract"
  33  |     });
  34  | 
  35  |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  36  |     console.log(`[PASS] Invoice ${inv.ref} strictly matches Zod runtime contract`);
  37  |   });
  38  | 
  39  |   test("Purchase Bill API response matches strict schema contract", async ({ app, purchaseContext, validateSchema }) => {
  40  |     const bill = await app.api.purchase.createBillAPI({
  41  |       vendorId: purchaseContext.vendorId,
  42  |       itemId: purchaseContext.itemId,
  43  |       quantity: 2,
  44  |       unitPrice: 100,
  45  | 
  46  |     });
  47  | 
  48  |     expect(bill.success).toBe(true);
  49  |     expect(bill.id).toBeDefined();
  50  | 
  51  |     const rawBill = await app.api.purchase.getBillAPI(bill.id);
  52  |     const validation = validateSchema(rawBill, BillSchema, {
  53  |       endpoint: `/api/bills/${bill.id}`,
  54  |       label: "Single Bill GET Contract"
  55  |     });
  56  | 
  57  |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  58  |     console.log(`[PASS] Bill ${bill.ref} strictly matches Zod runtime contract`);
  59  |   });
  60  | 
  61  |   test("Customer API response matches strict schema contract", async ({ app, validateSchema }) => {
  62  |     const { apiBase, headers, qs } = await app.buildApiContext();
  63  |     const resp = await app.page.request.get(`${apiBase}/customers?page=1&pageSize=5&${qs}`, { headers });
  64  |     expect(resp.ok()).toBe(true);
  65  |     const body = await resp.json();
  66  |     const items = body.items || body.data || (Array.isArray(body) ? body : []);
  67  |     expect(items.length).toBeGreaterThan(0);
  68  | 
  69  |     const first = items[0];
  70  |     const validation = validateSchema(first, CustomerSchema, {
  71  |       endpoint: "/api/customers",
  72  |       label: "Customer DTO Contract"
  73  |     });
  74  |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  75  |     console.log(`[PASS] Customer (${first.id}) matches CustomerSchema contract`);
  76  |   });
  77  | 
  78  |   test("Vendor API response matches strict schema contract", async ({ app, validateSchema }) => {
  79  |     const { apiBase, headers, qs } = await app.buildApiContext();
  80  |     const resp = await app.page.request.get(`${apiBase}/vendors?page=1&pageSize=5&${qs}`, { headers });
> 81  |     expect(resp.ok()).toBe(true);
      |                       ^ Error: expect(received).toBe(expected) // Object.is equality
  82  |     const body = await resp.json();
  83  |     const items = body.items || body.data || (Array.isArray(body) ? body : []);
  84  |     expect(items.length).toBeGreaterThan(0);
  85  | 
  86  |     const first = items[0];
  87  |     const validation = validateSchema(first, VendorSchema, {
  88  |       endpoint: "/api/vendors",
  89  |       label: "Vendor DTO Contract"
  90  |     });
  91  |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  92  |     console.log(`[PASS] Vendor (${first.id}) matches VendorSchema contract`);
  93  |   });
  94  | 
  95  |   test("Account & General Ledger API response matches strict schema contract", async ({ app, validateSchema }) => {
  96  |     const { apiBase, headers, qs } = await app.buildApiContext();
  97  |     const resp = await app.page.request.get(`${apiBase}/accounts?page=1&pageSize=5&${qs}`, { headers });
  98  |     expect(resp.ok()).toBe(true);
  99  |     const body = await resp.json();
  100 |     const items = body.items || body.data || (Array.isArray(body) ? body : []);
  101 |     expect(items.length).toBeGreaterThan(0);
  102 | 
  103 |     const first = items[0];
  104 |     const validation = validateSchema(first, AccountSchema, {
  105 |       endpoint: "/api/accounts",
  106 |       label: "Account DTO Contract"
  107 |     });
  108 |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  109 |     console.log(`[PASS] Account (${first.name}) matches AccountSchema contract`);
  110 |   });
  111 | 
  112 |   test("Warehouse & Location API response matches strict schema contract", async ({ app, validateSchema }) => {
  113 |     const { apiBase, headers, qs } = await app.buildApiContext();
  114 |     const whResp = await app.page.request.get(`${apiBase}/warehouses?page=1&pageSize=5&${qs}`, { headers });
  115 |     expect(whResp.ok()).toBe(true);
  116 |     const whBody = await whResp.json();
  117 |     const warehouses = whBody.items || whBody.data || (Array.isArray(whBody) ? whBody : []);
  118 |     expect(warehouses.length).toBeGreaterThan(0);
  119 | 
  120 |     const firstWh = warehouses[0];
  121 |     const whValidation = validateSchema(firstWh, WarehouseSchema, {
  122 |       endpoint: "/api/warehouses",
  123 |       label: "Warehouse DTO Contract"
  124 |     });
  125 |     expect(whValidation.success, `Schema violation: ${whValidation.errors?.join("; ")}`).toBe(true);
  126 | 
  127 |     const locResp = await app.page.request.get(`${apiBase}/locations?page=1&pageSize=5&${qs}`, { headers });
  128 |     expect(locResp.ok()).toBe(true);
  129 |     const locBody = await locResp.json();
  130 |     const locations = locBody.items || locBody.data || (Array.isArray(locBody) ? locBody : []);
  131 |     expect(locations.length).toBeGreaterThan(0);
  132 | 
  133 |     const firstLoc = locations[0];
  134 |     const locValidation = validateSchema(firstLoc, LocationSchema, {
  135 |       endpoint: "/api/locations",
  136 |       label: "Location DTO Contract"
  137 |     });
  138 |     expect(locValidation.success, `Schema violation: ${locValidation.errors?.join("; ")}`).toBe(true);
  139 |     console.log(`[PASS] Warehouse & Location match schema contracts`);
  140 |   });
  141 | 
  142 |   test("Employee API response matches strict schema contract", async ({ app, validateSchema }) => {
  143 |     const { apiBase, headers, qs } = await app.buildApiContext();
  144 |     const resp = await app.page.request.get(`${apiBase}/employees?page=1&pageSize=5&${qs}`, { headers });
  145 |     expect(resp.ok()).toBe(true);
  146 |     const body = await resp.json();
  147 |     const items = body.items || body.data || (Array.isArray(body) ? body : []);
  148 |     expect(items.length).toBeGreaterThan(0);
  149 | 
  150 |     const first = items[0];
  151 |     const validation = validateSchema(first, EmployeeSchema, {
  152 |       endpoint: "/api/employees",
  153 |       label: "Employee DTO Contract"
  154 |     });
  155 |     expect(validation.success, `Schema violation: ${validation.errors?.join("; ")}`).toBe(true);
  156 |     console.log(`[PASS] Employee (${first.id}) matches EmployeeSchema contract`);
  157 |   });
  158 | });
  159 | 
  160 | 
```