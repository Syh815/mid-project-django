# 資訊管理學系網路選課與課表系統 — 各帳號類型權限詳細清單

本文件依據專案原始碼（`pages/`、`academics/`、`recovery/`、`config/`）實際實作之驗證與權限控管邏輯整理而成。

---

## 一、帳號類型與身分判定機制

系統以 Django 內建 `User` 搭配 `UserProfile`（一對一關聯）區分角色，定義於 `pages/models.py` 的 `UserProfile.ROLE_CHOICES`：

| 帳號類型 | 角色代碼 (`UserProfile.role`) | 系統判定條件 | 預設示範帳號 / 密碼 | 登入後預設導向頁面 |
| :--- | :--- | :--- | :--- | :--- |
| **未登入訪客** | 無 | `not request.user.is_authenticated` | — | `/login/` |
| **學生** | `STUDENT`（預設） | 非管理員且 `role != 'TEACHER'` | `student` / `student123`<br>（張家豪，`B11305001`，資管一甲） | `/timetable/`（個人課表） |
| **授課教師** | `TEACHER` | `role == 'TEACHER'` 且非管理員 | `chenkw` / `teacher123`<br>（陳麒文） | `/teacher/courses/`（教師開課管理） |
| **教務管理員** | `ADMIN` | `user.is_staff` 為 `True` 或 `username == 'admin'` | `admin` / `admin123`<br>（`is_staff=True`, `is_superuser=True`） | `/manage/courses/`（教務管理總表） |

---

## 二、功能權限總覽對照表

