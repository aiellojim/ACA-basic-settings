# ACA Basic Settings（飯店端填寫表單）

單一 `index.html`（無框架、無 build step）+ Tailwind Play CDN + Supabase。單人開發：Jim。
本機：`/Users/jim.chao/ACA basic settings`（建立後補上實際 GitHub repo 名稱）。
部署：Vercel，預計正式網址 `https://aca-basic-settings.aiello.dev/`。

## 動手前先讀

**這是 Aiello 表單家族的一員，header/sidebar、語言切換、banner 行為、自動存檔、Supabase 慣例等
共用規格寫在 `/Users/jim.chao/hotel-dashboard/docs/aiello-forms-spec.md` —— 動這些邏輯前先讀那份
文件，不要在這裡重新設計或憑印象照舊做法延續。這個表單走「沒有嵌入即時載入語言的第三方元件」
那一派（比照 SiteChat Settings），UI 語言切換是原地重繪、不整頁重載。** 這份 CLAUDE.md 只放這個
表單自己的專屬資訊。

其他待辦、方案評估看 `/Users/jim.chao/hotel-dashboard/docs/todo.md`。

## 本表單專屬資訊

- 定位：ACA 產品線的前期設定表單，跟 AVA basic settings、AVA UI settings、SiteChat Settings 平行
  並列，**不是**這三個表單的分頁，也不跟 UAT Portal 原本（分開的資料源、需要登入）的前期設定頁面
  同步——兩邊目前是手動同步關係，這也是為什麼這個表單一定要有「匯出 Excel」功能（Aiello 內部人員
  匯出後手動比對/謄寫進 UAT Portal）。
- 連結格式：`?p=<project_id>`（`project_id` 對應共用 Supabase 專案的 `public.projects.id`）。
- `form-submit-notify` Edge Function 的 `source` 標籤：`aca_basic_settings`，通知信固定收件人
  `avapjm@aiello.ai`（跟其他表單「通知專案負責人」不同，這個是寫死的固定信箱）。已在 2026-08-27
  部署 `form-submit-notify` v5，於 `SOURCE_LABELS` map 加上 `aca_basic_settings: "ACA 基礎設定
  表單"`，跟 AVA basic settings 沿用的 `basic_settings: "基礎設定表單"` 標籤區分開來，避免兩邊
  通知信在標題/內文完全看不出差異。
- 主要資料表：`aca_transfer_departments`、`aca_transfer_scenarios`、`aca_welcome_messages`（見
  `migration.sql`，尚未 apply，等 Jim 確認後再跑）。**KMS 使用者刻意不開新表**，直接讀寫既有的
  `web_portal_users`（跟 AVA basic settings 完全共用同一張表，欄位、Publish/Edit 兩級枚舉值都
  是同一套）。
- KMS Permissions 分頁本身的顯示與否：`showKms()`（`PRODUCTS.includes('KMS')`）——只認專案是否明確
  掛了 `"KMS"` 標籤，跟有沒有 AVA/ACA 無關（2026-08-27 跟 Jim 確認：KMS 是可以不買的獨立產品，選了
  ACA 不代表飯店真的有開通 KMS 後台帳號）。`showKms()` 為 false 時整個分頁連同側邊欄的「KMS
  Permissions」項目一起隱藏，不是只隱藏內容——因為這個分頁本身就是純 KMS，沒有其他非 KMS 內容可看。
  這條規則跟 AVA basic settings 的 `showKms` 是同一套邏輯，兩邊要保持一致（AVA basic settings 那邊
  同一天也拿掉了原本 `hasAva||hasGW` 的隱性推論）。
