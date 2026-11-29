# Urban Heat & Energy Burden (CS341 Term Project)

ระบบ Data Pipeline แบบอัตโนมัติ (**Medallion Architecture: Local-first + AWS Cloud**) สำหรับวิเคราะห์ความสัมพันธ์ระหว่างความร้อนในเมือง ลักษณะทางกายภาพของที่อยู่อาศัย และภาระค่าใช้จ่ายด้านพลังงานของครัวเรือนในกรุงเทพมหานคร (กรณีศึกษาชุมชนริมคลองเปรมประชากร เขตหลักสี่, n = 88)

## โจทย์วิจัยหลัก (Research Questions)
* **Q1 (ลักษณะทางกายภาพของบ้าน vs ผลกระทบความร้อน):** วัสดุหลังคา ฝ้าเพดาน ฉนวนกันความร้อน การระบายอากาศ และร่มเงารอบบ้าน ส่งผลต่อระดับความรุนแรงของความร้อนและผลกระทบต่อสุขภาพของผู้อยู่อาศัยอย่างไร?
* **Q2 (ระดับรายได้ vs ภาระค่าไฟและการรับมือ):** ระดับรายได้และความมั่นคงทางการเงินสัมพันธ์กับสัดส่วนภาระค่าไฟฟ้าในฤดูร้อน (`summer_energy_burden_pct`) พฤติกรรมการลดใช้ไฟฟ้า และอุปสรรคในการปรับปรุงที่อยู่อาศัยอย่างไร?

## สถาปัตยกรรมระบบ (Data Architecture v4)
![Data Architecture v4](docs/architecture_v4_final.png)

## โครงสร้างโฟลเดอร์ (Project Structure)
* `data/bronze/` : ข้อมูลดิบ (Raw Data) จาก Open-Meteo API, การไฟฟ้านครหลวง (MEA) และแบบสำรวจครัวเรือนโครงการ ThaiCI (88 ครัวเรือน เขตหลักสี่) พร้อม `_manifest.json` (Data Lineage + SHA-256)
* `data/silver/` : ข้อมูลที่ผ่านการทำความสะอาด คัดกรองตัวแปร และตรวจสอบผ่าน Pandera Quality Gate ในรูปแบบ Apache Parquet
* `data/gold/` : ตารางวิเคราะห์แบบ Star Schema ระดับเขตและระดับครัวเรือน (เชื่อมโยงผ่าน `district_id = 1041`)
* `scripts/` : สคริปต์ Python ของ Data Pipeline ทั้งหมด (`01` → `06` และ `run_pipeline.py`)
* `cloud/` : โค้ดฝั่ง AWS — `lambda/lake_organizer/` (AWS Lambda) และ `athena/*.sql` (Amazon Athena queries)
* `docs/` : แผนภาพสถาปัตยกรรม, พจนานุกรมข้อมูล (`ThaiCI_Household_Questionaire.docx`), ผลวิเคราะห์ Q1–Q2 (`role3_deliverables/`) และหลักฐานผลรันจาก Cloud (`cloud_evidence/`)
* `notebooks/` : Jupyter Notebook สำหรับ EDA และกราฟสรุปผล Q1–Q2
* `logs/` : บันทึกการทำงานของ Pipeline (`pipeline_run_*.log`) และรายงานผลการตรวจสอบคุณภาพข้อมูล (`quality_report.log`)
* `requirements.txt` : Library ที่ต้องใช้ (`requirements-spark.txt` = เพิ่ม PySpark สำหรับ `demo_checkpoint.ipynb` เท่านั้น)

## วิธีการติดตั้ง (Installation)
ต้องมี **Python 3.11–3.13** (ทดสอบบน Python 3.12 ทั้ง Windows และ macOS)

1. **Clone Repository**
   ```bash
   git clone [https://github.com/chaloemwong109-lab/urban-heat-energy-burden.git](https://github.com/chaloemwong109-lab/urban-heat-energy-burden.git)
   cd urban-heat-energy-burden
   ```

2. **สร้างและเปิดใช้งาน Virtual Environment**
   * **Windows:**
     ```bash
     python -m venv venv
     venv\Scripts\activate
     ```
   * **Mac / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **ติดตั้ง Library**
   ```bash
   pip install -r requirements.txt
   ```
   * หากต้องการรัน `demo_checkpoint.ipynb` (PySpark, ต้องมี Java 17+) ให้ติดตั้งเพิ่ม: `pip install -r requirements-spark.txt`

## วิธีการรัน Data Pipeline (End-to-End Reproducibility)
รันคำสั่งเดียวเพื่อประมวลผลตั้งแต่ Bronze จนถึง Gold Zone:
```bash
python scripts/run_pipeline.py
```

