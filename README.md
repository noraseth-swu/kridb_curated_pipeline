# Config-Driven Curated Zone Pipeline

## 🇹🇭 ภาษาไทย

### 🎯 จุดประสงค์

ไปป์ไลน์นี้เป็นระบบอัตโนมัติที่สร้างขึ้นด้วยภาษา Python เพื่อทำหน้าที่แปลงและรวบรวมข้อมูลจาก **Persist Zone (SILVER)** ไปยัง **Curated Zone (GOLD)** โดยมีเป้าหมายเพื่อสร้าง "Data Marts" ที่เป็นข้อมูลสรุป, ผ่านการคำนวณ, และพร้อมใช้งานสำหรับฝ่ายต่างๆ ในองค์กร (เช่น ฝ่ายขาย, การตลาด) เพื่อนำไปวิเคราะห์หาข้อมูลเชิงลึก (Insight) และสร้างรายงานต่อไป

หัวใจหลักของระบบนี้คือการทำงานที่ขับเคลื่อนด้วยไฟล์คอนฟิก (Config-Driven) ทำให้ผู้ใช้งานสามารถเพิ่ม, แก้ไข, หรือจัดการ Logic การแปลงข้อมูลได้ง่ายๆ ผ่านไฟล์ Excel และไฟล์ SQL โดยไม่จำเป็นต้องแก้ไขโค้ด Python หลัก

### ✨ คุณสมบัติหลัก (Key Features)

*   **ทำงานผ่านคอนฟิก (Config-Driven):** ผู้ใช้เพียงแค่แก้ไขไฟล์ Excel และเขียนโค้ดในไฟล์ `.sql` เพื่อกำหนดการทำงานทั้งหมด
*   **เลือกรันไปป์ไลน์ได้ (Pipeline Selector):** สามารถเลือกรันงานทีละไปป์ไลน์ผ่าน Command-line (`-p <pipeline_name>`) หรือรันทุกไปป์ไลน์ที่เปิดใช้งานพร้อมกันได้ในครั้งเดียว (`-p ALL`)
*   **จัดการ SQL แบบไฟล์ภายนอก (External SQL Files):** แยก Logic การคำนวณที่ซับซ้อนไว้ในไฟล์ `.sql` ทำให้ง่ายต่อการเขียน, แก้ไข, และทำ Version Control (Git)
*   **เพิ่มคอลัมน์ Audit อัตโนมัติ (Automatic Auditing):** ระบบจะเพิ่มคอลัมน์สำหรับตรวจสอบย้อนกลับ (เช่น `audit_pipeline_name`, `audit_load_ts`, `audit_business_date`) ลงในตารางปลายทางให้เอง โดยที่ผู้ใช้ไม่ต้องเขียนเพิ่มในไฟล์ SQL
*   **จัดการ Reserved Keywords อัตโนมัติ (Auto-Quoting):** หากผู้ใช้ตั้งชื่อคอลัมน์หรือ Alias เป็นคำสงวนของ SQL Server (เช่น `NUMBER`, `ORDER`, `TYPE`) ระบบจะใช้ SQL Parser (`sqlglot`) ตรวจจับและครอบด้วยเครื่องหมาย `[]` ให้โดยอัตโนมัติเพื่อป้องกัน Syntax Error
*   **Logging และ Error Handling ที่ละเอียด:** มีการบันทึก Log การทำงาน, เวลาที่ใช้ (Duration), และจำนวนข้อมูล (Record Count) ของแต่ละงาน พร้อมระบบแจ้งเตือนข้อผิดพลาดที่ชี้ไปยังต้นตอของปัญหาได้อย่างแม่นยำ

### 🛠️ สิ่งที่ต้องมี (Prerequisites)

1.  Python 3.8+
2.  ติดตั้ง Libraries ที่จำเป็นผ่านไฟล์ `requirements.txt`:
    ```bash
    pip install -r requirements.txt
    ```
    (ไฟล์ `requirements.txt` ควรมี: `pandas`, `openpyxl`, `pyodbc`, `PyYAML`, `sqlglot`)

### ⚙️ การตั้งค่า (Configuration)