- KMS 權限的編輯歸屬（`showKms()` 為 true、分頁確實顯示之後才有意義），判斷邏輯是 `avaOwnsKms()`
  （2026-08-27 從單純 `hasAva()` 改成 `hasAva() || hasGW()`）：hotel-dashboard 專案總覽頁的「基礎
  設定」連結（連到 AVA basic settings）在 `products` 有 `AVA`、`GW`、`TMSP` 任一項時就會顯示，但
  TMSP 不需要 KMS（跟 AVA basic settings 自己的 `showKms` 一致，只認 AVA/GW 兩個標籤）——所以只要
  專案有 AVA 或 GW（不管有沒有 TMSP），AVA basic settings 那邊也會顯示/編輯同一份 `web_portal_users`
  資料，這時 ACA 這邊就該讓為唯讀鏡像，避免兩個表單同時宣稱自己是主要編輯端、互相覆蓋。只有專案
  完全沒有 AVA 也沒有 GW（例如只有 ACA+KMS，或 ACA+KMS+TMSP）時，才在這裡直接開放編輯／新增／刪除。
  改動前先確認這個規則沒有跟著漂移，尤其是 hotel-dashboard 那邊「基礎設定」連結的顯示條件如果之後
  改了，這裡要同步跟著改。
- 轉接部門、轉接場景的名稱欄位、歡迎詞都是**純文字**（`text`，不是 jsonb）——Jim 明確決定
  （2026-08-27）：這些內容客戶只填一版，不像 Greeting/FAQ 那樣要分 en/zh/ja 三份。只有這個表單
  自己的 UI 文字（標籤、按鈕、說明）走 `uiLang`/`UI_STRINGS`/`t()` 三語，資料本身不分語言——這跟
  規格文件第 2 節「UI 語言 vs 內容語言」的區分邏輯一致，只是這個表單刻意選擇不開放內容語言切換。
  「恢復預設內容」（歡迎詞）會依照當下的 `uiLang` 決定要代入哪個語言版本的預設句子。
- 轉接場景的「處理方式」下拉只有兩個選項：`transfer_human`（轉接人工）/ `auto_ticket`（後台自動
  開單）。選到 `auto_ticket` 時，部門/分機/Email 三欄要反灰（`disabled`），不清空既有值。
- 轉接場景的「部門」欄位是**手填文字**，不是外鍵（`<input list>` + `<datalist>` 提供轉接部門設定
  分頁既有的部門名稱當建議選項，方便快速帶入，但不強制一定要選現有的）。只有當文字**完全等於**
  某個現有部門的名稱時，前端才視為「有連動」（`matchedDept()`）：連動時分機欄位鎖死、即時顯示該
  部門的分機（因為「同部門應該只有一組分機」），Email 欄位則帶入該部門的 `emails` 當預設值但保持
  可編輯，允許各轉接場景設定不同收件信箱。文字沒有完全對上任何部門名稱時（自己手打的內容、或部門
  之後被改名/刪除）——分機恢復成該筆場景自己獨立存的值、完全開放編輯，不會被強制帶入或清空任何
  東西（Jim，2026-08-27）。`aca_transfer_scenarios` 表因此同時有 `department_name text`（純文字，
  無 FK 約束）跟 `ext text`（未連動時才真的有用的獨立欄位）兩個欄位。
- 21 組預設場景、5 組預設部門是**首次載入時真的寫進 DB 的一次性 seed**（`seedDefaultsIfEmpty()`），
  不是前端 in-memory 假資料——這是刻意的設計決定：因為 UAT Portal 裡這些預設項目本來就可以被刪除，
  如果做成「DB 沒資料就顯示前端假預設」，使用者刪除後重新整理又會原樣長回來，行為會不一致。seed
  只在該專案兩張表都還是空的時候跑一次，跑完之後這兩張表就完全是一般的可重複列表，沒有任何特殊
  邏輯。來源 PDF（UAT Portal 前期設定頁）文字寫「22 組預設場景」但實際只匯出 21 組可讀的——如果之後
  補到第 22 組，去 `DEFAULT_SCENARIOS` 加一行即可。
- 歡迎詞刻意跟 AVA basic settings 的 `welcome_messages` 表分開（Jim 確認過不是同一份資料），預設
  文字套用專案的飯店名稱（`defaultWelcome()`），「恢復為預設內容」按鈕會重新代入當下的飯店名稱。
- Excel 匯出用 SheetJS（CDN，`xlsx.full.min.js`），純前端把目前畫面上的四個分頁狀態轉成四張
  sheet 直接下載，不經過 Supabase，格式沒有硬性規定，之後要調欄位順序/樣式都只改
  `exportExcelBtn` 那段轉換邏輯即可。
