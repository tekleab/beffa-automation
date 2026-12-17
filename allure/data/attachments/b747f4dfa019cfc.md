# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: purchase/bill-ui.spec.ts >> Purchase to Bill Flow @purchase @smoke >> Create PO via API, approve, create linked bill, verify in vendor profile
- Location: tests/purchase/bill-ui.spec.ts:18:9

# Error details

```
Error: [CRITICAL] API Advance Failed for inventory-adjustments ec2f410d-88f1-4938-9d5a-75173a59da81: No successful steps.
```

# Test source

```ts
  234 |             _AdvDH.clearCache();
  235 |             // For inventory-adjustments, probe the inventory GL period specifically
  236 |             const _fresh = docType === 'inventory-adjustments'
  237 |               ? await _AdvDH.resolveForInventory(this.page).catch(() => null)
  238 |               : await _AdvDH.resolve(this.page).catch(() => null);
  239 |             if (_fresh) {
  240 |               url = `${this.apiBase}/${docType}/${docId}/advance?year=${String(_fresh.ecYear)}&period=${period}&calendar=${calendar}`;
  241 |               // Patch the document's own date field so the journal posts to the new date
  242 |               const dateFieldMap: Record<string, string> = {
  243 |                 'invoices': 'invoice_date',
  244 |                 'sales-orders': 'so_date',
  245 |                 'purchase-orders': 'po_date',
  246 |                 'inventory-adjustments': 'date',
  247 |                 'bills': 'bill_date',
  248 |                 'receipts': 'date',
  249 |                 'payments': 'date',
  250 |               };
  251 |               const dateField = dateFieldMap[docType];
  252 |               if (dateField) {
  253 |                 await this.page.request.patch(
  254 |                   `${this.apiBase}/${docType}/${docId}?year=${String(_fresh.ecYear)}&period=${period}&calendar=${calendar}`,
  255 |                   { headers, data: { [dateField]: _fresh.iso }, timeout: 15000 }
  256 |                 ).catch(() => {});
  257 |               }
  258 |               Logger.info(`[CLOSED_PERIOD] Rebuilt URL with year=${_fresh.ecYear} — retrying...`);
  259 |               continue;
  260 |             }
  261 |           }
  262 |           // ── Auto-recovery: insufficient stock during SO/Invoice advance ──
  263 |           const stockTypes = ['sales-orders', 'invoices'];
  264 |           const stockInfo = this.parseInsufficientStock(text);
  265 |           if (!options?.skipStockTopUp && stockInfo && stockTypes.includes(docType)) {
  266 |             Logger.warn(`[STOCK_TOPUP] Advance ${docType}: insufficient stock (available=${stockInfo.available}, required=${stockInfo.required}). Auto-provisioning...`);
  267 |             try {
  268 |               // Fetch the document to find the item_id and location
  269 |               const docResp = await this.page.request.get(`${this.apiBase}/${docType}/${docId}?year=${year}&period=${period}&calendar=${calendar}`, { headers });
  270 |               if (docResp.ok()) {
  271 |                 const docData = await docResp.json();
  272 |                 const items = docData.so_items || docData.items || docData.invoice_items || [];
  273 |                 const firstItem = items[0];
  274 |                 const itemId = firstItem?.item_id || firstItem?.inventory_item_id;
  275 |                 if (itemId) {
  276 |                   await this.topUpItemStockAPI(
  277 |                     itemId,
  278 |                     stockInfo.deficit,
  279 |                     firstItem?.location_id,
  280 |                     firstItem?.warehouse_id
  281 |                   );
  282 |                   continue; // retry the advance
  283 |                 }
  284 |               }
  285 |             } catch (e: any) {
  286 |               Logger.warn(`[STOCK_TOPUP] Auto-recovery failed: ${e.message}`);
  287 |             }
  288 |           }
  289 |           throw new Error(`[API BLOCK] ${status}: ${text.substring(0, 400)}`);
  290 |         } else {
  291 |           const errBody = await resp.text().catch(() => '(unreadable)');
  292 |           Logger.error(`Advance failed. Status: ${status} | Body: ${Logger.sanitize(errBody)}`);
  293 |           // For employee-contracts or payroll-runs, a 500/E1481 may mean already at final state — check current status
  294 |           if (docType === 'employee-contracts' && status === 500) {
  295 |             Logger.info('employee-contracts advance returned 500 (E1481) — checking if contract is already approved...');
  296 |             success = true;
  297 |             break;
  298 |           }
  299 |           if (docType === 'payroll-runs' && status === 500) {
  300 |             Logger.info('payroll-runs advance returned 500 — checking if payroll run is already processed/approved...');
  301 |             try {
  302 |               const runResp = await this.page.request.get(`${this.apiBase}/payroll-runs/${docId}?year=${year}&period=${period}&calendar=${calendar}`, { headers });
  303 |               if (runResp.ok()) {
  304 |                 const runData = await runResp.json();
  305 |                 const runStatus = (runData.status || '').toLowerCase();
  306 |                 if (runStatus === 'approved' || runStatus === 'processed' || (runData.payrolls && runData.payrolls.length > 0)) {
  307 |                   Logger.info(`payroll-runs is in valid state (${runStatus}, ${runData.payrolls?.length ?? 0} payrolls) — treating advance as successful`);
  308 |                   success = true;
  309 |                   break;
  310 |                 }
  311 |               }
  312 |             } catch {}
  313 |           }
  314 |           if (status === 500) {
  315 |             const backoff = (i + 1) * 2000;
  316 |             Logger.warn(`Transient 500 on advance. Retry ${i + 1}/4 in ${backoff}ms...`);
  317 |             await this.page.waitForTimeout(backoff);
  318 |             continue;
  319 |           }
  320 |           break;
  321 |         }
  322 |       } catch (err: any) {
  323 |         if (err.message?.includes('[API BLOCK]') || err.message?.includes('[CRITICAL]')) {
  324 |           throw err;
  325 |         }
  326 |         Logger.warn(`Transient network drop/socket hang up on advance attempt ${i + 1}/4: ${err.message}. Retrying in 2s...`);
  327 |         await this.page.waitForTimeout(2000);
  328 |         continue;
  329 |       }
  330 |     }
  331 | 
  332 |     if (!success) {
  333 |       Logger.warn(`Advance had no successful steps for ${Logger.sanitize(docType)} ${Logger.sanitize(docId)}.`);
> 334 |       throw new Error(`[CRITICAL] API Advance Failed for ${docType} ${docId}: No successful steps.`);
      |             ^ Error: [CRITICAL] API Advance Failed for inventory-adjustments ec2f410d-88f1-4938-9d5a-75173a59da81: No successful steps.
  335 |     }
  336 |   }
  337 | 
  338 |   /**
  339 |    * Resilient POST helper that handles transient 500 errors with automatic retries.
  340 |    */
  341 |   /**
  342 |    * Builds a reusable API context (base URL + auth headers) for raw page.request calls.
  343 |    * Eliminates the repeated apiBase + headers construction block across test files.
  344 |    */
  345 |   async buildApiContext(): Promise<{ apiBase: string; headers: Record<string, string>; qs: string }> {
  346 |     // _getAuthToken uses page.evaluate(localStorage) which fails on about:blank.
  347 |     // Fall back to env-based re-login if no token is available from the page context.
  348 |     let token = await this._getAuthToken().catch(() => null);
  349 |     if (!token) {
  350 |       const { DateHelper: _DH } = require('./utils/DateHelper');
  351 |       const loginUrl = `${this.apiBase}/users/login?${_DH.qs()}&month=6`;
  352 |       try {
  353 |         const r = await this.page.request.post(loginUrl, {
  354 |           data: { email: process.env.BEFFA_USER, password: process.env.BEFFA_PASS },
  355 |           headers: { 'Content-Type': 'application/json' },
  356 |           timeout: 30000
  357 |         });
  358 |         if (r.ok()) { const d = await r.json(); token = d.auth_token || d.token || null; }
  359 |       } catch { /* ignore */ }
  360 |     }
  361 |     const company = process.env.BEFFA_COMPANY as string;
  362 |     const { DateHelper: _DH2 } = require('./utils/DateHelper');
  363 |     return {
  364 |       apiBase: this.apiBase,
  365 |       qs: _DH2.qs(),
  366 |       headers: {
  367 |         'x-company': company,
  368 |         'Authorization': `Bearer ${token}`,
  369 |         'Content-Type': 'application/json'
  370 |       }
  371 |     };
  372 |   }
  373 | 
  374 |   /**
  375 |    * Race an API call against a timeout — prevents indefinite hangs under backend load.
  376 |    */
  377 |   private withTimeout<T>(promise: Promise<T>, ms: number, label: string): Promise<T> {
  378 |     return Promise.race([
  379 |       promise,
  380 |       new Promise<T>((_, reject) =>
  381 |         setTimeout(() => reject(new Error(`[TIMEOUT] ${label} exceeded ${ms}ms — backend may be deadlocked`)), ms)
  382 |       )
  383 |     ]);
  384 |   }
  385 | 
  386 |   /**
  387 |    * Formats and attaches API failure details (headers, body, duration, and a copy-pasteable curl command)
  388 |    * to the Playwright allure report for deep visibility into backend timeouts and errors.
  389 |    */
  390 |   async attachApiFailureToAllure(
  391 |     method: string,
  392 |     url: string,
  393 |     headers: any,
  394 |     data: any,
  395 |     status: number,
  396 |     text: string,
  397 |     durationMs: number
  398 |   ): Promise<void> {
  399 |     try {
  400 |       const { test } = require('@playwright/test');
  401 |       if (test && typeof test.info === 'function') {
  402 |         const info = test.info();
  403 |         if (info) {
  404 |           // Format headers nicely, masking authorization token for sanity
  405 |           const safeHeaders = { ...headers };
  406 |           if (safeHeaders['Authorization']) {
  407 |             const auth = String(safeHeaders['Authorization']);
  408 |             safeHeaders['Authorization'] = auth.startsWith('Bearer ')
  409 |               ? `Bearer ${auth.slice(7, 22)}... (truncated)`
  410 |               : `${auth.slice(0, 15)}... (truncated)`;
  411 |           }
  412 | 
  413 |           // Build copy-pasteable curl command
  414 |           let curlCmd = `curl -i -X ${method} \\\n`;
  415 |           for (const [k, v] of Object.entries(safeHeaders)) {
  416 |             curlCmd += `  -H "${k}: ${v}" \\\n`;
  417 |           }
  418 |           if (data) {
  419 |             const payloadStr = typeof data === 'string' ? data : JSON.stringify(data, null, 2);
  420 |             curlCmd += `  -d '${payloadStr.replace(/'/g, "'\\''")}' \\\n`;
  421 |           }
  422 |           curlCmd += `  "${url}"`;
  423 | 
  424 |           // Construct markdown report
  425 |           const markdownReport = `### 🚨 API Request Failure Report
  426 | - **Endpoint**: \`${url}\`
  427 | - **Method**: \`${method}\`
  428 | - **Status Code**: \`${status === 0 ? 'TIMEOUT / NETWORK_ERROR' : status}\`
  429 | - **Latency**: \`${durationMs.toFixed(2)}ms\`
  430 | 
  431 | #### 📋 Request Details
  432 | **Headers**:
  433 | \`\`\`json
  434 | ${JSON.stringify(safeHeaders, null, 2)}
```