| 功能模組 / 操作項目 | 未登入訪客 | 學生 (`STUDENT`) | 授課教師 (`TEACHER`) | 教務管理員 (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| **登入系統** (`/login/`) | ✅ | —（導回首頁） | —（導回首頁） | —（導回首頁） |
| **忘記密碼重設** (`/recovery/`) | ✅（僅限學生帳號） | ❌（已登入導回首頁） | ❌（禁止使用） | ❌（禁止使用） |
| **個人設定** (`/settings/`) | ❌ | ✅ | ✅ | ✅ |
| **檢視班級必修課表** (`/timetable/`) | ❌ | ✅ | ✅ | ✅ |
| **檢視個人已選課表** (`/timetable/`) | ❌ | ✅ | ❌ | ❌ |
| **瀏覽選課專區與已選清單** (`/electives/`, `/enrolled/`) | ❌ | ✅ | ❌（無個人選課資料） | ❌（無個人選課資料） |
| **加選 / 退選課程** (`/course/<id>/enroll\|drop/`) | ❌ | ✅（受條件限制） | ❌ | ❌ |
| **學分與成績查詢** (`/academics/credits/`) | ❌ | ✅（僅唯讀） | ✅（無個人修課紀錄） | ✅（無個人修課紀錄） |
| **新增課程** (`/manage/course/add/`) | ❌ | ❌ (403) | ✅（強制綁定本人） | ✅（可指派任何教師） |
| **編輯 / 刪除 / 切換課程開放狀態** | ❌ | ❌ (403) | ✅（僅限本人授課） | ✅（全系統所有課程） |
| **一鍵全開 / 全關選修課** (`?action=open_all\|close_all`) | ❌ | ❌ | ❌ | ✅ |
| **成績評分與配分管理** (`/academics/teacher/grades/`) | ❌ | ❌ (403) | ✅（僅限本人授課） | ✅（全系統所有課程） |
| **日期模擬測試** (`/academics/teacher/grades/simulate_date/`) | ❌ | ✅（未設角色擋關，但無權進評分頁） | ✅ | ✅ |
| **檢視學生與教師名冊** (`/manage/students/`) | ❌ | ❌ | ❌ | ✅ |
| **新增學生 / 教師帳號** (`/manage/student\|teacher/add/`) | ❌ | ❌ (403) | ❌ (403) | ✅ |
| **修改學生學號與班級** (`/manage/student/<id>/edit-id/`) | ❌ | ❌ (403) | ❌ (403) | ✅ |
| **刪除學生 / 教師帳號** (`/manage/user/delete/`) | ❌ | ❌ (403) | ❌ (403) | ✅（不可刪管理員） |
| **一鍵重置示範課表與資料** (`/manage/reset-database/`) | ❌ | ❌ (403) | ❌ (403) | ✅ |
| **Django Admin 後台** (`/admin/`) | ❌ | ❌ | ❌ | ✅（需 `is_staff=True`） |

---

## 三、各帳號類型詳細權限說明

### 1. 未登入訪客（匿名使用者）
* **存取限制**：所有主要業務路由均受 `@login_required` 或登入檢查保護，未登入存取會一律 `302` 重導向至 `/login/`。
* **登入防護 (`/login/`)**：
  * 具備防暴力破解機制：同一來源 IP 或同一帳號連續登入失敗達 **5 次**，鎖定 **300 秒（5 分鐘）** 禁止登入。
* **忘記密碼重設 (`/recovery/`)**：
  * 僅允許符合以下條件之**學生帳號**重設密碼：
    1. `is_active=True`、`is_staff=False`、`is_superuser=False` 且 `username != 'admin'`。
    2. `profile.role == 'STUDENT'` 且已設定學號（`student_id` 非空）。
    3. 輸入之「帳號（`username`）+ 學號（`student_id`）+ 姓名（`first_name`）」三項完全相符（忽略空白與大小寫）。
  * 重設成功後密碼恢復為預設值 `student123`，不會動到其他資料。
  * 失敗次數限制：同一帳號連續核對失敗 **5 次**，鎖定 **600 秒（10 分鐘）**。

---

### 2. 學生 (`STUDENT`)
學生帳號主要用於檢視課表、進行自主加退選及查詢個人學分與成績。

* **課表與選課檢視**：
  * `/timetable/`：檢視個人已選修課程之週課表；亦可切換檢視 `資管一甲`、`資管二甲`、`資管三甲` 之班級必修課表（若切換至自己所屬班級，則顯示個人實際選課課表）。
  * `/electives/`：瀏覽全系課程清單，系統會自動計算並標示每門課的**衝堂狀態**、**開放狀態**、**額滿狀態**及**班級符合狀態**。
  * `/enrolled/`：檢視已選修課程明細與總學分、必修學分、選修學分統計。
* **自主加選 (`/course/<course_id>/enroll/`, `POST`)**：
  * 須同時滿足以下所有條件方可加選成功：
    1. 身分必須為學生（非教師、非 `is_staff`）。
    2. 該課程已開放選修（`is_open_for_enrollment=True`）。
    3. 符合開課班級限制（課程之 `target_class` 為 `ALL` 或與學生所屬 `student_class` 相符）。
    4. 尚未選修過該課程。
    5. 目前選課人數未達人數上限（`current_enrolled_count < max_students`）。
    6. 與學生目前已選修課程無星期與節次重疊（無衝堂）。
* **自主退選 (`/course/<course_id>/drop/`, `POST`)**：
  * 僅可退選「選修（`ELECTIVE`）」課程。
  * 「必修（`REQUIRED`）」課程禁止學生自行退選。
* **學分與成績查詢 (`/academics/credits/`)**：
  * **唯讀權限**：可查看當前學期已選課程之平時成績細項（點名、上課態度、課堂作業、小考）、期中考、期末考、總成績、及格狀態、已通過學分與 GPA。
  * **嚴格禁止修改/刪除**：對 `/academics/credits/` 發送 `POST` 或呼叫 `/academics/credits/<record_id>/delete/` 均會被系統拒絕，無法自行新增、竄改或刪除成績。
* **個人設定 (`/settings/`)**：
  * 可修改姓名（`first_name`）、性別（`gender`）、上傳個人頭像（`avatar`），以及重設登入密碼（需兩次確認且長度至少 4 字元）。
* **禁止操作**：
  * 任何課程管理（新增/編輯/刪除/切換狀態）、教師評分、名冊與帳號管理操作皆會被阻擋（回傳 `403 Forbidden`）。

---

### 3. 授課教師 (`TEACHER`)
教師帳號負責管理自己名下的授課課程與修課學生的成績評定。

* **開課與課程管理（僅限本人授課課程）**：
  * **授課判定規則**：課程的 `teacher_user == request.user`，或尚未綁定帳號但 `teacher == request.user.first_name`（`teacher_user__isnull=True`）。
  * `/teacher/courses/`：檢視自己開設的課程清單與各課程的修課學生名單。
  * **新增課程 (`/manage/course/add/`, `POST`)**：可開設新課程，系統會強制將 `teacher_user` 設為當前登入教師、`teacher` 設為該教師姓名，不可代他人開課。
  * **編輯課程 (`/manage/course/<course_id>/edit/`, `POST`)**：僅可編輯自己授課的課程（他人課程回傳 `403 Forbidden`），且無法更改授課教師欄位。
  * **刪除課程 (`/manage/course/<course_id>/delete/`, `POST`)**：僅可刪除自己授課的課程（他人課程回傳 `403 Forbidden`）。
  * **切換選修開放狀態 (`/manage/course/<course_id>/toggle/`, `POST`)**：僅可切換自己授課課程是否開放學生選修（他人課程回傳 `403 Forbidden`）。
* **成績評分與配分管理 (`/academics/teacher/grades/`)**：
  * 僅可選擇自己授課的課程進行評分，並可依修課學生班級（`資管一甲`～`三甲` 或 `ALL`）篩選。
  * **平時成績配分**：可自訂點名、上課態度、課堂作業、小考四項權重比例（平時成績合計佔總成績 **50%**）。
  * **平時成績輸入**：隨時開放填寫或修改（0～100 分）。
  * **期中考成績輸入（佔總成績 25%）**：受日期鎖定管制，僅於以下期間開放新填寫或變更：
    * 第一學期：每年 **11/6 起**（或 11/23 起）至 **1/7**。
    * 第二學期：每年 **4/23 起**至 **6/28**。
  * **期末考成績輸入（佔總成績 25%）**：受日期鎖定管制，僅於以下期間開放新填寫或變更：
    * 第一學期：每年 **1/8 起**至 **2 月底**。
    * 第二學期：每年 **6/29 起**至 **8 月底**。
* **課表與個人設定**：
  * 可檢視各班級必修課表（`/timetable/`），並於 `/settings/` 修改個人資料、頭像與密碼。
* **禁止操作**：
  * 無法進行學生自主選課（`/course/<id>/enroll/`）。
  * 無法檢視或管理全校學生/教師名冊、無法新增/修改/刪除學生或教師帳號、無法重置系統資料（皆回傳 `403 Forbidden`）。
  * 無法登入 Django Admin 後台（`is_staff=False`）。

---

### 4. 教務管理員 (`ADMIN`)
教務管理員擁有最高層級的教務與帳號管理權限。

* **全域課程管理**：
  * `/manage/courses/`：檢視系統內**所有課程**、修課人數統計與全部修課學生名單。
  * **新增課程 (`/manage/course/add/`, `POST`)**：可指定任意授課教師名稱或直接綁定特定教師帳號（`teacher_user_id`）。
  * **編輯 / 刪除 / 切換開放狀態**：可對系統內**任意課程**執行編輯（含變更授課教師）、刪除及切換選修狀態，不受課程歸屬限制。
  * **一鍵全開 / 全關選修課 (`/?action=open_all` / `?action=close_all`)**：一鍵批次開放或關閉所有「選修（`ELECTIVE`）」課程的選修狀態，並確保「必修（`REQUIRED`）」課程維持不開放自由選修。
* **全校名冊與帳號管理 (`/manage/students/`)**：
  * **檢視名冊**：檢視所有學生名冊（含學號、班級、已選課程、總學分與必選修學分統計）及所有教師名冊（含授課課程清單）。
  * **新增學生帳號 (`/manage/student/add/`, `POST`)**：可建立學生帳號並指定班級（`資管一甲`、`資管二甲`、`資管三甲`）、學號、性別與密碼（預設 `student123`）；若班級為「資管一甲」，系統自動預載資管一甲所有必修課程。
  * **修改學生學號與班級 (`/manage/student/<user_id>/edit-id/`, `POST`)**：可更新學生學號（檢查全系統不可重複）與所屬班級。
  * **新增教師帳號 (`/manage/teacher/add/`, `POST`)**：可建立教師帳號（預設密碼 `teacher123`），並自動將現有同名且尚未綁定帳號的課程關聯至該教師帳號。
  * **刪除帳號 (`/manage/user/delete/`, `POST`)**：
    * 可刪除學生或教師帳號，必須填寫合法刪除原因（學生：`已退學`、`已畢業`；教師：`退休`、`離職`；或皆可選 `其他` 並附詳細說明）。
    * 刪除教師帳號時，系統會先將其名下課程的 `teacher_user` 設為 `None`，保留課程本身不被連帶刪除。
    * **保護機制**：禁止刪除當前登入者自己、`admin` 帳號、`is_superuser=True` 或 `is_staff=True` 的管理員帳號。
* **成績評分管理 (`/academics/teacher/grades/`)**：
  * 可檢視與評分系統內**所有課程**的學生成績與配分比例（期中、期末成績同樣受開放日期規範限制）。
* **系統重置 (`/manage/reset-database/`, `POST`)**：
  * 可一鍵重置/重新初始化示範帳號（`admin`、`student`、`chenkw`）與資管一甲標準課表資料。
* **Django 後台管理 (`/admin/`)**：
  * 預設 `admin` 帳號具 `is_staff=True` 與 `is_superuser=True`，可完整存取並操作所有資料庫模型（`User`、`UserProfile`、`Course`、`Enrollment`、`StudentGrade`、`CourseGradingPolicy`、`CompletedCourse`）。
* **個人設定與限制**：
  * 可於 `/settings/` 修改個人姓名、性別、頭像與密碼。
  * 不可使用學生自主選課功能（`/course/<id>/enroll/`）及忘記密碼功能（`/recovery/`）。