- 標題（`.panel h1`）、卡片標題（`.card h3`）、表格（`table.rep`）、新增列按鈕（`.btn.small.addrow`）、
  刪除列按鈕（`.rm` + `RM_ICON_SVG`）、參考表（`.reftable`）都是直接搬 AVA basic settings 的樣式/
  class 名稱（顏色數值、字級都一致），不是自己重新設計的——之後這個表單再加新分頁，UI 元件先看
  AVA basic settings 有沒有現成的可以照抄，不要自創一套。KMS 分頁的「KMS 權限等級參考」表格內容
  （Publish/Edit 說明文字）也是直接搬 AVA basic settings 的 `KMS_PERMISSION_DETAIL`，兩邊如果之後
  要改權限說明文字記得兩邊一起改（目前沒有共用成同一個檔案）。
- **分頁架構與方案顯示邏輯**（2026-09-04 新增，同日修正）：表單固定有 5 個分頁定義在
  `NAV_ITEMS`——1 轉接部門設定（`departments`）、2 轉接情境設定（`scenarios`）、3 歡迎詞
  （`welcome`）、4 KMS 權限設定（`kms`）、5 知識庫 FAQ（`faq`，新增）。1/2/3/5 這四個分頁是否
  顯示由 `ACA_PLAN_TABS` 常數 + `planVisibleTabIds()` 決定：`Original` 顯示 1,2,3、`SuperLite`
  顯示 3,5（2026-09-04 修正：原本誤放進 departments，SuperLite 其實不需要轉接部門設定）、
  `SuperPro` 顯示 1,2,3,5。`ACA_PLAN` 這個模組變數在 `loadFromSupabase()` 裡讀
  `projects.aca_plan`（`hotel-dashboard` 那邊維護、寫入，這個表單對它是唯讀，未知/空值一律當
  `'Original'` 處理）。**KMS 權限設定（`kms`）刻意不放進 `ACA_PLAN_TABS` 裡、完全脫離方案判斷**
  ——它是否顯示自始至終只看既有的 `showKms()`（專案有沒有掛獨立的 `KMS` 產品標籤），跟 ACA
  方案完全無關（2026-09-04 跟 Jim 確認：一開始把 `kms` 寫進 `Original` 陣列、隱含「SuperLite/
  SuperPro 一律不能顯示 KMS 分頁」，這樣會跟 `showKms()` 本身「KMS 顯示與否只認 KMS 標籤」的
  既有原則矛盾——一家飯店完全可能是 ACA SuperLite/SuperPro 又另外買了 KMS 產品）。
  `visibleNavItems()` 的過濾邏輯因此是：`kms` 這個項目只看 `showKms()`，其餘項目才看
  `planTabs.includes(item.id)`。`loadFromSupabase()` 收尾時如果目前 `activePanel` 不在可見
  清單內會退回 `departments`（取代原本只針對 kms 的特判）。
- **知識庫 FAQ 分頁**（`panel-faq`）：架構完全比照 AVA basic settings 的「其他需確認項目」
  （`pending-items`）——文件名稱＋連結兩欄的表格，資料存在新表 `aca_faq_documents`（欄位形狀
  比照 `aca_transfer_departments`／`aca_transfer_scenarios`：`id` 由前端 `uid()` 明確帶入、
  `project_id` 沒有實際 FK constraint、標準兩條 RLS policy），透過 `diffRepeater()` 同步。
  只有標題／說明文字換成「知識庫 FAQ」，其餘表格互動、確認刪除彈窗都是同一套。
- **PIN 編輯鎖**（`lockBar()`/`wireLockBar()`，2026-09-04 首次從 AVA basic settings 移植進
  這個表單）：飯店端預設唯讀，輸入 PIN（`"aiello2026"`，跟 AVA basic settings 同一組）解鎖後
  才能新增/編輯/刪除列，解鎖狀態存在 `state.unlocked.faq`（會隨自動存檔一起寫進 DB 的
  `state` JSON，重新整理後維持解鎖）。CSS 沿用 AVA 的 `.lockbar` 系列樣式，唯一差異是顏色變數
  代換成這個表單自己定義的 `var(--ava-text)`（AVA 原始碼裡用的 `var(--text)` 在它自己的
  `:root` 沒有定義，屬於死變數，移植時沒有照抄）。目前只有知識庫 FAQ 這個分頁用到這套鎖，之後
  如果其他分頁也要加編輯鎖，直接複用這兩個函式即可。

