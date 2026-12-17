# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: sales/customer.spec.ts >> Customer Lifecycle — Validation & CRUD @sales @smoke >> Guardrail: System rejects customer creation with invalid TIN (< 10 digits)
- Location: tests/sales/customer.spec.ts:29:9

# Error details

```
TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
Call log:
  - waiting for locator('#customer_name-input-id') to be visible

```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - generic [ref=f1e4]:
    - complementary [ref=f1e5]:
      - img "BEFA" [ref=f1e8]
      - generic [ref=f1e10]:
        - heading "Welcome to, befa" [level=2] [ref=f1e11]
        - paragraph [ref=f1e12]: Empower Your Finances, Simplify Your Success
        - paragraph [ref=f1e13]: From meticulous bookkeeping to seamless inventory control, we've got your back.
    - main [ref=f1e14]:
      - button "Change Language" [ref=f1e17] [cursor=pointer]:
        - generic [ref=f1e21]: English
      - generic [ref=f1e25]:
        - generic [ref=f1e26]:
          - heading "Login To Your Account" [level=1] [ref=f1e27]
          - paragraph [ref=f1e28]:
            - text: Not a member?
            - link "Register" [ref=f1e29] [cursor=pointer]:
              - /url: /users/register?next=%2Freceivables%2Fcustomers%2Fnew
        - generic [ref=f1e30]:
          - generic [ref=f1e31]:
            - generic [ref=f1e33]:
              - generic [ref=f1e34]: Email
              - generic [aria-hidden] [ref=f1e35]: "*"
            - textbox "Email" [ref=f1e37]:
              - /placeholder: Enter your email
          - generic [ref=f1e38]:
            - generic [ref=f1e39]:
              - generic [ref=f1e40]:
                - generic [ref=f1e41]: Password
                - generic [aria-hidden] [ref=f1e42]: "*"
              - link "Forgot Password?" [ref=f1e43] [cursor=pointer]:
                - /url: /users/forget-password?next=%2Freceivables%2Fcustomers%2Fnew
            - generic [ref=f1e44]:
              - textbox "Password" [ref=f1e45]:
                - /placeholder: Enter your password
              - button "Show password" [ref=f1e46] [cursor=pointer]
          - button "Login" [ref=f1e50] [cursor=pointer]
  - generic:
    - region "Notifications-top"
    - region "Notifications-top-left"
    - region "Notifications-top-right"
    - region "Notifications-bottom-left"
    - region "Notifications-bottom"
    - region "Notifications-bottom-right"