การทำงานทั้งหมดถูกควบคุมผ่านไฟล์ 2 ไฟล์ในโฟลเดอร์ `config/`:

#### 1. `config/main_config.yaml`
ไฟล์นี้ใช้สำหรับตั้งค่าการเชื่อมต่อฐานข้อมูลหลักและ Path สำคัญ

```yaml
destination_database:
  db_type: mssql
  db_driver: 'ODBC Driver 17 for SQL Server'
  db_server: 'YOUR_SERVER_ADDRESS'
  trusted_connection: true # ตั้งเป็น true หากใช้ Windows Auth
  # db_user และ db_password จะถูกใช้ต่อเมื่อ trusted_connection เป็น false
  db_user: 'YOUR_SQL_USERNAME'
  db_password: 'YOUR_SQL_PASSWORD'

excel_config:
  file_path: 'config/main_config_file_to_curated.xlsx'

logging:
  log_directory: 'logs'
```

#### 2. `config/main_config_file_to_curated.xlsx`
ไฟล์นี้เปรียบเสมือน "Control Panel" ที่ใช้กำหนดรายการงาน (Task) ทั้งหมดที่ต้องการให้ไปป์ไลน์ทำ

| pipeline_name | datamart | dest_crt_database | dest_crt_schema:dest_crt_table_name | sql_file_path | load_type | enabled |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ชื่อเฉพาะของไปป์ไลน์` | `ชื่อ Data Mart` | `Database ปลายทาง` | `Schema:ชื่อตาราง` | `Path ไปยังไฟล์ .sql` | `Insert-overwrite` | `Y`/`N` |

**คำอธิบายแต่ละคอลัมน์:**
*   `pipeline_name`: ชื่อเฉพาะสำหรับแต่ละงาน ใช้สำหรับเรียกทำงานผ่าน Command-line
*   `datamart`: ชื่อกลุ่มของข้อมูล (เพื่อการจัดระเบียบ)
*   `dest_crt_database`: ชื่อฐานข้อมูลปลายทางที่ต้องการให้สร้างตาราง/วิว
*   `dest_crt_schema:dest_crt_table_name`: Schema และชื่อตาราง/วิวปลายทาง คั่นด้วย `:`
*   `sql_file_path`: Path ไปยังไฟล์ `.sql` (นับจาก Root ของโปรเจกต์)
*   `load_type`: ประเภทการโหลดข้อมูล (ปัจจุบันรองรับ `Insert-overwrite` ซึ่งหมายถึงลบของเก่าทิ้งแล้วสร้างใหม่)
*   `enabled`: สถานะการเปิดใช้งาน (`Y` = เปิด, `N` = ปิด)

### 🚀 วิธีการใช้งาน (Usage)

เปิด Command Prompt หรือ Terminal แล้วรันสคริปต์ด้วยคำสั่ง `python curated_pipeline.py` พร้อม Arguments ที่ต้องการ

#### 1. รันไปป์ไลน์เดียว
ใช้ Argument `-p` หรือ `--pipeline` ตามด้วยชื่อไปป์ไลน์ที่กำหนดใน Excel

```bash
# ตัวอย่าง: รันไปป์ไลน์สำหรับ asset data quality issues พร้อมระบุ business date
python curated_pipeline.py -p pipeline_asset_data_quality_issues_pst2crt --business-date 2025-08-01
```

#### 2. รันทุกไปป์ไลน์ที่เปิดใช้งาน
ใช้ Argument `-p ALL` เพื่อสั่งให้สคริปต์ทำงานทุกไปป์ไลน์ที่มี `enabled` เป็น `Y`

```bash
# ตัวอย่าง: รันทุกงานที่พร้อมทำงาน
python curated_pipeline.py -p ALL --business-date 2025-08-01
```

---

## 🇬🇧 English

### 🎯 Purpose

This pipeline is a Python-based automated system designed to transform and aggregate data from the **Persist Zone (SILVER)** to the **Curated Zone (GOLD)**. Its primary goal is to create "Data Marts"—summarized, calculated, and business-ready datasets for various departments (e.g., Sales, Marketing) to use for analytics, insight discovery, and reporting.

The core of this system is its config-driven nature, allowing users to easily add, modify, or manage data transformation logic through simple Excel and SQL files without needing to alter the main Python codebase.

### ✨ Key Features

*   **Config-Driven:** Users only need to edit an Excel file and write `.sql` files to define all operations.
*   **Pipeline Selector:** Execute a single pipeline via the command line (`-p <pipeline_name>`) or run all enabled pipelines at once (`-p ALL`).
*   **External SQL Files:** Complex business logic is isolated in dedicated `.sql` files, making them easy to write, manage, and version-control with Git.
*   **Automatic Auditing:** The system automatically injects audit columns (e.g., `audit_pipeline_name`, `audit_load_ts`, `audit_business_date`) into the target table, requiring no effort from the user.
*   **Automatic Reserved Keyword Quoting:** If a user accidentally uses a SQL Server reserved keyword (like `NUMBER`, `ORDER`, `TYPE`) as a column name or alias, the system uses a SQL Parser (`sqlglot`) to detect and automatically quote it (e.g., `[number]`) to prevent syntax errors.
*   **Detailed Logging & Error Handling:** Provides detailed logs including task duration and record counts. The robust error handling system points directly to the root cause of any issue.

### 🛠️ Prerequisites

1.  Python 3.8+
2.  Install the required libraries from `requirements.txt`:
    ```bash
    pip install -r requirements.txt
    ```
    (The `requirements.txt` file should contain: `pandas`, `openpyxl`, `pyodbc`, `PyYAML`, `sqlglot`)

### ⚙️ Configuration

All operations are controlled by two files located in the `config/` directory:

#### 1. `config/main_config.yaml`
This file is used for setting up the main database connection and essential paths.

```yaml
destination_database:
  db_type: mssql
  db_driver: 'ODBC Driver 17 for SQL Server'
  db_server: 'YOUR_SERVER_ADDRESS'
  trusted_connection: true # Set to true to use Windows Auth
  # db_user and db_password are only used if trusted_connection is false
  db_user: 'YOUR_SQL_USERNAME'
  db_password: 'YOUR_SQL_PASSWORD'