- **2026-09-15**：`loadFromSupabase()` 原本 `aca_faq_documents` 沒資料時，會在拍 `lastSynced` 快照
  *之前*就把 `defaultState().faqDocuments`（純前端產生的一筆空白示範列）塞進 `state`，導致這筆列被
  誤判成「已經存過」，之後編輯它送出的其實是更新一筆不存在資料列的 UPDATE（靜默無效果）——是 AVA UI
  settings 同一天實際發生資料遺失事故的同一類地雷（見 `aiello-forms-spec.md` 第 4 節），已修正為
  `lastSynced` 先用真實 DB 現況拍照、示範列在快照*之後*才套用。這裡沒有子表外鍵依賴，影響範圍比
  Showcase 小很多，但邏輯上是同一個坑。還原點 `pre-friendly-defaults-lastsynced-fix-2026-09-15`。

- **2026-10-27：接聽設定（原「歡迎詞」）分頁與通話設定欄位**。分頁代碼仍是 `welcome`，顯示名稱改為
  「接聽設定／Call Answering／着信応対設定」（`nav_welcome`、`callans_title`），歡迎詞卡片標題仍用
  `welcome_title`。新增兩組題目，資料都放在既有 singleton 表 `aca_welcome_messages` 的新欄位
  （**不新增資料表**，避免擴大 anon `USING(true)` policy 的表數量），`state.callSettings` 對應：
  - **內線接聽設備**（接聽設定分頁，`cardInternalCall`）：擴音支援單選 `internal_speakerphone`
    （代碼 `supported`／`unsupported`／`tbd`，空字串＝未回答）＋備註 `internal_speakerphone_note`。
    **顯示條件**：`showInternalCall()`＝`projects.aca_call_scope` 為 `internal` 或 `both`（hotel-dashboard
    「處理通話」下拉維護，這裡唯讀，比對的是**代碼**不是中文）；空值或 `external` 整張卡片隱藏。
    不看方案（Original／SuperLite／SuperPro 都適用）。
  - **轉接目的地忙線處理**（轉接部門設定分頁頂端）：簡答 `transfer_busy_handling`（刻意不給固定選項，
    不同飯店交換機處理方式差異大）＋勾選 `transfer_busy_pbx_confirmed`（已與交換機端確認）。該分頁本來
    就只在 Original／SuperPro 顯示，所以 SuperLite 不會出現，不需另外判斷。
  - 存檔：`callSettings` 有變動才 upsert，且只帶這四個欄位（merge-duplicates 只更新有帶的欄位，不會
    蓋掉 `welcome`）；`lastSynced` 的 `callSettings` 取自 DB 真實值（沒有友善預設列）。
  - Excel 匯出多一張 `Call Settings` sheet。
  - 還原點 tag：`before-call-settings-2026-10-27`。

- **2026-11-24：介面預設語言改為英文，並支援 `?lang=en|zh|ja`**（客戶反應所有表單預設中文）。原本 `uiLang`
  寫死 `'zh'` 且不讀網址參數；現在 `getInitialLang()` 跟 AVA basic settings／AVA UI settings 同一個約定
  （沒帶或帶了不認得的值 → `en`）。使用者切換語言時 `syncLangToPage()` 用 `history.replaceState` 把
  `?lang` 寫回網址（不 reload）並同步 `<html lang>`；載入時不動網址。**連帶影響**：歡迎詞的「預設範本」
  本來就跟著介面語言（`welcomeIsDefault`），所以沒帶 `?lang` 的新表單預填的歡迎詞範本會變成英文版；
  已存進 DB 的歡迎詞不受影響。要給中文飯店的連結請自行加 `&lang=zh`（dashboard 產生的連結目前沒有帶）。