```

# Test source

```ts
  1   | import { test, expect } from '@playwright/test';
  2   | import { AppManager } from '../../pages/AppManager';
  3   | import * as fs from 'fs';
  4   | import * as path from 'path';
  5   | 
  6   | /**
  7   |  * =============================================================================
  8   |  * MODULE: Customer Management - CRUD & Validation Suite
  9   |  * ARCHITECTURAL SCOPE & COVERAGE:
  10  |  * 1. Form Validation: Rejection of invalid TIN (< 10 digits)
  11  |  * 2. Form Validation: Duplicate customer name guardrail ("Customer name already in use")
  12  |  * 3. Form Validation: Disabled submit button on empty/invalid mandatory fields
  13  |  * 4. Customer Lifecycle: End-to-end Create -> Edit -> Delete
  14  |  * 5. Customer Roster: List rendering and search query filtering
  15  |  * =============================================================================
  16  |  */
  17  | 
  18  | const addressData: Array<{ region: string; zones: Array<{ name: string; woredas: string[] }> }> = JSON.parse(
  19  |     fs.readFileSync(path.join(__dirname, '../../data/address_locations.json'), 'utf8')
  20  | );
  21  | 
  22  | test.describe('Customer Lifecycle — Validation & CRUD @sales @smoke', () => {
  23  |     test.setTimeout(180000);
  24  | 
  25  |     const region = addressData[0];
  26  |     const zone = region.zones[0];
  27  |     const woreda = zone.woredas[0];
  28  | 
  29  |     test('Guardrail: System rejects customer creation with invalid TIN (< 10 digits)', async ({ page }) => {
  30  |         const app = new AppManager(page);
  31  | 
  32  |         console.log('[STEP] Navigating to customer creation form');
  33  |         await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  34  |         if (page.url().includes('/users/login')) {
  35  |             await app.login(process.env.BEFFA_USER, process.env.BEFFA_PASS);
  36  |             await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  37  |         }
> 38  |         await app.customerNameInput.waitFor({ state: 'visible', timeout: 60000 });
      |                                     ^ TimeoutError: locator.waitFor: Timeout 60000ms exceeded.
  39  | 
  40  |         // Dynamic unique customer name prevents "Customer name already in use" collision
  41  |         const uniqueValidationName = `Val-TIN-${Date.now()}`;
  42  |         const uniqueValidationPhone = `09${Math.floor(10000000 + Math.random() * 90000000)}`;
  43  | 
  44  |         await app.customerNameInput.fill(uniqueValidationName);
  45  |         await app.customerTypeSelect.selectOption('individual');
  46  |         await app.customerTinInput.fill('123'); // Invalid TIN: only 3 digits (10 digits required)
  47  |         await app.customerPhoneInput.fill(uniqueValidationPhone);
  48  |         await app.fillEthiopianAddress(region.region, zone.name, woreda);
  49  | 
  50  |         console.log('[STEP] Submitting customer form with invalid TIN');
  51  |         await app.createCustomerBtn.click();
  52  | 
  53  |         // Server returns 422 with "Tax ID Number must be a 10 digit TIN number." mapped to the form error message
  54  |         await expect(page.getByText(/10 digit|must be 10|Tax ID Number must be a 10 digit/i).first()).toBeVisible({ timeout: 20000 });
  55  |         console.log('[PASS] Invalid TIN (< 10 digits) correctly blocked with validation message');
  56  | 
  57  |         // Verify URL remains on customer creation (no unintended navigation or record creation)
  58  |         expect(page.url()).not.toContain('/detail');
  59  |     });
  60  | 
  61  |     test('Guardrail: System rejects duplicate customer name with inline error', async ({ page }) => {
  62  |         const app = new AppManager(page);
  63  | 
  64  |         // 1. Create a known customer via API to guarantee an existing name
  65  |         const existingName = `Existing-Cust-${Date.now()}`;
  66  |         const existingPhone = `09${Math.floor(10000000 + Math.random() * 90000000)}`;
  67  |         const validTin = Math.floor(1000000000 + Math.random() * 9000000000).toString();
  68  | 
  69  |         const token = await app._getAuthToken();
  70  |         const qs = 'year=2019&period=yearly&calendar=ec&month=6';
  71  |         const headers = {
  72  |             'Authorization': `Bearer ${token}`,
  73  |             'x-company': process.env.BEFFA_COMPANY || 'ABC Trading',
  74  |             'Content-Type': 'application/json'
  75  |         };
  76  | 
  77  |         const createResp = await page.request.post(`${app.apiBase}/customers?${qs}`, {
  78  |             headers,
  79  |             data: {
  80  |                 name: existingName,
  81  |                 type: 'individual',
  82  |                 tax_id_number: validTin,
  83  |                 phone: { p1: existingPhone },
  84  |                 address: { region: region.region, zone: zone.name, woreda }
  85  |             }
  86  |         });
  87  |         expect(createResp.status(), 'Prerequisite customer creation must succeed').toBe(201);
  88  |         console.log(`[SETUP] Seeded existing customer "${existingName}" for duplicate collision check`);
  89  | 
  90  |         // 2. Navigate to UI and attempt to use the exact same name
  91  |         await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  92  |         if (page.url().includes('/users/login')) {
  93  |             await app.login(process.env.BEFFA_USER, process.env.BEFFA_PASS);
  94  |             await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  95  |         }
  96  |         await app.customerNameInput.waitFor({ state: 'visible', timeout: 60000 });
  97  | 
  98  |         await app.customerNameInput.fill(existingName);
  99  |         await app.customerNameInput.blur();
  100 | 
  101 |         // 3. Assert the inline duplicate name error appears
  102 |         const duplicateError = page.getByText(/Customer name already in use/i).first();
  103 |         await expect(duplicateError).toBeVisible({ timeout: 15000 });
  104 |         console.log('[PASS] Duplicate customer name correctly flagged: "Customer name already in use"');
  105 | 
  106 |         // 4. Verify Create Customer button remains disabled when validation fails
  107 |         await expect(app.createCustomerBtn).toBeDisabled({ timeout: 5000 });
  108 |         console.log('[PASS] Create Customer submit button is strictly disabled');
  109 |     });
  110 | 
  111 |     test('Guardrail: Form blocks submission when required fields are missing', async ({ page }) => {
  112 |         const app = new AppManager(page);
  113 | 
  114 |         console.log('[STEP] Navigating to customer creation form');
  115 |         await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  116 |         if (page.url().includes('/users/login')) {
  117 |             await app.login(process.env.BEFFA_USER, process.env.BEFFA_PASS);
  118 |             await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
  119 |         }
  120 |         await app.customerNameInput.waitFor({ state: 'visible', timeout: 60000 });
  121 | 
  122 |         // With form fields empty, verify Create Customer submit button is disabled per ERP business rule
  123 |         await expect(app.createCustomerBtn).toBeDisabled({ timeout: 10000 });
  124 |         console.log('[PASS] Create Customer button is strictly disabled on empty form');
  125 |         expect(page.url()).not.toContain('/detail');
  126 |     });
  127 | 
  128 |     test('Customer Lifecycle: Create customer, edit profile, and remove', async ({ page }) => {
  129 |         const app = new AppManager(page);
  130 | 
  131 |         const fixedTIN = Math.floor(1000000000 + Math.random() * 9000000000).toString();
  132 |         const customerName = `Kebede-${Date.now()}`;
  133 |         const updatedName = `${customerName}-Updated`;
  134 |         const uniquePhone = `09${Math.floor(10000000 + Math.random() * 90000000)}`;
  135 | 
  136 |         // ── Phase 1: Create Customer ──────────────────────────────────────────
  137 |         console.log(`[STEP 1] Creating customer "${customerName}"`);
  138 |         await page.goto('/receivables/customers/new', { waitUntil: 'domcontentloaded', timeout: 60000 });
```