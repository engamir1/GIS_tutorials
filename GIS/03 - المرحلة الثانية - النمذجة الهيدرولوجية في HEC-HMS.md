---
tags:
  - HEC-HMS
  - WMS
  - هيدرولوجيا
  - تبوك
---

# 💧 المرحلة الثانية: النمذجة الهيدرولوجية في `HEC-HMS` (تطبيق تبوك)

العودة إلى: [[00 - الفهرس الرئيسي (MOC - السيول والهيدرولوجيا)]] | السابق: [[02 - الدرس الثاني والثالث - استخراج الأحواض في QGIS (تطبيق تبوك)]]

---

## 1. التحميل والتثبيت (مجاني 100%)
- **المصدر الرسمي (`USACE`):** https://www.hec.usace.army.mil/software/hec-hms/downloads.aspx
- إنشاء مشروع جديد: `File → New...` ← الاسم: `Tabuk_Flood` ← الوحدات: **`Metric`**.

---

## 2. المكونات الأربعة لأي مشروع `HEC-HMS`

```mermaid
flowchart LR
    M1["(1) Basin Model<br/>A=926.19 km²<br/>CN=80 • Lag=454m"] --> RUN["(4) Simulation Run<br/>Compute"]
    M2["(2) Meteorologic Model<br/>SCS Storm Type II<br/>Depth=68 mm (100yr)"] --> RUN
    M3["(3) Control Specs<br/>72 hr • كل 15 min"] --> RUN
    RUN --> OUT["Hydrograph:<br/>Qp (m³/s) & V (m³)"]
```

### 1️⃣ `Basin Model` (`Tabuk_Basin`)
- أضف عنصر `Subbasin-1` وأدخل:
  - `Area (KM2)`: **`926.19`**
  - `Loss Method`: **`SCS Curve Number`** ← `CN = 80`، `Impervious = 0%`
  - `Transform Method`: **`SCS Unit Hydrograph`** ← `Lag Time = 454 min`
  - `Baseflow Method`: **`--None--`**

### 2️⃣ `Meteorologic Model` (`Storm_100yr`)
- `Precipitation`: **`SCS Storm`**
- تبويب `Basins`: اجعل `Include Subbasins = Yes`.
- `Storm Type`: **`Type II`** (العواصف الصحراوية الشديدة).
- `Storm Depth (MM)`: **`68 mm`** (تقديري لـ 100 سنة في تبوك — وفي المشاريع الرسمية يُؤخذ من منحنيات `IDF` للمركز الوطني للأرصاد `NCM`).

### 3️⃣ `Control Specifications` (`Run_72hr`)
- المدة: **72 ساعة (3 أيام)** (مثلاً من `01Jan2026 00:00` إلى `04Jan2026 00:00`).
- `Time Interval`: **`15 Minutes`**.

### 4️⃣ `Simulation Run`
- `Compute → Create Compute → Simulation Run...` ← اربط المكونات الثلاثة ← اضغط **`Compute`**.
- كليك يمين على `Subbasin-1` ← `View Results → Graph` و `Summary Table` لقراءة **$Q_p$** و **$V$**.

---

## 🔗 المصادر
- دليل مستخدم `HEC-HMS` الرسمي (`USACE`): https://www.hec.usace.army.mil/confluence/hmsdocs/hmsum/latest
