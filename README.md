# CP352005 Computer Networks 🌐

Repository สำหรับจัดเก็บงานที่ได้รับมอบหมาย งานปฏิบัติการ และหลักฐานการเรียนรู้ในรายวิชา CP352005 Computer Networks

## 👤 Student Information

| รายการ | ข้อมูล |
|---|---|
| ชื่อ - นามสกุล | นายจักรกฤษณ์ แสนตา |
| รหัสนักศึกษา | 683380067-3 |
| กลุ่มเรียน (Section) | Section 1 |
| อีเมลมหาวิทยาลัย | chakkit.s@kkumail.com |

---

## 📂 Repository Structure

```text
CP352005_683380067-3/
├── ASSIGNMENTS/
│   ├── ASS01/
│   │   └── .gitkeep
│   │   └── W01-ASS01 | Personal Essay.pdf
│   ├── ASS02/
│   │   ├── CP352005_ASS02.pdf
│   │   └── Week1_Sample1.pkt
│   │   └── W01-ASS02 Sample Topology & Observations.pdf
│   └── ASS03/
│       └── .gitkeep
├── LABORATORY/
│   ├── LAB01/
│   │   └── .gitkeep
│   └── LAB02/
│       └── .gitkeep
├── CERTIFICATE/
│   └── CCNA_Enterprise_Networking_Security_and_Automation.pdf
├── .gitignore
└── README.md
```

> หมายเหตุ: โครงสร้างข้างต้นเป็นตัวอย่างสำหรับจัดระเบียบ Repository สามารถเพิ่มหรือลบไฟล์และโฟลเดอร์ให้ตรงกับงานที่ได้รับมอบหมายจริงได้

### Directory Description

| Directory | Description |
|---|---|
| `ASSIGNMENTS/` | จัดเก็บงานการบ้านและงานที่ได้รับมอบหมาย |
| `LABORATORY/` | จัดเก็บไฟล์งานปฏิบัติการและผลการทดลอง |
| `CERTIFICATE/` | จัดเก็บใบประกาศนียบัตรและหลักฐานการผ่านหลักสูตร |
| `.gitignore` | กำหนดไฟล์และโฟลเดอร์ที่ไม่ต้องการให้ Git ติดตาม |
| `README.md` | แสดงข้อมูลนักศึกษา โครงสร้าง Repository และสถานะการส่งงาน |

ภายใน `ASSIGNMENTS/` และ `LABORATORY/` ให้แยกโฟลเดอร์ตามรหัสงาน เช่น `ASS01/`, `ASS02/`, `LAB01/` เพื่อให้สามารถค้นหาและตรวจสอบไฟล์ได้สะดวก

ไฟล์ `.gitkeep` ใช้สำหรับเก็บโฟลเดอร์ที่ยังไม่มีไฟล์งาน เนื่องจาก Git ไม่ติดตามโฟลเดอร์ว่างโดยตรง

---

## 📋 Submission Tracking

ตารางด้านล่างใช้สำหรับติดตามความคืบหน้าและสถานะการส่งงาน โดยควรปรับปรุงข้อมูลให้ตรงกับการดำเนินงานจริง

### 1. Assignments

| Assignment | Topic | Required Files | Status | Repository Link |
|---|---|---|---|---|
| ASS01 | Introduction to Network Topology | PDF / PKT | 🟢 Completed | [View ASS01](ASSIGNMENTS/ASS01/W01-ASS01  Personal Essay.pdf) |
| ASS02 | Subnetting & Router Configuration | PDF / PKT | 🟢 Completed | [View ASS02](ASSIGNMENTS/ASS02/) |
| ASS03 | Switching & VLANs | PDF / PKT | ⚪ Not Started | [View ASS03](ASSIGNMENTS/ASS03/) |

### 2. Laboratory

| Laboratory | Topic | Required Files | Status | Repository Link |
|---|---|---|---|---|
| LAB01 | Basic Packet Tracer & Cable Types | PKT / Report | 🟡 In Progress | [View LAB01](LABORATORY/LAB01/) |
| LAB02 | IP Addressing & Configuration | PKT / Report | ⚪ Not Started | [View LAB02](LABORATORY/LAB02/) |

### 3. Certificates