excel_config:
  file_path: 'config/main_config_file_to_curated.xlsx'

logging:
  log_directory: 'logs'
```

#### 2. `config/main_config_file_to_curated.xlsx`
This file acts as the "Control Panel" for defining all transformation tasks the pipeline should perform.

| pipeline_name | datamart | dest_crt_database | dest_crt_schema:dest_crt_table_name | sql_file_path | load_type | enabled |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Unique pipeline name` | `Data Mart name` | `Target Database` | `Schema:table_name` | `Path to .sql file` | `Insert-overwrite` | `Y`/`N` |

**Column Descriptions:**
*   `pipeline_name`: A unique name for each task, used to invoke it from the command line.
*   `datamart`: The name of the data mart for organizational purposes.
*   `dest_crt_database`: The name of the target database where the table/view will be created.
*   `dest_crt_schema:dest_crt_table_name`: The target schema and table/view name, separated by a colon (`:`).
*   `sql_file_path`: The path to the `.sql` file, relative to the project root.
*   `load_type`: The data loading method (currently supports `Insert-overwrite`, which drops the old table and creates a new one).
*   `enabled`: The execution status (`Y` = run, `N` = skip).

### 🚀 Usage

Open a Command Prompt or Terminal and execute the script with `python curated_pipeline.py` and the desired arguments.

#### 1. Run a Single Pipeline
Use the `-p` or `--pipeline` argument followed by the pipeline name defined in the Excel file.

```bash
# Example: Run the pipeline for asset data quality issues with a specific business date
python curated_pipeline.py -p pipeline_asset_data_quality_issues_pst2crt --business-date 2025-08-01
```

#### 2. Run All Enabled Pipelines
Use the `-p ALL` argument to execute all pipelines that are marked as `enabled` = `Y`.

```bash
# Example: Run all ready-to-go tasks
python curated_pipeline.py -p ALL --business-date 2025-08-01
```
