# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: leave/leave.spec.ts >> 🌴 Leave Management >> Apply Leave Form >> TC-LEAVE-08: Leave Type dropdown memiliki pilihan tersedia
- Location: tests/leave/leave.spec.ts:72:9

# Error details

```
TimeoutError: locator.click: Timeout 15000ms exceeded.
Call log:
  - waiting for locator('.oxd-select-text').first()
    - locator resolved to <div data-v-67d2aedf="" data-v-13cf171c="" class="oxd-select-text oxd-select-text--active">…</div>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-v-d5bfe35b="" class="oxd-form-loader">…</div> intercepts pointer events
    - retrying click action
    - waiting 20ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-v-d5bfe35b="" class="oxd-form-loader">…</div> intercepts pointer events
  - retrying click action
    - waiting 100ms
    - waiting for element to be visible, enabled and stable
    - element is not stable
  - retrying click action
    - waiting 100ms
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-v-d5bfe35b="" class="oxd-form-loader">…</div> intercepts pointer events
    - retrying click action
      - waiting 500ms
    - waiting for element to be visible, enabled and stable
  - element was detached from the DOM, retrying

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic:
    - complementary [ref=e4]:
      - navigation "Sidepanel" [ref=e5]:
        - generic [ref=e6]:
          - link [ref=e7] [cursor=pointer]:
            - /url: https://www.orangehrm.com/
            - img "client brand banner" [ref=e9]
          - text: 
        - generic [ref=e10]:
          - generic [ref=e11]:
            - generic [ref=e12]:
              - textbox "Search" [ref=e15]
              - button "" [ref=e16] [cursor=pointer]
            - separator [ref=e18]
          - list [ref=e19]:
            - listitem [ref=e20]:
              - link "Admin" [ref=e21] [cursor=pointer]:
                - /url: /web/index.php/admin/viewAdminModule
            - listitem [ref=e25]:
              - link "PIM" [ref=e26] [cursor=pointer]:
                - /url: /web/index.php/pim/viewPimModule
            - listitem [ref=e41]:
              - link "Leave" [ref=e42] [cursor=pointer]:
                - /url: /web/index.php/leave/viewLeaveModule
            - listitem [ref=e46]:
              - link "Time" [ref=e47] [cursor=pointer]:
                - /url: /web/index.php/time/viewTimeModule
            - listitem [ref=e54]:
              - link "Recruitment" [ref=e55] [cursor=pointer]:
                - /url: /web/index.php/recruitment/viewRecruitmentModule
            - listitem [ref=e62]:
              - link "My Info" [ref=e63] [cursor=pointer]:
                - /url: /web/index.php/pim/viewMyDetails
            - listitem [ref=e70]:
              - link "Performance" [ref=e71] [cursor=pointer]:
                - /url: /web/index.php/performance/viewPerformanceModule
            - listitem [ref=e80]:
              - link "Dashboard" [ref=e81] [cursor=pointer]:
                - /url: /web/index.php/dashboard/index
            - listitem [ref=e85]:
              - link "Directory" [ref=e86] [cursor=pointer]:
                - /url: /web/index.php/directory/viewDirectory
            - listitem [ref=e90]:
              - link "Maintenance" [ref=e91] [cursor=pointer]:
                - /url: /web/index.php/maintenance/viewMaintenanceModule
            - listitem [ref=e96]:
              - link "Claim" [ref=e97] [cursor=pointer]:
                - /url: /web/index.php/claim/viewClaimModule
            - listitem [ref=e105]:
              - link "Buzz" [ref=e106] [cursor=pointer]:
                - /url: /web/index.php/buzz/viewBuzz
    - banner [ref=e110]:
      - generic [ref=e111]:
        - generic [ref=e112]:
          - text: 
          - heading "Leave" [level=6] [ref=e114]
        - link [ref=e116]:
          - /url: https://orangehrm.com/open-source/upgrade-to-advanced
          - button "Upgrade" [ref=e117] [cursor=pointer]
        - list [ref=e123]:
          - listitem [ref=e124]:
            - generic [ref=e125] [cursor=pointer]:
              - img "profile picture" [ref=e126]
              - paragraph [ref=e127]: Venkatesh Menta
              - generic [ref=e128]: 
      - navigation "Topbar Menu" [ref=e130]:
        - list [ref=e131]:
          - listitem [ref=e132] [cursor=pointer]:
            - link "Apply" [ref=e133]:
              - /url: "#"
          - listitem [ref=e134] [cursor=pointer]:
            - link "My Leave" [ref=e135]:
              - /url: "#"
          - listitem [ref=e136] [cursor=pointer]:
            - generic [ref=e137]:
              - text: Entitlements
              - generic [ref=e138]: 
          - listitem [ref=e139] [cursor=pointer]:
            - generic [ref=e140]:
              - text: Reports
              - generic [ref=e141]: 
          - listitem [ref=e142] [cursor=pointer]:
            - generic [ref=e143]:
              - text: Configure
              - generic [ref=e144]: 
          - listitem [ref=e145] [cursor=pointer]:
            - link "Leave List" [ref=e146]:
              - /url: "#"
          - listitem [ref=e147] [cursor=pointer]:
            - link "Assign Leave" [ref=e148]:
              - /url: "#"
          - button "" [ref=e150] [cursor=pointer]
  - generic [ref=e152]:
    - generic [ref=e155]:
      - heading "Apply Leave" [level=6] [ref=e156]
      - separator [ref=e157]
      - paragraph [ref=e158]: No Leave Types with Leave Balance
    - generic [ref=e159]:
      - paragraph [ref=e160]: OrangeHRM OS 5.9.1
      - paragraph [ref=e161]:
        - text: © 2005 - 2026
        - link "OrangeHRM, Inc" [ref=e162] [cursor=pointer]:
          - /url: http://www.orangehrm.com
        - text: . All rights reserved.
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  | import { LeavePage } from '../../pages/LeavePage';
  3  | import { daysFromNow } from '../../utils/date-helper';
  4  | 
  5  | /**
  6  |  * 🌴 Leave Management Tests
  7  |  * Mencakup: lihat leave list, apply leave, filter, validasi form.
  8  |  */
  9  | test.describe('🌴 Leave Management', () => {
  10 |   let leavePage: LeavePage;
  11 | 
  12 |   test.beforeEach(async ({ page }) => {
  13 |     leavePage = new LeavePage(page);
  14 |   });
  15 | 
  16 |   test.describe('My Leave List', () => {
  17 |     test('TC-LEAVE-01: Halaman My Leave dapat dibuka', async ({ page }) => {
  18 |       await leavePage.gotoMyLeave();
  19 |       await expect(page).toHaveURL(/.*viewMyLeaveList/);
  20 |     });
  21 | 
  22 |     test('TC-LEAVE-02: Tabel leave menampilkan data atau "No Records Found"', async ({ page }) => {
  23 |       await leavePage.gotoMyLeave();
  24 |       const rows = await leavePage.getLeaveRowCount();
  25 |       const hasNoRecords = await leavePage.hasNoRecords();
  26 |       // Salah satu dari keduanya harus benar
  27 |       expect(rows > 0 || hasNoRecords).toBeTruthy();
  28 |     });
  29 |   });
  30 | 
  31 |   test.describe('Leave List (Admin View)', () => {
  32 |     test('TC-LEAVE-03: Admin dapat melihat semua leave request', async ({ page }) => {
  33 |       await leavePage.gotoLeaveList();
  34 |       await expect(page).toHaveURL(/.*viewLeaveList/);
  35 |       await expect(page.locator('.oxd-table-body')).toBeVisible();
  36 |     });
  37 | 
  38 |     test('TC-LEAVE-04: Leave list dapat difilter berdasarkan tanggal', async ({ page }) => {
  39 |       await leavePage.gotoLeaveList();
  40 |       const from = daysFromNow(-30);
  41 |       const to = daysFromNow(0);
  42 |       // Klik Search tanpa filter untuk muat ulang
  43 |       await page.locator('button[type="submit"]:has-text("Search")').click();
  44 |       await leavePage.waitForPageLoad();
  45 |       await expect(page.locator('.oxd-table-body')).toBeVisible();
  46 |     });
  47 |   });
  48 | 
  49 |   test.describe('Apply Leave Form', () => {
  50 |     test('TC-LEAVE-05: Halaman Apply Leave dapat dibuka', async ({ page }) => {
  51 |       await leavePage.gotoApplyLeave();
  52 |       await expect(page).toHaveURL(/.*applyLeave/);
  53 |     });
  54 | 
  55 |     test('TC-LEAVE-06: Form Apply Leave menampilkan field yang diperlukan', async ({ page }) => {
  56 |       await leavePage.gotoApplyLeave();
  57 |       // Cek dropdown Leave Type ada
  58 |       await expect(page.locator('.oxd-select-text').first()).toBeVisible();
  59 |       // Cek tombol Apply ada
  60 |       await expect(page.locator('button[type="submit"]:has-text("Apply")')).toBeVisible();
  61 |     });
  62 | 
  63 |     test('TC-LEAVE-07: Submit form tanpa mengisi field wajib menampilkan validasi', async ({ page }) => {
  64 |       await leavePage.gotoApplyLeave();
  65 |       // Klik Apply tanpa isi apapun
  66 |       await page.locator('button[type="submit"]:has-text("Apply")').click();
  67 |       // Harus muncul pesan error
  68 |       const errors = page.locator('.oxd-input-field-error-message');
  69 |       await expect(errors.first()).toBeVisible({ timeout: 5000 });
  70 |     });
  71 | 
  72 |     test('TC-LEAVE-08: Leave Type dropdown memiliki pilihan tersedia', async ({ page }) => {
  73 |       await leavePage.gotoApplyLeave();
> 74 |       await page.locator('.oxd-select-text').first().click();
     |                                                      ^ TimeoutError: locator.click: Timeout 15000ms exceeded.
  75 |       const options = page.locator('.oxd-select-option');
  76 |       const count = await options.count();
  77 |       expect(count).toBeGreaterThan(0);
  78 |     });
  79 |   });
  80 | 
  81 |   test.describe('Leave Entitlement', () => {
  82 |     test('TC-LEAVE-09: Halaman Leave Entitlement dapat dibuka', async ({ page }) => {
  83 |       await page.goto('/web/index.php/leave/viewLeaveEntitlementList');
  84 |       await page.waitForLoadState('networkidle');
  85 |       await expect(page).toHaveURL(/.*viewLeaveEntitlementList/);
  86 |     });
  87 | 
  88 |     test('TC-LEAVE-10: Leave Period tersedia di konfigurasi', async ({ page }) => {
  89 |       await page.goto('/web/index.php/leave/viewLeaveperiod');
  90 |       await page.waitForLoadState('networkidle');
  91 |       await expect(page).toHaveURL(/.*viewLeaveperiod/);
  92 |     });
  93 |   });
  94 | });
  95 | 
```