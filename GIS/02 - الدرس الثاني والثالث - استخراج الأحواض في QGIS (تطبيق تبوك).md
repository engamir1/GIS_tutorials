---
tags:
  - QGIS
  - GIS
  - DEM
  - Watershed
  - تبوك
---

# 🗺️ الدرس الثاني والثالث: استخراج الأحواض المائية في `QGIS` (تطبيق تبوك)

العودة إلى: [[00 - الفهرس الرئيسي (MOC - السيول والهيدرولوجيا)]] | التالي: [[03 - المرحلة الثانية - النمذجة الهيدرولوجية في HEC-HMS]]

---

## 1. وظيفة `QGIS` في مشاريع السيول
`QGIS` هو **"العين والمسّاح"** للمشروع:
- يستخرج التضاريس والأودية وحدود الأحواض المائية (`Watershed`).
- يحسب أرقام الحوض (`A, L, S, Tc, CN`) لتغذية `HEC-HMS`.
- في نهاية المشروع، يُخرج خرائط الغمر والخطورة النهائية فوق صور الأقمار الصناعية.

---

## 2. الخطوات العملية الـ 6 بالترتيب في `QGIS`

```mermaid
flowchart LR
    A["(1) OpenTopography<br/>تحميل DEM"] --> B["(2) Warp (Reproject)<br/>UTM 37N + Bilinear"]
    B --> C["(3) r.fill.dir<br/>Fill Sinks"]
    C --> D["(4) r.watershed<br/>D8 + Streams"]
    D --> E["(5) r.water.outlet<br/>رسم الحوض"]
    E --> F["(6) r.to.vect<br/>تحويل لمضلع"]
```

### الخطوة 1: تحميل `DEM` وحفظه بشكل دائم
1. تثبيت إضافة **`OpenTopography DEM Downloader`** من `Plugins → Manage and Install Plugins`.
2. اختيار **`COP30 (Copernicus 30m)`** و `Use Current Map Canvas Extent`.
3. حفظ الطبقة المؤقتة بشكل دائم: كليك يمين على الطبقة ← `Export → Save As...` ← `GeoTIFF` (`tabuk_dem_raw.tif`).

### الخطوة 2: التحويل للنظام المتري (`Warp / Reproject`)
- القائمة: `Raster → Projections → Warp (Reproject)`.
- `Target CRS`: **`EPSG:32637`** (`WGS 84 / UTM zone 37N` لمنطقة تبوك).
- `Resampling method`: **`Bilinear`** *(مهم لملفات الارتفاعات)*.
- > ⚠️ **تنبيه:** لا تستخدم `Assign Projection` لأنه يغير الاسم فقط ولا يحول الإحداثيات!

### الخطوة 3: ملء المنخفضات الوهمية (`r.fill.dir`)
- من `Processing Toolbox` (`Ctrl+Alt+T`) ← `GRASS → Raster → r.fill.dir`.
- المدخل: `tabuk_dem_utm37n.tif` ← المخرج: `tabuk_filled.tif`.
- **الهدف:** إغلاق الحفر الرقمية الوهمية حتى يستمر جريان السيل حتى المخرج.

### الخطوة 4: استخراج اتجاه الجريان وشبكة الأودية (`r.watershed`)
- المدخل: `tabuk_filled.tif`.
- `Minimum size of exterior watershed basin`: **`2000`**.
- تفعيل **`Enable Single Flow Direction (D8) flow` (`-s`)** ✅.
- المخرجات المهمة: `Drainage direction` (`tabuk_flow_dir.tif`) و `Stream segments` (`tabuk_streams.tif`).

### الخطوة 5: استخراج حدود الحوض المائي (`r.water.outlet`)
- > ⚠️ **قاعدة ذهبية:** تأكد أن **`Project CRS`** (أسفل يمين `QGIS`) مطابق للطبقة (`EPSG:32637`) قبل النقر!
- المدخل: `Drainage direction`.
- `Coordinates of outlet point`: النقر مباشرة فوق بكسل من مجرى الوادي (`270225.13, 3143111.54`).
- المخرج: `tabuk_basin_v2.tif`.

### الخطوة 6: التحويل لمضلع (`r.to.vect`)
- `Input raster layer`: `tabuk_basin_v2.tif` | `Feature type`: **`area`** ← المخرج: `tabuk_basin.gpkg`.

