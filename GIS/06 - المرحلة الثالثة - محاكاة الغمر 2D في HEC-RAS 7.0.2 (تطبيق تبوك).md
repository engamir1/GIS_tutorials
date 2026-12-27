---
tags:
  - HEC-RAS
  - 2D-Modeling
  - RAS-Mapper
  - خرائط-الغمر
  - تبوك
---

# 🌊 المرحلة الثالثة: محاكاة الغمر ثنائي الأبعاد (`2D`) في `HEC-RAS 7.0.2` (تطبيق تبوك)

العودة إلى: [[00 - الفهرس الرئيسي (MOC - السيول والهيدرولوجيا)]] | السابق: [[03 - المرحلة الثانية - النمذجة الهيدرولوجية في HEC-HMS]]

---

## 1. الملفات الجاهزة للربط المباشر في `HEC-RAS 7.0.2`
- **مجلد المشروع:** `D:\dev\GIS\Tabuk_RAS\`
- **ملف نظام الإحداثيات (`UTM Zone 37N`):** `D:\dev\GIS\Tabuk_RAS\UTM_37N.prj`
- **نموذج الارتفاعات (`Terrain`):** `D:\dev\GIS\tabuk_filled.tif`
- **هيدروجراف السيل الحقيقي من `HEC-HMS 4.14` (`508.37 m³/s`):** `D:\dev\GIS\Tabuk_HMS\Tabuk_HMS.dss`
  - المسار داخل الـ DSS: `//Tabuk_Outlet/FLOW//15MIN/RUN:Run_100yr/`

---

## 2. خطوات بناء وتشغيل محاكاة الغمر `2D` خطوة بخطوة

```mermaid
flowchart LR
    A["(1) إنشاء مشروع متري<br/>Tabuk_RAS (SI Units)"] --> B["(2) RAS Mapper<br/>ضبط UTM_37N.prj<br/>+ استيراد tabuk_filled.tif"]
    B --> C["(3) رسم 2D Flow Area<br/>شبكة Mesh 50m×50m<br/>+ حدود الدخول والخروج"]
    C --> D["(4) ربط هيدروجراف HEC-HMS<br/>Tabuk_HMS.dss (508.37 m³/s)"]
    D --> E["(5) تشغيل المحاكاة<br/>خرائط Depth & Velocity"]
```

### الخطوة (1): إنشاء المشروع وضبط الوحدات المترية
1. في `HEC-RAS`: `Options` ← `Unit System (US Customary/SI)` ← اختر **`System International (Metric System)`** ← `OK`.
2. `File` ← `New Project...` ← احفظه داخل `D:\dev\GIS\Tabuk_RAS\` باسم **`Tabuk_2D.prj`**.

### الخطوة (2): إدخال التضاريس في `RAS Mapper`
1. اضغط أيقونة **`RAS Mapper`** من الشريط العلوي.
2. من القائمة: `Project` ← **`Set Projection...`** ← اختر ملف **`D:\dev\GIS\Tabuk_RAS\UTM_37N.prj`** ← `OK`.
3. كليك يمين على **`Terrains`** (في القائمة اليسرى) ← `Create a New RAS Terrain`:
   - اضغط زر **`+`** واختر **`D:\dev\GIS\tabuk_filled.tif`** ← اضغط **`Create`**.
4. *(اختياري ومفيد جداً)* كليك يمين على **`Map Layers`** ← `Add Web Imagery` ← اختر **`Google Satellite`** لترى الوادي فوق صور الأقمار الصناعية!

### الخطوة (3): رسم منطقة السريان `2D` (`Geometry`)
1. كليك يمين على **`Geometries`** ← `Add New Geometry` ← سمّها **`Tabuk_2D_Geom`**.
2. افتح `Tabuk_2D_Geom` ← كليك يمين على **`2D Flow Areas`** ← **`Edit Geometry`**.
3. اختر **`Perimeters`** وارسم مضلعاً يغطي منطقة **مخرج الوادي والمجرى الرئيسي** (مثلاً بطول `5–10 km` حول المخرج).
4. اضغط على **`2D Flow Area`** ← `Edit 2D Flow Area Properties`:
   - اضبط حجم الخلية (`DX / DY`) على **`50 m`** (لسرعة الحساب في التجربة الأولى) ← اضغط **`Generate Computation Points`**.
5. ارسم خطّي الحدود (`Boundary Condition Lines`):
   - خط عند **المدخل العلوي للوادي (`Inflow_100yr`)**.
   - خط عند **المخرج السفلي (`Outflow_Normal`)**.
6. كليك يمين على `Tabuk_2D_Geom` ← **`Stop Editing`** ← `Yes` للحفظ.

### الخطوة (4): ربط هيدروجراف `HEC-HMS` (`Unsteady Flow Data`)
1. ارجع لنافذة `HEC-RAS` الرئيسية ← اضغط أيقونة **`Unsteady Flow Data`**.
2. عند **`Inflow_100yr`**: اختر **`Flow Hydrograph`** ← فعّل **`Use DSS`** ← اختر ملف **`D:\dev\GIS\Tabuk_HMS\Tabuk_HMS.dss`** ← اختر المسار **`//Tabuk_Outlet/FLOW//15MIN/RUN:Run_100yr/`** ← `Energy Slope = 0.0066`.
3. عند **`Outflow_Normal`**: اختر **`Normal Depth`** ← `Friction Slope = 0.0066`.
4. احفظ الملف (`File → Save Unsteady Flow Data`).

