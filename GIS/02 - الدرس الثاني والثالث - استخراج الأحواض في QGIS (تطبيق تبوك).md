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

## 🔗 المصادر
- توثيق `GRASS GIS` (`r.fill.dir`, `r.watershed`, `r.water.outlet`): https://grass.osgeo.org/grass-stable/manuals/
- المحاكي التفاعلي المرفق: `d:\dev\GIS\interactive_charts\dem_watershed_sim.html`.