---

## 3. الترتيب الاحترافي للطبقات (`Layers`) من الأعلى للأسفل
1. **`tabuk_basin.gpkg`** (إطار أحمر بدون تعبئة داخلية `No Brush`).
2. **`tabuk_streams.tif`** (لون أزرق للأودية).
3. **`tabuk_filled.tif`** (تدرج لوني أو `Hillshade` بشفافية `60%`).
4. **`OpenStreetMap`** (في الأسفل كخلفية).

---

## 4. نتائج حوض تبوك المستخرج
- **المساحة ($A$):** `926.19 km²`
- **المناسيب:** من `1,256.7 m` إلى `771.5 m` ($\Delta H = 485.2\text{ m}$)
- **طول المجرى ($L$):** `73.8 km` | **الميل ($S$):** `0.0066`
- **زمن التركيز ($T_c$):** `12.6 hr` | **زمن التأخير ($T_{lag}$):** `454 min`

---

## 5. الدليل التفصيلي الكامل لمراحل العمل في `QGIS` (قبل وبعد `HEC-HMS` و `HEC-RAS`)

```mermaid
flowchart TD
    Q1["(1) تجهيز DEM متري<br/>OpenTopography + Warp UTM 37N"] --> Q2["(2) استخراج الحوض والأودية<br/>r.fill.dir + r.watershed + r.water.outlet"]
    Q2 --> Q3["(3) حساب أرقام HEC-HMS<br/>Area + Zonal Stats + Tc & Tlag"]
    Q3 --> Q4["(4) تجهيز ملفات HEC-RAS و Civil 3D<br/>GeoTIFF + 3D Contours DXF"]
    Q4 --> Q5["(5) ما بعد HEC-RAS<br/>استيراد Depth & Velocity وتصنيف الخطورة"]
    Q5 --> Q6["(6) الإخراج النهائي للتقرير<br/>Print Layout + مفتاح الألوان + PDF"]
```

### المرحلة (1): تجهيز الـ `DEM` المتري (قبل `HEC-HMS` و `HEC-RAS`)
1. افتح `QGIS` ← أضف خلفية `OpenStreetMap` أو `Google Satellite` من لوحة `Browser → XYZ Tiles`.
2. `Raster → OpenTopography DEM Downloader` ← اختر `COP30` + `Use Current Map Canvas Extent` ← احفظه (`Export → Save As...`) باسم `tabuk_dem_raw.tif`.
3. `Raster → Projections → Warp (Reproject)` ← `Target CRS: EPSG:32637` + `Resampling: Bilinear` ← `tabuk_dem_utm37n.tif`.
4. وحد `Project CRS` (أسفل يمين `QGIS`) إلى **`EPSG:32637`**.

### المرحلة (2): استخراج الأودية وحدود الحوض المائي
1. `Processing Toolbox` (`Ctrl+Alt+T`) ← **`r.fill.dir`** ← المدخل `tabuk_dem_utm37n.tif` ← المخرج `tabuk_filled.tif`.
2. **`r.watershed`** ← المدخل `tabuk_filled.tif` ← `Threshold = 2000` ← فعّل `-s (D8)` ← احفظ `Drainage direction` (`tabuk_flow_dir.tif`) و `Stream segments` (`tabuk_streams.tif`).
3. **`r.water.outlet`** ← المدخل `tabuk_flow_dir.tif` ← انقر فوق بكسل من مجرى الوادي ← المخرج `tabuk_basin_v2.tif`.
4. **`r.to.vect`** ← `Feature type: area` ← المخرج `tabuk_basin.gpkg`.