### الخطوة (5): تشغيل المحاكاة ومشاهدة السيل يتحرك!
1. اضغط أيقونة **`Unsteady Flow Analysis`** (أيقونة الشخص الذي يجري 🏃).
2. فعّل: `Geometry Preprocessor` + `Unsteady Flow Simulation` + `Post Processor`.
3. اضبط الوقت ليطابق `HEC-HMS`: من **`01Jan2026 00:00`** إلى **`04Jan2026 00:00`**، و `Computation Interval = 1 Minute`.
4. اضغط **`Compute`**!
5. بعد الانتهاء، افتح **`RAS Mapper`** ← `Results` ← فعّل **`Depth`** و **`Velocity`** واضغط زر التشغيل ▶️ لتشاهد **السيل وهو يتدفق فعلياً فوق وادي تبوك**!

---

## 3. التفاصيل الهندسية الدقيقة لخطوات `HEC-RAS` حتى الإخراج النهائي (الخطوات 6 → 8)

### الخطوة (6): ضبط معامل الخشونة (`Manning's n`)
- في `RAS Mapper` ← كليك يمين على `Map Layers` ← `Create a New RAS Layer → Land Cover` (أو ضبط القيمة الافتراضية داخل خصائص `2D Flow Area`):
  - **بطن الوادي الطبيعي (رمل وحصى وصخور):** `n = 0.035`
  - **مناطق عمرانية / مباني:** `n = 0.08 – 0.12`
  - **قناة خرسانية مبطّنة (عند تصميم الحماية):** `n = 0.015`

### الخطوة (7): قراءة وتحليل النتائج (`Depth` • `Velocity` • `Hazard`)
بعد اكتمال المحاكاة (`Compute`)، افحص المخرجات الأربعة الذهبية في `Results`:
1. **`Depth (Max)` (أقصى عمق للمياه بالمتر):** أين سيصل ارتفاع الماء؟ (مثلاً > `0.5 m` خطير على السيارات، > `1.0 m` خطير على المباني).
2. **`Velocity (Max)` (أقصى سرعة بالمتر/ثانية):** السرعة > `2.0 m/s` تسبب نحراً وتجرف السيارات.
3. **`Depth × Velocity` (خريطة الخطورة `Hazard Map`):** المعيار الهندسي المعتمد لتصنيف المناطق إلى:
   - 🟢 **آمن (`Low Hazard`):** $D \times V < 0.5\text{ m}^2/\text{s}$
   - 🟡 **متوسط (`Medium`):** $0.5 \le D \times V < 1.5\text{ m}^2/\text{s}$
   - 🔴 **خطر مرتفع جداً (`High Hazard`):** $D \times V \ge 1.5\text{ m}^2/\text{s}$ (ممنوع البناء فيه دون أعمال حماية!).