ระบบจะทำงานตามลำดับ และหยุดทันทีหากขั้นตอนใดล้มเหลว (บันทึก Log ไว้ที่ `logs/pipeline_run_<timestamp>.log`):

| ลำดับ | สคริปต์ | หน้าที่และรายละเอียดการทำงาน |
|---|---|---|
| 1 | `01_ingest.py` | ดึงข้อมูลอุณหภูมิรายวัน (Open-Meteo) และค่าไฟฟ้ารายเขต (MEA) เข้า Bronze Zone พร้อมตรวจโครงสร้างและบันทึก SHA-256 ลง `_manifest.json` |
| 2 | `01_ingest_validate_survey.py` | นำเข้าแบบสำรวจ ThaiCI (88 ครัวเรือน) คัดกรองจาก 343 เหลือ 33 ตัวแปรหลัก ทำ Midpoint Imputation เพื่อคำนวณ `summer_energy_burden_pct` เพิ่มคีย์ `district_id = 1041` และตรวจคุณภาพผ่าน Pandera Quality Gate → `data/silver/clean_household_survey.parquet` |
| 3 | `02_validate_clean.py` | ทำความสะอาดและตรวจสอบคุณภาพข้อมูลอุณหภูมิและค่าไฟฟ้าด้วย Pandera → Silver Zone |
| 4 | `03_transform.py` | ทำ Spatial Join (GeoPandas) ระหว่างเขตกับสถานีตรวจวัดอากาศ และ Temporal Aggregation (DuckDB) คำนวณค่า CDD สร้างตารางระดับเขต → Gold Zone |
| 5 | `03b_transform_survey_gold.py` | สร้าง Star Schema ระดับครัวเรือน (`fact_household_energy_heat`, `dim_household_housing`, `dim_household_socioeconomic`) พร้อมเชื่อมบริบทเขตหลักสี่/บางเขน → Gold Zone |
| 6 | `04_upload_s3.py` | ซิงก์ไฟล์ Bronze/Silver/Gold (18 ไฟล์) ขึ้น Amazon S3 Data Lake (**Smart Skip:** ข้ามขั้นตอนนี้ให้อัตโนมัติหากรันบนเครื่อง Local โดยไม่มี AWS credentials) |

> สามารถรันบนเครื่อง Local ได้ทันทีโดยไม่ต้องมีบัญชี AWS — ขั้นที่ 6 จะถูกข้ามอัตโนมัติ และผลลัพธ์ทั้งหมดจะถูกสร้างไว้ใน `data/gold/`

## Cloud Pipeline บน AWS (S3 → Lambda → Glue → Athena)

```text
04_upload_s3.py ──► S3: silver/*.parquet, gold/*.parquet
                        │  (S3 ObjectCreated event)
                        ▼
                    AWS Lambda  uheb-lake-organizer
                        │  1) คัดลอกเป็น warehouse/<layer>/<table>/  (1 โฟลเดอร์ = 1 ตาราง)
                        │  2) สั่ง Glue Crawler   3) บันทึก run log ที่ _ops/lambda_runs/
                        ▼
                    AWS Glue Crawler ──► Glue Data Catalog (database: urban_heat_energy, 11 tables)
                        ▼
                    Amazon Athena (SQL ใน cloud/athena/) ──► docs/cloud_evidence/*.csv
```

**ขั้นตอนการรันบน AWS Academy Learner Lab:**
1. กด **Start Lab** → **AWS Details** → **AWS CLI: Show** แล้วคัดลอก Credentials ไปวางใน `~/.aws/credentials` (Windows: `%USERPROFILE%\.aws\credentials`)
2. ตั้งชื่อ S3 Bucket (ตัวพิมพ์เล็กและไม่ซ้ำใคร):
   * Mac / Linux: `export S3_BUCKET_NAME=uheb-datalake-<รหัสสุ่ม>`
   * Windows (PowerShell): `$env:S3_BUCKET_NAME="uheb-datalake-<รหัสสุ่ม>"`
3. สร้าง/อัปเดตทรัพยากรบน AWS (S3 bucket, Glue database + crawler, Lambda function และ S3 trigger ด้วย `LabRole`):
   ```bash
   python scripts/05_setup_aws_cloud.py
   ```
4. อัปโหลด Data Lake ขึ้น S3 (Lambda จะจัดโครงสร้างตารางและสั่ง Glue Crawler ให้อัตโนมัติ):
   ```bash
   python scripts/04_upload_s3.py
   ```