- **2026-11-11：分頁改名「通用設定」、移到側邊欄最前面，新增「全部通話記錄收件人」卡片**。
  - 分頁代碼仍是 `welcome`，顯示名稱改為「通用設定／General Settings／共通設定」（`nav_welcome`、
    `callans_title`；上一條的「接聽設定」名稱作廢）。`NAV_ITEMS` 把 `welcome` 排第一，預設落地分頁與
    `loadFromSupabase()` 的 fallback 都改成 `welcome`（三種方案都有這個分頁）。
  - 新卡片 `cardCallLog`（歡迎詞卡片下方、內線接聽設備上方，**所有方案都顯示**，因為 SuperLite 沒有轉接
    部門／情境分頁）：整個組織的「全部通話記錄」收件人，**跟轉接部門／情境的通話記錄 Email 是兩件事**
    （後者只涵蓋轉接到該部門的通話）。畫面是表格＋下方「新增列」按鈕（比照 KMS 使用者名單），一列一個
    信箱，不用分號分隔；欄位標題「電子郵件」與 KMS 使用者名單一致，刪除列直接刪除、不跳二次確認（同樣
    比照 KMS；注意轉接部門／情境／FAQ 表是有確認的，兩種行為並存）。卡片上有橘色提示：同一個信箱兩邊都填會收到兩封。
  - **僅供記錄，後端不讀取**（Jim 2026-11-11 確認）。存在 `aca_welcome_messages.call_log_emails`
    （`text[]`，預設 `{}`），**不新增資料表**（沿用上一條的原則）；存檔時整個陣列一起 upsert，空白列
    不寫入、頭尾空白會 trim，所以多按一列空白列不會觸發存檔。沒有資料時畫面先給一列空白輸入框
    （拍完 `lastSynced` 快照之後才套用）。
  - 順手把轉接部門／轉接情境的欄位標題改成「轉接通話記錄 Email」（原「發送通話記錄 Email」／「Email」），
    `dept_desc` 補一句說明；Excel 匯出多一張 `All Call Record Emails` sheet（略過空白列）。