| No. | Course / Certificate | Issuing Institution | Status | Document |
|---|---|---|---|---|
| 1 | CCNA: Enterprise Networking, Security, and Automation | Cisco Networking Academy | 🟢 Completed | [View Certificate](CERTIFICATE/) |

### Status Legend

- 🟢 **Completed:** ดำเนินการและส่งงานเรียบร้อยแล้ว
- 🟡 **In Progress:** อยู่ระหว่างดำเนินการ
- ⚪ **Not Started:** ยังไม่ได้เริ่มดำเนินการ

> สถานะในตารางเป็นข้อมูลตัวอย่างจาก Template เดิม ควรตรวจสอบและแก้ไขให้ตรงกับสถานะจริงก่อนเผยแพร่ Repository

---

## 🚀 Guidelines for Students

### 1. Repository Naming

ตั้งชื่อ Repository ตามรูปแบบที่รายวิชากำหนด

```text
CP352005_<Student-ID>
```

ตัวอย่าง:

```text
CP352005_683380067-3
```

กำหนด Repository Visibility เป็น `Public` เฉพาะเมื่อเป็นไปตามข้อกำหนดของรายวิชาและไม่มีข้อมูลส่วนบุคคลหรือข้อมูลที่ไม่ควรเผยแพร่

### 2. File and Directory Naming

ควรตั้งชื่อไฟล์และโฟลเดอร์ด้วยภาษาอังกฤษ ตัวเลข และเครื่องหมายขีดกลาง (`-`) หรือขีดล่าง (`_`) เพื่อให้ง่ายต่อการจัดการและใช้งานร่วมกับ Git

ตัวอย่างชื่อไฟล์ที่แนะนำ:

```text
CP352005_ASS02_Report.pdf
CP352005_ASS02_Topology.pkt
CP352005_LAB01_Report.pdf
```

หลีกเลี่ยงการใช้ชื่อไฟล์ที่ไม่สื่อความหมาย เช่น:

```text
งาน1.pkt
งานใหม่(1).pdf
final_final_v2.pdf
```

### 3. Basic Git Commands

#### Clone Repository

ดาวน์โหลด Repository ของตนเองลงในเครื่อง

```bash
git clone https://github.com/<your-username>/CP352005_<your-student-id>.git
```

เข้าสู่โฟลเดอร์ Repository

```bash
cd CP352005_<your-student-id>
```

#### Add and Commit Files

นำไฟล์งานไปวางในโฟลเดอร์ที่ถูกต้อง จากนั้นตรวจสอบสถานะ

```bash
git status
```

เพิ่มไฟล์เข้าสู่ Staging Area

```bash
git add .
```

บันทึกการเปลี่ยนแปลง

```bash
git commit -m "Submit Assignment 02"
```

#### Push to GitHub

อัปโหลดงานไปยัง GitHub

```bash
git push origin main
```

> หาก Repository ใช้ Branch อื่น ให้เปลี่ยน `main` เป็นชื่อ Branch ที่ใช้งานจริง

### 4. Academic Integrity

- งานทุกชิ้นต้องเป็นผลงานของตนเองหรือเป็นไปตามข้อกำหนดของงานกลุ่ม
- ห้ามคัดลอกไฟล์ Packet Tracer (`.pkt`) รายงาน หรือผลงานของผู้อื่นโดยไม่ได้รับอนุญาต
- ควรตรวจสอบความถูกต้องของไฟล์และข้อมูลก่อนส่งงาน
- กำหนดส่งและเกณฑ์การตรวจสอบให้ยึดตามประกาศของผู้สอนเป็นหลัก

**Deadline:** ควรตรวจสอบเวลาส่งงานจากประกาศรายวิชาโดยตรง ไม่ควรใช้ Timestamp ของ Git Commit เป็นเกณฑ์ตัดสินเพียงอย่างเดียว เว้นแต่ผู้สอนกำหนดไว้ชัดเจน

---

## 📞 Contact & Support

หากพบปัญหาในการส่งงานหรือมีข้อสงสัยเกี่ยวกับเนื้อหารายวิชา สามารถติดต่อผ่านช่องทางดังต่อไปนี้

- **Teaching Assistant (TA):** TA ประจำรายวิชา CP352005
- **Course Communication:** MS Teams / Google Classroom ประจำรายวิชา
- **Institution:** College of Computing, Khon Kaen University

---
