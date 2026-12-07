# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: leave/leave.spec.ts >> 🌴 Leave Management >> My Leave List >> TC-LEAVE-02: Tabel leave menampilkan data atau "No Records Found"
- Location: tests/leave/leave.spec.ts:22:9

# Error details

```
Error: locator.isVisible: Error: strict mode violation: locator('.oxd-text:has-text("No Records Found")') resolved to 2 elements:
    1) <span data-v-7b563373="" data-v-02dea898="" class="oxd-text oxd-text--span">No Records Found</span> aka locator('span').filter({ hasText: 'No Records Found' })
    2) <p data-v-7b563373="" data-v-35c8fe09="" class="oxd-text oxd-text--p oxd-text--toast-message oxd-toast-content-text">No Records Found</p> aka locator('#oxd-toaster_1').getByText('No Records Found')

Call log:
    - checking visibility of locator('.oxd-text:has-text("No Records Found")')

```

# Page snapshot

```yaml
- generic [ref=e2]:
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
                - paragraph [ref=e127]: John Auto Last Name S12071446v3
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
      - generic [ref=e154]:
        - generic [ref=e155]:
          - generic [ref=e156]:
            - heading "My Leave List" [level=5] [ref=e158]
            - button "" [ref=e161] [cursor=pointer]
          - separator [ref=e163]
          - generic [ref=e165]:
            - generic [ref=e167]:
              - generic [ref=e169]:
                - generic [ref=e170]: From Date
                - generic [ref=e174]:
                  - textbox "yyyy-mm-dd" [ref=e175]
                  - generic [ref=e176] [cursor=pointer]: 
              - generic [ref=e178]:
                - generic [ref=e179]: To Date
                - generic [ref=e183]:
                  - textbox "yyyy-mm-dd" [ref=e184]
                  - generic [ref=e185] [cursor=pointer]: 
              - generic [ref=e187]:
                - generic [ref=e188]: Show Leave with Status*
                - generic [ref=e191]:
                  - generic [ref=e192] [cursor=pointer]:
                    - generic [ref=e193]: Select
                    - generic [ref=e194]: 
                  - generic [ref=e196]:
                    - generic [ref=e197]:
                      - text: Rejected
                      - generic [ref=e198] [cursor=pointer]: 
                    - generic [ref=e199]:
                      - text: Cancelled
                      - generic [ref=e200] [cursor=pointer]: 
                    - generic [ref=e201]:
                      - text: Pending Approval
                      - generic [ref=e202] [cursor=pointer]: 
                    - generic [ref=e203]:
                      - text: Scheduled
                      - generic [ref=e204] [cursor=pointer]: 
                    - generic [ref=e205]:
                      - text: Taken
                      - generic [ref=e206] [cursor=pointer]: 
              - generic [ref=e208]:
                - generic [ref=e209]: Leave Type
                - generic [ref=e213] [cursor=pointer]:
                  - generic [ref=e214]: "-- Select --"
                  - generic [ref=e215]: 
            - separator [ref=e217]
            - generic [ref=e218]:
              - paragraph [ref=e219]: "* Required"
              - button "Reset" [ref=e220] [cursor=pointer]
              - button "Search" [ref=e221] [cursor=pointer]
        - generic [ref=e222]:
          - generic [ref=e223]: No Records Found
          - table [ref=e226]:
            - rowgroup [ref=e227]:
              - row [ref=e228]:
                - columnheader "" [ref=e229]:
                  - generic [ref=e231] [cursor=pointer]:
                    - checkbox "" [ref=e232]
                    - generic [ref=e233]: 
                - columnheader "Date" [ref=e235]
                - columnheader "Employee Name" [ref=e236]
                - columnheader "Leave Type" [ref=e237]
                - columnheader "Leave Balance (Days)" [ref=e238]
                - columnheader "Number of Days" [ref=e239]
                - columnheader "Status" [ref=e240]
                - columnheader "Comments" [ref=e241]
                - columnheader "Actions" [ref=e242]
            - rowgroup
      - generic [ref=e244]:
        - paragraph [ref=e245]: OrangeHRM OS 5.9.1
        - paragraph [ref=e246]:
          - text: © 2005 - 2026
          - link "OrangeHRM, Inc" [ref=e247] [cursor=pointer]:
            - /url: http://www.orangehrm.com
          - text: . All rights reserved.
  - generic [ref=e249] [cursor=pointer]:
    - generic [ref=e250]:
      - generic [ref=e251]: 
      - generic [ref=e254]:
        - paragraph [ref=e255]: Info
        - paragraph [ref=e256]: No Records Found
    - button "×" [ref=e258]
```

# Test source