- **規格變體 `projects.aca_variant`（2026-12-15，目前只有 `mhr_fb`＝MHR F&B Booking Agent）**：由 hotel-dashboard
  「ACA 設定 → 表單規格」維護，表單只讀（`loadFromSupabase()` 的 `projects` select 帶 `aca_variant`，存進
  `ACA_VARIANT`，判斷用 `isMhrFb()`）。空字串＝標準規格，行為完全不變。`mhr_fb` 多三塊：
  - **Checklist** 分頁（`NAV_ITEMS` 項目帶 `variant:'mhr_fb'`，排第一；`visibleNavItems()` 對 variant 項目只看
    `ACA_VARIANT`、不看方案）。載入完成後若使用者還沒點過側邊欄（`userPickedPanel`）就落地在這個分頁。五個 outlet
    （The Buffet／Earthember／SanSara／Hua Ting／Tien Court，常數 `MHR_OUTLETS`）× 六項（`MHR_CHECKS`，順序即畫面順序：
    `general` 通用設定確認、`scenarios`、`extension`、`screenshot`＝傳到 WhatsApp 群組、`maxguests`、`kms`）。項目名稱若有 `goto`
    就是連結，點了跳到實際填寫的分頁（`scenarios`／`extension` 都在 Transfer Scenarios；該分頁在此專案看不到就退回純文字），
    五項對每個 outlet 都是勾選框（2026-12-15 起 KMS 那一項不再限定 The Buffet、不再有 n/a，也拿掉了 Buffet 專屬的
    Go Live 提醒）。**版面是「欄＝outlet、列＝檢查項目」**（2026-12-15 由「列＝outlet」轉置，因為長文字放欄標題會擠成三、四行；
    括號補充用淡灰字接在項目名稱後）。資料鍵 `chk:<outlet>:<item>` 與 Excel 匯出（一個 outlet 一列）不受版面影響。**純手動勾選，不從別的欄位自動推算。**
  - 轉接情境分頁標題與說明文字之後、Scenarios 表之前的唯讀卡片 `cardSuggested`（`renderSuggested()`）：六個建議
    情境（`MHR_SUGGESTED_SCENARIOS`）。情境文字是要照字面輸入的內容，三種介面語言都維持英文，只有標題／欄名／說明翻譯。
  - 最後一個分頁 **Max Guests per Table**：每個 outlet 一格數字，加 AI 客服超過上限時會講的英文台詞
    （`MHR_AGENT_QUOTE`，原文不翻譯）。
  - 資料存 `aca_variant_values`（一格一列，`key` 是 `chk:<outlet>:<item>` 或 `max:<outlet>`），存檔只 upsert
    有變動的那幾格（`saveToSupabase()` 比對 `variantValues`）。**這是刻意偏離「不開新表」原則的例外**：五個 outlet
    在不同瀏覽器填同一份表單，整包 jsonb 覆寫會互相蓋掉。Excel 匯出多 `Checklist`、`Max Guests` 兩張 sheet
    （只有 `mhr_fb` 才有）。
  - **General Settings 的歡迎詞改成每個 outlet 一張卡片**（`welcomeOutlets`／`renderWelcomeOutlets()`，取代原本單一的
    `cardWelcome`，其餘卡片不變）。存 `aca_variant_values` 的 `welcome:<outlet>`，**規格專案不再寫
    `aca_welcome_messages.welcome`**（存檔邏輯有 `!isMhrFb()` 保護，舊欄位留著不動）。沒存過的 outlet 顯示以該 outlet
    名稱產生的預設歡迎詞（只顯示不入庫，Restore Default 會把該格清成空字串）；Excel 的 `Welcome Message` sheet 規格專案
    改成一個 outlet 一列。2026-12-15 把當時 MHR 專案舊的單一歡迎詞整段（五家混在一起）原樣搬到 `welcome:buffet`。
  - 英文標題與欄名一律 Title Case（`Checklist by Outlet`、`Scenarios Submitted`…，介詞 by／per／to 小寫），比照其他表單。
  - **轉接情境表的「處理方式」欄固定顯示純文字、不給選**（2026-12-17，只限 `mhr_fb`；英文顯示 `Transfer to Human`，中日文用 `HANDLING_OPTIONS` 的 `transfer_human` 文字）：`renderScenarios()` 的 `fixedHandling = isMhrFb()`；新增列預設
    `transfer_human`；載入時（`lastSynced` 快照*之後*）把非 `transfer_human` 的列改成 `transfer_human`，所以舊的 `auto_ticket` 會在下一次
    自動存檔時寫回資料庫；既有 MHR 專案當天另外用 SQL 一次改完（1 列）。因此規格專案不會再有 `auto_ticket` 把部門／分機／Email 鎖住的情況。
    標準規格完全不變（下拉選單、`auto_ticket` 鎖定行為都在）。Excel 的 `Scenarios` sheet 一樣有 Handling 欄（都是 Transfer to human）。
  - 已知取捨：別的 outlet 的異動要重新整理才看得到（沒有 realtime）；規格專案如果沒有 `aca_transfer_scenarios`
    資料，seed 仍會塞 21 筆中文預設情境（沒改）。