### المرحلة (3): حساب الخصائص الهيدرولوجية (`A, H, L, S, Tc, CN`) لإدخالها في `HEC-HMS`
1. **المساحة ($A$):** كليك يمين على `tabuk_basin.gpkg` ← `Open Attribute Table` ← افتح **`Field Calculator`** ← أنشئ حقلاً جديداً `Area_km2` بالمعادلة: `$area / 1000000`.
2. **المناسيب ($H_{min}, H_{max}, H_{mean}$):** من `Processing Toolbox` ابحث عن **`Zonal Statistics`** ← طبقة المضلع `tabuk_basin.gpkg` وطبقة الارتفاعات `tabuk_filled.tif` ← اختر `Min, Max, Mean` ← `Run`.
3. **طول المجرى ($L$) والميل ($S$):** استخدم أداة القياس (`Measure Line`) على مجرى الوادي الرئيسي (أو حوّل `tabuk_streams.tif` لخطوط عبر `r.to.vect (line)` واقطعها بحدود الحوض عبر `Clip`) ← احسب $S = (H_{max} - H_{min}) / L$ ثم $T_c$ (كيربيتش) و $T_{lag} = 0.6 T_c$.
4. **تقدير `CN`:** أضف طبقة التربة واستخدامات الأراضي (أو افحص صورة القمر الصناعي `Google Satellite` داخل حدود الحوض) واختر قيمة `CN` المناسبة (`80` لأودية تبوك الصحراوية/الصخرية).

### المرحلة (4): تصدير الملفات الهندسية إلى `HEC-RAS` و `AutoCAD / Civil 3D`
1. **إلى `HEC-RAS`:** الملف `tabuk_filled.tif` جاهز مباشرة لإنشاء الـ `Terrain` داخل `RAS Mapper`.
2. **إلى `AutoCAD / Civil 3D` (خطوط الكنتور ثلاثية الأبعاد):**
   - `Raster → Extraction → Contour` ← المدخل `tabuk_filled.tif` ← `Interval = 50 m` ← فعّل `Produce 3D vector` ← احفظه بصيغة `.dxf` (`tabuk_contours_50m_3d.dxf`).

### المرحلة (5): استيراد نتائج `HEC-RAS` وبناء خريطة الخطورة (`Flood Hazard Map`)
1. اسحب ملفات النتائج المصدّرة من `HEC-RAS` (`Tabuk_MaxDepth_100yr.tif` و `Tabuk_MaxVelocity_100yr.tif`) وأفلتها داخل `QGIS`.
2. **حساب خريطة الخطورة ($D \times V$):** من القائمة العلوية `Raster → Raster Calculator`:
   - اكتب المعادلة: `"Tabuk_MaxDepth_100yr@1" * "Tabuk_MaxVelocity_100yr@1"` ← احفظها باسم `Tabuk_Hazard_100yr.tif`.
3. **تصنيف الألوان (`Symbology`):** دبل كليك على `Tabuk_Hazard_100yr.tif` ← `Singleband pseudocolor` ← `Discrete`:
   - `0 – 0.5`: أخضر (آمن) | `0.5 – 1.5`: أصفر (متوسط) | `> 1.5`: أحمر (خطر مرتفع).
4. **تحديد المباني والطرق المهددة:** أضف طبقة الطرق/المباني فوق خريطة الغمر، أو استخدم `Vector → Geoprocessing Tools → Intersection` بين حدود الغمر وطبقة المباني لحصر العقارات المهددة بالعدد!

### المرحلة (6): الإخراج النهائي ولوحة التقرير الهندسي (`Print Layout`)
1. اضغط **`Ctrl + P`** (`Project → New Print Layout`) ← سمِّ اللوحة `Tabuk_Flood_Hazard_Map`.
2. أضف العناصر الهندسية الرسمية من الشريط الجانبي:
   - **`Add Map`** (خريطة الغمر والخطورة فوق القمر الصناعي).
   - **`Add Legend`** (مفتاح الألوان والأعماق).
   - **`Add Scale Bar`** (مقياس الرسم المتري) + **`Add North Arrow`** (اتجاه الشمال).
   - **`Add Label`** (عنوان اللوحة + جدول أرقام الحوض: $A = 926.19\text{ km}^2$، $Q_{100} = 508.37\text{ m}^3/\text{s}$).
3. `Layout → Export as PDF` (أو `Export as Image` بدقة `300 DPI`) لإرفاقها مباشرة في التقرير الهندسي النهائي!

---

## 🔗 المصادر والأدوات التفاعلية
- توثيق `GRASS GIS` (`r.fill.dir`, `r.watershed`, `r.water.outlet`): https://grass.osgeo.org/grass-stable/manuals/
- 🗺️ [فتح محاكي تحويل الـ DEM إلى أودية وحوض مائي](file:///d:/dev/GIS/interactive_charts/dem_watershed_sim.html)