```ts
  1   | import { Page, Locator } from '@playwright/test';
  2   | import { BasePage } from './BasePage';
  3   | 
  4   | /**
  5   |  * LeavePage - Menangani fitur Leave Management (izin/cuti).
  6   |  */
  7   | export class LeavePage extends BasePage {
  8   |   readonly applyLeaveMenu: Locator;
  9   |   readonly myLeaveMenu: Locator;
  10  |   readonly leaveTypeDropdown: Locator;
  11  |   readonly fromDateInput: Locator;
  12  |   readonly toDateInput: Locator;
  13  |   readonly commentInput: Locator;
  14  |   readonly applyButton: Locator;
  15  |   readonly leaveTable: Locator;
  16  |   readonly leaveRows: Locator;
  17  |   readonly filterFromDate: Locator;
  18  |   readonly filterToDate: Locator;
  19  |   readonly searchButton: Locator;
  20  |   readonly noRecordsText: Locator;
  21  |   readonly leaveBalanceText: Locator;
  22  | 
  23  |   constructor(page: Page) {
  24  |     super(page);
  25  |     this.applyLeaveMenu = page.locator('.oxd-main-menu-item:has-text("Apply")');
  26  |     this.myLeaveMenu = page.locator('.oxd-main-menu-item:has-text("My Leave")');
  27  |     this.leaveTypeDropdown = page.locator('.oxd-select-text').first();
  28  |     this.fromDateInput = page.locator('input[placeholder="yyyy-dd-mm"]').first();
  29  |     this.toDateInput = page.locator('input[placeholder="yyyy-dd-mm"]').last();
  30  |     this.commentInput = page.locator('textarea.oxd-textarea');
  31  |     this.applyButton = page.locator('button[type="submit"]:has-text("Apply")');
  32  |     this.leaveTable = page.locator('.oxd-table-body');
  33  |     this.leaveRows = page.locator('.oxd-table-row--clickable');
  34  |     this.filterFromDate = page.locator('input[placeholder="yyyy-dd-mm"]').first();
  35  |     this.filterToDate = page.locator('input[placeholder="yyyy-dd-mm"]').last();
  36  |     this.searchButton = page.locator('button[type="submit"]:has-text("Search")');
  37  |     this.noRecordsText = page.locator('.oxd-text:has-text("No Records Found")');
  38  |     this.leaveBalanceText = page.locator('.orangehrm-leave-balance');
  39  |   }
  40  | 
  41  |   /** Buka halaman Apply Leave */
  42  |   async gotoApplyLeave() {
  43  |     await this.navigate('/web/index.php/leave/applyLeave');
  44  |     await this.waitForPageLoad();
  45  |   }
  46  | 
  47  |   /** Buka halaman My Leave list */
  48  |   async gotoMyLeave() {
  49  |     await this.navigate('/web/index.php/leave/viewMyLeaveList');
  50  |     await this.waitForPageLoad();
  51  |   }
  52  | 
  53  |   /** Buka halaman Leave List (admin view) */
  54  |   async gotoLeaveList() {
  55  |     await this.navigate('/web/index.php/leave/viewLeaveList');
  56  |     await this.waitForPageLoad();
  57  |   }
  58  | 
  59  |   /** Pilih tipe leave dari dropdown */
  60  |   async selectLeaveType(type: string) {
  61  |     await this.clickElement(this.leaveTypeDropdown);
  62  |     const option = this.page.locator(`.oxd-select-option:has-text("${type}")`);
  63  |     await this.clickElement(option);
  64  |   }
  65  | 
  66  |   /** Isi tanggal dari - sampai */
  67  |   async fillLeaveDates(fromDate: string, toDate: string) {
  68  |     await this.fillInput(this.fromDateInput, fromDate);
  69  |     await this.page.keyboard.press('Tab');
  70  |     await this.fillInput(this.toDateInput, toDate);
  71  |     await this.page.keyboard.press('Tab');
  72  |   }
  73  | 
  74  |   /** Isi komentar alasan izin */
  75  |   async fillComment(comment: string) {
  76  |     await this.fillInput(this.commentInput, comment);
  77  |   }
  78  | 
  79  |   /** Submit form apply leave */
  80  |   async submitLeave() {
  81  |     await this.clickElement(this.applyButton);
  82  |     await this.waitForPageLoad();
  83  |   }
  84  | 
  85  |   /** Hitung baris di tabel leave */
  86  |   async getLeaveRowCount(): Promise<number> {
  87  |     await this.page.waitForTimeout(1000);
  88  |     return this.leaveRows.count();
  89  |   }
  90  | 
  91  |   /** Cek apakah ada tulisan No Records Found */
  92  |   async hasNoRecords(): Promise<boolean> {
> 93  |     return this.noRecordsText.isVisible();
      |                               ^ Error: locator.isVisible: Error: strict mode violation: locator('.oxd-text:has-text("No Records Found")') resolved to 2 elements:
  94  |   }
  95  | 
  96  |   /** Filter leave berdasarkan tanggal */
  97  |   async filterByDate(from: string, to: string) {
  98  |     await this.fillInput(this.filterFromDate, from);
  99  |     await this.page.keyboard.press('Tab');
  100 |     await this.fillInput(this.filterToDate, to);
  101 |     await this.page.keyboard.press('Tab');
  102 |     await this.clickElement(this.searchButton);
  103 |     await this.waitForPageLoad();
  104 |   }
  105 | }
  106 | 
```