4. **`Profile Lines` (مقاطع فحص):** ارسم خطاً عرضياً عبر الوادي ← كليك يمين ← `Plot Time Series → Flow` لتتأكد أن التصرف المار يطابق **`508.37 m³/s`**.

### الخطوة (8): التصدير والإخراج النهائي للتقرير الهندسي (`QGIS` & `Civil 3D`)
1. في `RAS Mapper`، كليك يمين على طبقة **`Depth (Max)`** ← **`Export Layer → Export Raster (GeoTIFF)`** ← احفظها باسم `D:\dev\GIS\Tabuk_RAS\Tabuk_MaxDepth_100yr.tif`.
2. كرر نفس التصدير لطبقة **`Velocity (Max)`** و **`Inundation Boundary` (حدود الغمر كـ `Shapefile / GeoPackage`)**.
3. افتح هذه الملفات داخل **`QGIS`** فوق صور الأقمار الصناعية وطبقة الطرق والمباني ← أنشئ لوحة طباعة (`Print Layout`) بمقياس رسم ومفتاح ألوان (`Legend`) لتكون **اللوحة الرسمية لتقرير دراسة السيول**!
4. **اختبار منشأ الحماية (قبل وبعد):** أضف قناة الحماية (بتعديل التضاريس `Terrain Modification` بعمق `3.5 m` وعرض `35 m`) أو العبّارة (`SA/2D Area Connection → Culvert`) وأعد تشغيل `Compute` لتُثبت للعميل بالأدلة البصرية أن **المنطقة السكنية أصبحت جافة وآمنة 100%**!

---

## 4. دليل النقرات السريع بالترتيب (Click-by-Click Checklist)
- [ ] **إنشاء المشروع:** `Options → Unit System → Metric (SI)` ثم `File → New Project` ← `D:\dev\GIS\Tabuk_RAS\Tabuk_2D.prj`.
- [ ] **التضاريس:** افتح `RAS Mapper` ← `Project → Set Projection` ← `UTM_37N.prj` ← `Project → Create New RAS Terrain` ← أضف `tabuk_filled.tif` ← `Create`.
- [ ] **رسم الشبكة:** كليك يمين على `Geometries` ← `Add New Geometry` ← `Edit Geometry` ← `2D Flow Areas → Perimeters` (ارسم المضلع ودبل كليك للإنهاء) ← اضبط `Cell Size = 50 m` ← `Generate Computation Points`.
- [ ] **الحدود:** داخل نفس وضع التعديل، اختر `Boundary Condition Lines` ← ارسم خط دخول `Inflow_100yr` وخط خروج `Outflow_Normal` ← كليك يمين على `Geometries` ← `Stop Editing → Yes`.
- [ ] **ربط التدفق:** في النافذة الرئيسية `Edit → Unsteady Flow Data` ← `Inflow_100yr → Flow Hydrograph → Use DSS` ← `Tabuk_HMS.dss` (`//Tabuk_Outlet/FLOW//15MIN/RUN:Run_100yr/`) وميل `0.0066` ← `Outflow_Normal → Normal Depth (0.0066)` ← `Save`.
- [ ] **التشغيل والنتائج:** `Run → Unsteady Flow Analysis` ← الزمن `01Jan2026 00:00` إلى `04Jan2026 00:00` ← `Computation Interval = 1 min` ← `Compute` ← افتح `RAS Mapper → Results` وشغّل `Depth` و `Velocity` ▶️.

---

## 🔗 المصادر
- دليل `HEC-RAS 2D Modeling User's Manual` (`USACE`): https://www.hec.usace.army.mil/confluence/rasdocs/r2dum/latest