5. Query ข้อมูลผ่าน Amazon Athena และบันทึกผลเป็นหลักฐาน:
   ```bash
   python scripts/06_athena_serving.py
   ```
   * ผลลัพธ์จะบันทึกไว้ที่ `docs/cloud_evidence/*.csv` และ `logs/cloud_serving.log` (จำนวนแถวตรงกับชุดข้อมูลบน Local ทั้ง 11 ตาราง)
   * หากอัปโหลดไฟล์ก่อนตั้งค่า Lambda ให้รัน `python scripts/05_setup_aws_cloud.py --backfill` และอย่าลืมกด **End Lab** หลังใช้งานเสร็จ

## การดูผลลัพธ์และ Visualization (Q1 & Q2)
1. เปิดไฟล์ `docs/role3_deliverables/Role3_Q1_Q2_Analysis.ipynb` หรือ `notebooks/eda_checkpoint.ipynb` ใน VS Code / Jupyter
2. เลือก Kernel เป็น `venv` ที่สร้างไว้ แล้วกด **Run All**
3. ดูไฟล์ตารางสถิติและกราฟสรุปผลสำเร็จรูปได้ที่โฟลเดอร์ `docs/role3_deliverables/` และผลลัพธ์จาก Athena ที่ `docs/cloud_evidence/`

## สรุปผลการศึกษาเบื้องต้น (Key Findings)
* **Q1 (กายภาพที่อยู่อาศัย vs สุขภาพ):** บ้านที่ระบายอากาศไม่ดีมีค่าเฉลี่ยผลกระทบสุขภาพสูงกว่าบ้านที่ระบายอากาศดี (1.61 vs 1.13 คะแนน) แต่ยังไม่ถึงนัยสำคัญทางสถิติ (`p = 0.129`) เนื่องจากข้อจำกัดด้านขนาดกลุ่มตัวอย่าง (`n = 88` และกลุ่มย่อยบางประเภทมีจำนวนน้อย เช่น หลังคาคอนกรีต `n = 4`) ขณะที่ตัวแปรร่มเงารอบบ้านพบความแตกต่างระหว่างกลุ่ม (`p = 0.034`) ในลักษณะไม่เป็นเส้นตรง
* **Q2 (รายได้ vs ภาระค่าไฟและการรับมือ):** ระดับรายได้มีความสัมพันธ์ผกผันกับภาระค่าไฟหน้าร้อนอย่างมีนัยสำคัญทางสถิติ (`Spearman rho = -0.852, p < 0.001`) โดยกลุ่มรายได้ต่ำกว่า 5,000 บาท/เดือน มีภาระค่าไฟเฉลี่ยสูงถึง **53.3%** ของรายได้ เทียบกับ **4.5%** ในกลุ่มรายได้มากกว่า 50,000 บาท/เดือน และครัวเรือนที่ต้องลดใช้ไฟฟ้าเพราะค่าไฟแพงมีภาระค่าไฟเฉลี่ยสูงกว่ากลุ่มที่ไม่เคยลดอย่างชัดเจน (28.0% vs 14.6%, `p = 0.0037`)

## สมาชิกกลุ่มและบทบาทความรับผิดชอบ (Team Members)
* **เศรษฐยศ ปั้นทอง (6709650664)** — *Ingestion & Data Quality:* พัฒนาสคริปต์นำเข้าและทำความสะอาดแบบสำรวจ (`01_ingest_validate_survey.py`), คำนวณตัวชี้วัด `summer_energy_burden_pct`, ออกแบบ Pandera Quality Gate, ตัวรันหลัก `run_pipeline.py` และสถาปัตยกรรม v3
* **เฉลิมวงศ์ จันทสุวรรณโณ** — *Gold Modeling & AWS Storage:* พัฒนา `02_validate_clean.py`, ออกแบบ Star Schema ระดับครัวเรือน (`03b_transform_survey_gold.py`), ระบบซิงก์ S3 พร้อม Smart Skip (`04_upload_s3.py`) และสถาปัตยกรรม v4
* **บูรพา จินดาเลิศ** — *Analytics & Evidence:* วิเคราะห์ข้อมูลเชิงสำรวจ (EDA), ทดสอบสมมติฐานทางสถิติและสร้างกราฟสรุปผล Q1–Q2 (`Role3_Q1_Q2_Analysis.ipynb`)
* **ปุณยนุช แซ่แจ้ง** — *Cloud Compute & Report Editor:* พัฒนา `01_ingest.py`, `03_transform.py`, ระบบ Serverless บน AWS (Lambda, Glue, Athena: `05`–`06`), ปรับปรุง Reproducibility และเรียบเรียงรายงานฉบับสมบูรณ์