- **2026-12-18：規格變體 `xinglian`（興聯科技）——Caller Verification 分頁**。`isXinglian()`＝`ACA_VARIANT==='xinglian'`。
  `NAV_ITEMS` 多一項 `{id:'verify', variant:'xinglian'}`（緊接在 `scenarios` 後面，與方案無關）、`panel-verify`、`renderVerify()`。
  興聯的 ACA 在特定情境要先連 OpenHub MCP 查顧客資料驗證來電者，這個分頁記錄「哪些情境、查什麼」：一列三欄（情境／查詢內容／備註），
  全是自由文字。資料存新表 `aca_verification_rules`，`state.verifyRules` ↔ `diffRepeater()`（比照 FAQ／轉接情境，無 PIN 鎖、刪除要確認）。
  - 情境欄的 `<datalist>`（`VERIFY_DATALIST_ID`）帶出 Transfer Scenarios 已有的情境名稱當建議，不強制、不是外鍵。
  - **只有 xinglian 才查／寫這張表**：`loadFromSupabase()` 在第一輪 `Promise.all` 讀到 `aca_variant` 之後才查（放在任何 state 賦值之前，
    失敗走連線錯誤路徑）；`saveToSupabase()` 也用 `isXinglian()` 保護。其他專案 `verifyRules` 永遠是空陣列。
  - 沒有「友善預設列」（資料庫真實現況），所以 `verifyRules` 直接進 `lastSynced` 快照，沒有第 4 節那個地雷。
  - Excel 匯出多一張 `Caller Verification`（只有 xinglian，空白列略過）。三語 UI 字串在 `UI_STRINGS` 的 `nav_verify`／`verify_*`／`col_verify_*`／`add_verify_btn`。
  - 欄位刻意最少：驗證比對哪些欄位、失敗怎麼處理等規格 12/28 的 OpenHub 規格討論後才定，之後加欄位只要 `alter table` ＋ 表格多一欄。
  - 興聯的開單（寫入試算表或 alert email）沿用 Transfer Scenarios 的 `auto_ticket`，不在這個分頁；目的地是專案層級、實作方式未定，表單暫不收。
  - 還原點 tag：`before-verify-tab-2026-12-18`。驗收：Chromium＋假資料庫 17 項（標準與 MHR 專案沒有這個分頁也不查這張表、新增／編輯／刪除／重新載入、Excel、三語）。

## 尚未完成的事（Jim 之後要做的）

1. ~~在本機建立這個 repo~~ 已完成：`git init` + GitHub repo `aiellojim/ACA-basic-settings` + push。
2. ~~apply migration.sql~~ 已完成（2026-08-27，透過 Supabase MCP）：三張表
   `aca_transfer_departments`／`aca_transfer_scenarios`／`aca_welcome_messages` 都已建立、RLS 已開。
3. ~~SOURCE_LABELS~~ 已完成（2026-08-27）：`form-submit-notify` v5 已加上
   `aca_basic_settings: "ACA 基礎設定表單"`。
4. Vercel 專案已建立、目前先用預設網域 `https://aca-basic-settings.vercel.app` 測試（2026-08-27）；
   還沒綁定正式網域 `aca-basic-settings.aiello.dev`，之後去 Vercel 專案 Settings → Domains 加。
5. 去 hotel-dashboard 的 `projects.products` 選項清單加上 `"ACA"` 這個產品標籤——**注意**：實查
   `projects` 表發現已經有多筆專案的 `products` 陣列裡存在 `"ACA"` 值（例如 國聯大飯店、Allianz
   安聯人壽、板橋凱撒大飯店等），代表這個標籤可能已經在別處（例如某個下拉選單/常數清單）加過了，
   下次動這塊之前先去 hotel-dashboard 確認目前 UI 選項清單的實際狀態，不要照舊假設「目前只有
   AVA/GW/KMS/TMSP」重複做一次。專案總覽頁加上這個表單的連結產生按鈕（比照 SiteChat Settings 當初
   的做法）這件事本身還沒做。

6. ~~新增 `aca_faq_documents` 表~~ 已完成（2026-09-04，透過 Supabase MCP apply_migration）：
   知識庫 FAQ 分頁背後的表，欄位形狀、RLS 都比照 `aca_transfer_departments`。

## 硬規則

1. 大改動（≥3 檔案、動 schema、動 Edge Function 介面，或 Jim 明說是大改動）前先 `git tag` 打還原點。
2. 禁止把 secret（service_role key、JWT Secret 等）寫進任何會 commit 的檔案；Supabase anon/publishable
   key 是公開金鑰，可以照現況寫在前端原始碼裡，不算 secret。
3. 完成的定義：`node --check` 語法過 **且** 實際頁面確認，「程式碼看起來對」不算完成——驗收流程見
   `aiello-forms-spec.md` 第 5 節。
4. 每次改完照 `aiello-forms-spec.md` 第 5 節跑完驗收流程，才能算改動結束。

## 維護協議

- 模型可自行更新這份檔案的「本表單專屬資訊」章節（例如新增資料表、新增 `source` 標籤）。
- 共用規格（`aiello-forms-spec.md`）的改動邏輯：先跟 Jim 確認，除非是修正明顯過時的既有描述。
