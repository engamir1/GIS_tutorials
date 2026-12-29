---
tags:
  - QGIS
  - QGIS_344_LTR
  - تمارين_عملية
  - السيول
  - هيدرولوجيا
  - HEC-HMS
  - HEC-RAS
  - المكتب_الفني
---

# 📚 الدليل العملي الكامل: تمارين وحلول `QGIS 3.44 LTR` للمكتب الفني (25 تمريناً + المرفقات الجاهزة)

> العودة إلى: [[00 - الفهرس الرئيسي (MOC - السيول والهيدرولوجيا)]] | راجع أيضاً: [[04 - مرجع جانبي - نظام الإحداثيات (CRS & UTM & EPSG)]] | [[99 - أسئلة وتنبيهات عملية مهمة (FAQ & Troubleshooting)]]

**مجلد المرفقات الكامل (98 ملفاً مفحوصاً بلا أخطاء):** [QGIS_344_Exercises](file:///d:/dev/GIS/QGIS_344_Exercises)

---

## 🗺️ خريطة الأبواب السبعة ومسار العمل (من الصفر إلى التسليم)

```mermaid
flowchart LR
    C1["الباب 1<br/>الإعداد والـ CRS<br/>(Ex01–Ex03)"] --> C2["الباب 2<br/>المتجهات والجداول<br/>(Ex04–Ex07)"]
    C2 --> C3["الباب 3<br/>DEM والهيدرولوجيا<br/>(Ex08–Ex14)"]
    C3 --> C4["الباب 4<br/>التحليل المكاني<br/>(Ex15–Ex17)"]
    C4 --> C5["الباب 5<br/>اللوحات والأطلس<br/>(Ex18–Ex20)"]
    C5 --> C6["الباب 6<br/>التصدير والتكامل<br/>(Ex21–Ex23)"]
    C6 --> C7["الباب 7<br/>الأتمتة والجودة<br/>(Ex24–Ex25)"]
```

---

## الباب الأول: الإعداد والمراجع المكانية (`Ch01_Setup_CRS`)

### التمرين 01 — مشروع دراسة سيول من الصفر: مجلدات، مرجع مكاني، وحفظ آمن
- **المجلد:** [Ex01_Basin_Study_Start](file:///d:/dev/GIS/QGIS_344_Exercises/Ch01_Setup_CRS/Ex01_Basin_Study_Start) (`dem_30m.tif`, `basin_boundary.shp`, `wadi_lines.shp` — كلها `EPSG:32636`، مساحة الحوض `42.30 km²`).
- **الخطوات الأساسية:**
  1. `Project → New` ← `Project → Properties → CRS` ← اختر `EPSG:32636` (`WGS 84 / UTM zone 36N`) وتأكد أن الوحدة أسفل النافذة `meters`.
  2. أضف `dem_30m.tif` عبر `Add Raster Layer`، وطبقتي `.shp` عبر `Add Vector Layer` (أو اسحب الثلاثة معاً `Drag & Drop`).
  3. افحص مرجع كل طبقة من `Layer Properties → Information`، وقس خطاً عبر `View → Measure → Measure Line` للتأكد أن القياس بالمتر.
  4. نظم المجلدات (`01_input`, `02_work`, `03_layouts`) واحفظ المشروع بصيغة `01_basin_study.qgz`، ثم أغلقه وأعد فتحه للتأكد من عدم ظهور `Handle Unavailable Layers`.

### التمرين 02 — من مسقط المساحة المصرية `Egypt 1907` إلى `UTM 36N` بلا فقد دقة
- **المجلد:** [Ex02_Egypt1907_to_UTM36N](file:///d:/dev/GIS/QGIS_344_Exercises/Ch01_Setup_CRS/Ex02_Egypt1907_to_UTM36N) (`survey_parcels_egy1907.shp` بمرجع `EPSG:22992` + `roads_wgs84.shp` بمرجع `EPSG:4326`).
- **الخطوات الأساسية:**
  1. أضف الطبقتين لمشروع مرجعه `EPSG:32636` وافحص `Layer Properties → Information` (`EPSG:22992` للقطع و `EPSG:4326` للطرق).
  2. راجع إعدادات التحويلات في `Settings → Options → Transformations`.
  3. حوّل طبقة القطع عبر `Vector → Data Management Tools → Reproject layer` إلى `EPSG:32636` مع مراجعة قائمة `Transformation`، واحفظها باسم `parcels_utm36.gpkg`.
  4. حوّل طبقة الطرق بنفس الأداة إلى `EPSG:32636`، ثم قارن `$x` لزاوية قطعة وتحقق من التطابق البصري عند تكبير `1:2,000`.

### التمرين 03 — مشروع واحد لثلاث دول: السعودية والكويت وقطر بلا خلط مراجع
- **المجلد:** [Ex03_GCC_Three_Countries](file:///d:/dev/GIS/QGIS_344_Exercises/Ch01_Setup_CRS/Ex03_GCC_Three_Countries) (`ksa_sites.shp` [`EPSG:20437`]، `kuwait_sites.shp` [`EPSG:31901`]، `qatar_sites.shp` [`EPSG:28600`]).
- **الخطوات الأساسية:**
  1. أنشئ مشروعاً للعرض العام بمرجع `EPSG:4326` وأضف الطبقات الثلاث وسجّل مرجع كل منها.
  2. حوّل كل دولة **على حدة** بـ `Reproject layer` إلى نطاقها المتري: السعودية ← `EPSG:32637` (`ksa_utm37.gpkg`)، الكويت ← `EPSG:32638` (`kwt_utm38.gpkg`)، قطر ← `EPSG:32639` (`qat_utm39.gpkg`).
  3. احسب المسافات على النسخ المترية بالمتر، ثم أنشئ خريطة العرض الموحدة بـ `EPSG:4326` مرفقة بجدول المراجع.

---

## الباب الثاني: المتجهات والجداول (`Ch02_Vectors_Tables`)

### التمرين 04 — ملف `DXF` من المساح إلى `GeoPackage` نظيف قابل للعمل
- **المجلد:** [Ex04_DXF_to_GeoPackage](file:///d:/dev/GIS/QGIS_344_Exercises/Ch02_Vectors_Tables/Ex04_DXF_to_GeoPackage) (`survey_site.dxf` بـ 4 طبقات `PARCELS, ROADS, ELEC, TEXT` في `EPSG:22992` ويحوي عمداً 3 قطع غير مغلقة وقطعتين بتقاطع ذاتي للتدريب + `levels.csv`).
- **الخطوات الأساسية:**
  1. اسحب `survey_site.dxf` إلى `QGIS`، وحدد المرجع `EPSG:22992`، واستورد `PARCELS`, `ROADS`, `ELEC` فقط (بدون `TEXT`).
  2. صدّر كل طبقة إلى حاوية واحدة `site.gpkg` (`Layer → Save As → GeoPackage`).
  3. شغّل `Vector → Geometry Tools → Fix geometries` على طبقة القطع، ثم `Check validity` حتى يصبح عدد الأخطاء صفراً.
  4. أضف حقل مساحة في `Field Calculator` بالتعبير `$area` وقارن المجموع بإجمالي المساحات.

### التمرين 05 — ربط جدول `Excel` بالقطع: مطابقة نظيفة وفحص الفاقد
- **المجلد:** [Ex05_Excel_Join_Parcels](file:///d:/dev/GIS/QGIS_344_Exercises/Ch02_Vectors_Tables/Ex05_Excel_Join_Parcels) (`parcels.gpkg` [186 قطعة، منها 2 بدون `parcel_no`] + `owners.xlsx` و `owners.csv` [186 صفاً، منها 4 مكررة + مسافات زائدة]).
- **الخطوات الأساسية:**
  1. استورد الجدول (`Add Delimited Text Layer` لـ `owners.csv` أو اسحب `owners.xlsx`) وتأكد أن `parcel_no` نوعه `String`.
  2. افحص المسافات الزائدة في `Select by Expression`: `"parcel_no" <> trim("parcel_no")` ونظّفها بـ `trim("parcel_no")`.
  3. افحص الصفوف المكررة (ستجد 4 صفوف مكررة) واحسمها قبل الربط.
  4. نفّذ الربط الدائم عبر `Vector → Data Management Tools → Join attributes by field value` (`one-to-one`) واحفظ الناتج في `site.gpkg` باسم `parcels_owners`.
  5. افحص الفاقد عبر `Select by Expression` بالتعليمة `"owner_name" IS NULL` ووثّق عدد المطابق والفاقد.

### التمرين 06 — مساحات وأطوال موثوقة، وتصنيف وتسميات عربية على الخريطة
- **المجلد:** [Ex06_Areas_Labels_Arabic](file:///d:/dev/GIS/QGIS_344_Exercises/Ch02_Vectors_Tables/Ex06_Areas_Labels_Arabic) (`parcels_owners.gpkg` بمساحة كلية `1,284,300 m²` و 4 أصناف عربية: `سكني، تجاري، زراعي، خدمات`).
- **الخطوات الأساسية:**
  1. أضف الحقول الدائمة بـ `Field Calculator`: `area_m2` (`$area`)، `area_ha` (`"area_m2" / 10000`)، `perimeter_m` (`$perimeter`).
  2. تحقق من المجموع عبر `Vector → Analysis Tools → Basic statistics for fields`.
  3. صنّف الطبقة بـ `Symbology → Categorized` على `land_use` ورتّب الأصناف حسب الأهمية.
  4. فعّل `Labels → Single labels` بالتعبير:
     `"parcel_no" || '\n' || format_number("area_ha", 2) || ' ha'`
     مع تفعيل `Buffer` و `Placement → Avoid collisions`.
  5. استخرج جدول التلخيص عبر `Processing Toolbox → Statistics by categories`.

### التمرين 07 — تحديد الحوض من حدود إدارية: `Clip` و `Dissolve` بلا مساحات مزدوجة
- **المجلد:** [Ex07_Clip_Dissolve_Govs](file:///d:/dev/GIS/QGIS_344_Exercises/Ch02_Vectors_Tables/Ex07_Clip_Dissolve_Govs) (`governorates.gpkg` [3 محافظات متجاورة] + `study_bbox.gpkg` [`42.30 km²`]).
- **الخطوات الأساسية:**
  1. أصلح الهندسة بـ `Fix geometries` وافحصها بـ `Check validity`.
  2. قصّ المحافظات بنطاق الدراسة عبر `Vector → Geoprocessing Tools → Clip` (ينتج 3 صفوف فقط).
  3. احسب `part_m2` (`$area`)، ثم ادمج الأجزاء بـ `Vector → Geoprocessing Tools → Dissolve` (مع فحص `Multipart to single parts` إن لزم).
  4. أعد حساب المساحة النهائية على الناتج المدمج وتأكد أنها تساوي `42.30 km²` بلا تداخل (`Check Geometry`).

---

## الباب الثالث: الهيدرولوجيا والسطح الرقمي (`Ch03_Hydrology_DEM`)

### التمرين 08 — من خطوط الكنتور إلى `DEM` بدقة `5 m` بلا قمم وهمية
- **المجلد:** [Ex08_Contours_to_DEM5m](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex08_Contours_to_DEM5m) (`contours_5m.gpkg` [حقل `ELEV` كل `5 m` من `15` إلى `145 m`] + `basin_boundary.gpkg`).
- **الخطوات الأساسية:**
  1. افحص خلو `ELEV` من القيم الفارغة أو الشاذة (`"ELEV" IS NULL` و `"ELEV" < 0 OR "ELEV" > 200`).
  2. شغّل `Processing Toolbox → Interpolation → TIN interpolation` (حقل `ELEV`، نوع `Linear`، `Pixel size = 5 m`، `Extent = basin_boundary`) واحفظ باسم `dem_5m_raw.tif`.
  3. قصّ السطح على الحوض بـ `Raster → Extraction → Clip raster by mask layer` وعاينه مع `Hillshade` للتأكد من غياب الفراغات والقمم الوهمية.

### التمرين 09 — ملء المنخفضات بأداة `QGIS 3.44` الأصلية: `Fill sinks (Wang & Liu)`
- **المجلد:** [Ex09_Fill_Sinks](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex09_Fill_Sinks) (`dem_5m.tif` يحوي 18 منخفضاً واقعياً بعمق `0.45 – 1.45 m`).
- **الخطوات الأساسية:**
  1. من `Processing Toolbox → Raster terrain analysis → Fill sinks (Wang & Liu)`، اضبط `Minimum slope (degrees) = 0.10` واحفظ الناتج باسم `dem_filled.tif`.
  2. احسب خريطة عمق الملء في `Raster → Raster Calculator`:
     `"dem_filled@1" - "dem_5m@1"` ← احفظها باسم `fill_depth.tif`.
  3. افحص أقصى عمق ملء من `Information` وتأكد أن التغيير محلي عند المنخفضات فقط.

### التمرين 10 — الميل والاتجاه وظلال التضاريس: وحدات صحيحة وخريطة تُقرأ
- **المجلد:** [Ex10_Slope_Aspect_Hillshade](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex10_Slope_Aspect_Hillshade) (`dem_filled.tif`).
- **الخطوات الأساسية:**
  1. شغّل `Raster → Analysis → Slope` بنسبة `1` (متر/متر) مرة بالدرجات (`slope_deg.tif`) ومرة بالنسبة المئوية (`slope_pct.tif`).
  2. شغّل `Raster → Analysis → Aspect` (`aspect.tif`) واعرضه بـ 8 أو 16 فئة اتجاهية.
  3. شغّل `Raster → Analysis → Hillshade` (سمت `300`، ارتفاع `45`) وضعها أسفل الميل مع `Blending mode` لقراءة بصرية واضحة.

### التمرين 11 — اتجاه الجريان والتراكم والأحواض بأداة `GRASS` المدمجة (`r.watershed`)
- **المجلد:** [Ex11_GRASS_Watershed](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex11_GRASS_Watershed) (`dem_filled.tif`).
- **الخطوات الأساسية:**
  1. افتح `GRASS → r.watershed`، المدخل `dem_filled.tif`، `Minimum size of exterior watershed basin = 5000` (أي `0.125 km²` عند دقة `5 m`)، وفعّل `SFD`.
  2. احفظ المخرجات الأربعة: `accumulation`, `drainage`, `basins`, `stream`.
  3. اعرض `accumulation` بمقياس لوغاريتمي (`Logarithmic scale`) لترى شبكة الأودية بوضوح.

### التمرين 12 — شبكة أودية متجهة، أطوال وكثافة تصريف قابلة للقياس
- **المجلد:** [Ex12_Stream_Network_Density](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex12_Stream_Network_Density) (`accumulation.tif`, `streams.tif`, `basin.gpkg`).
- **الخطوات الأساسية:**
  1. استخرج الشبكة بـ `GRASS → r.stream.extract` وحوّلها لخطوط بـ `GRASS → r.to.vect` (`Feature type = line`) باسم `streams_lines`.
  2. قصّ الشبكة على `basin.gpkg` (`Clip`)، أضف حقل `length_m` (`$length`)، واحسب إجمالي الطول بـ `Basic statistics for fields`.
  3. احسب كثافة التصريف:
     $$D_d = \frac{L\ (\text{km})}{A\ (\text{km}^2)}\quad (\text{km/km}^2)$$

### التمرين 13 — حوض عند مخرج محدد: مساحة، ميل، وزمن تركيز
- **المجلد:** [Ex13_Outlet_Subbasin_Tc](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex13_Outlet_Subbasin_Tc) (`dem_filled.tif` + `outlet.gpkg` على الوادي الرئيسي بمساحة حوض متوقعة `12.40 km²`).
- **الخطوات الأساسية:**
  1. شغّل `GRASS → r.water.outlet` باستخدام طبقة `drainage` وإحداثيات نقطة `outlet.gpkg`، ثم حوّل الناتج لمضلع عبر `r.to.vect` (`area`) باسم `basin_outlet`.
  2. احسب المساحة `area_km2` (`$area / 1000000`)، طول المسار الرئيسي `L_m` (`$length`)، والميل $S = \Delta H / L$ (`m/m` وليس نسبة مئوية!).
  3. احسب زمن التركيز بمعادلة كيربتش (`Kirpich`) في `Field Calculator`:
     $$T_c = 0.0195 \cdot L^{0.77} \cdot S^{-0.385}\quad (\text{min})$$

### التمرين 14 — من خريطة `CN` إلى حجم جريان بالـ `SCS-CN` في `Raster Calculator`
- **المجلد:** [Ex14_SCS_CN_Runoff](file:///d:/dev/GIS/QGIS_344_Exercises/Ch03_Hydrology_DEM/Ex14_SCS_CN_Runoff) (`landuse.tif` [1..4] + `soil_group.tif` [1=B, 2=C, 3=D] متطابقتان تماماً + `basin_outlet.gpkg`).
- **الخطوات الأساسية:**
  1. ابنِ خريطة `cn.tif` بتعبير شرطي في `Raster Calculator` وتأكد أن القيم بين `30` و `100`.
  2. احسب أقصى احتجاز `S` بالمليمتر:
     $$S = \frac{25400}{CN} - 254$$
  3. احسب عمق الجريان $Q$ لعاصفة $P = 60\text{ mm}$ مع الشرط الحدي ($Q = 0$ إذا كان $P \le 0.2S$):
     `("60" > 0.2 * "S@1") * ((60 - 0.2 * "S@1")^2 / (60 + 0.8 * "S@1"))`
  4. اقصص `Q` على `basin_outlet.gpkg`، واقرأ المتوسط من `Raster information`، ثم احسب الحجم:
     $$V\ (\text{m}^3) = \frac{Q_{\text{mean}}\ (\text{mm})}{1000} \times A\ (\text{m}^2)$$
  5. كرر لعاصفة `100 mm` وقارن في جدول.

---

## الباب الرابع: التحليل المكاني والخرائط النقطية (`Ch04_Spatial_Raster`)

### التمرين 15 — إحصاءات مناطقية: متوسط الميل والأمطار لكل حوض فرعي
- **المجلد:** [Ex15_Zonal_Statistics](file:///d:/dev/GIS/QGIS_344_Exercises/Ch04_Spatial_Raster/Ex15_Zonal_Statistics) (`sub_basins.gpkg` [6 أحواض] + `slope_deg.tif` + `rain_annual.tif` بدقة `1 km`).
- **الخطوات الأساسية:**
  1. افحص عدم تداخل الأحواض بـ `Fix geometries` و `Check Geometry`.
  2. شغّل `Raster analysis → Zonal statistics` على `slope_deg.tif` ببادئة `slope_` (المتوسط، الأقصى، الانحراف المعياري).
  3. كرر على `rain_annual.tif` ببادئة `rain_`，وافحص خلو الجدول من `IS NULL`، ووثّق فرق الدقة (`5 m` مقابل `1 km`).

### التمرين 16 — خريطة مناطق معرّضة للغرق: تصنيف، تنظيف، ومساحات
- **المجلد:** [Ex16_Flood_Hazard_Map](file:///d:/dev/GIS/QGIS_344_Exercises/Ch04_Spatial_Raster/Ex16_Flood_Hazard_Map) (`flood_depth.tif` [`0 – 3.2 m` مع 400 بكسل منعزل للتدريب] + `basin_outlet.gpkg`).
- **الخطوات الأساسية:**
  1. صنّف الأعماق في `Raster Calculator` إلى 3 فئات (`1`: `0.2–0.5 m`، `2`: `0.5–1.0 m`، `3`: `> 1.0 m`، و `0`: غير معرّض).
  2. نظّف البكسلات المنعزلة بـ `Raster → Analysis → Sieve` بحد أدنى `2` بكسل (`50 m² ÷ 25 m²`).
  3. حوّل الناتج لمضلعات بـ `Polygonize (raster to vector)`، ثم `Fix geometries` + `Delete holes` (`≤ 50 m²`).
  4. احسب المساحة بالهكتار وجمّعها بـ `Statistics by categories` وقارنها بمساحة البكسلات.

### التمرين 17 — سطحان من مصدرين: توحيد المرجع والدقة بلا تشويه
- **المجلد:** [Ex17_Merge_Two_DEMs](file:///d:/dev/GIS/QGIS_344_Exercises/Ch04_Spatial_Raster/Ex17_Merge_Two_DEMs) (`dem_local_5m.tif` [`EPSG:32636`] + `dem_global_30m.tif` [`EPSG:4326` بإزاحة رأسية ~`+0.45 m`]).
- **الخطوات الأساسية:**
  1. حوّل `dem_global_30m.tif` بـ `Warp (reproject)` إلى `EPSG:32636` بطريقة `Bilinear` بدقة مستهدفة `10 m` ونطاق (`Extent`) موحد.
  2. أعد أخذ عينات `dem_local_5m.tif` إلى `10 m` بنفس الـ `Extent` تماماً ليتساوى عدد الصفوف والأعمدة.
  3. احسب فرق الارتفاع في منطقة التداخل بـ `Raster Calculator` قبل الدمج، ثم ادمج السطحين (الأولوية للمحلي والباقي من العالمي) واحفظ باسم `dem_10m_merged.tif`.

---

## الباب الخامس: التخطيط والطباعة (`Ch05_Layouts_Atlas`)

### التمرين 18 — لوحة موقع `A3` بمقياس `1:50,000` وشبكة إحداثيات
- **المجلد:** [Ex18_Layout_A3_Site](file:///d:/dev/GIS/QGIS_344_Exercises/Ch05_Layouts_Atlas/Ex18_Layout_A3_Site) (`hydro.gpkg`, `dem_filled.tif`, `hillshade.tif`).
- **الخطوات:** `New Print Layout (A3 Landscape, 10mm margin)` ← أضف الخريطة (`Scale = 50000` + `Lock layers`) ← شبكة إحداثيات `1000 m` بالمتر (`Decimal`) ← مفتاح عربي ← مقياس رسم `Single Box` ← سهم شمال ← عنوان كامل (المشروع، المقياس، `EPSG:32636`، التاريخ) ← راجع عند `100%`.

### التمرين 19 — لوحة تقرير هيدرولوجي: خريطة ومقطع طولي وجدول في صفحة واحدة
- **المجلد:** [Ex19_Layout_A4_Report](file:///d:/dev/GIS/QGIS_344_Exercises/Ch05_Layouts_Atlas/Ex19_Layout_A4_Report) (`basin_outlet.gpkg` [مجهّز بحقول المساحة والطول والميل وزمن التركيز]، `streams_lines.gpkg` [خط واحد متصل للمقطع]، `dem_filled.tif`).
- **الخطوات:** `A4 Portrait` ← خريطة في الثلث الأعلى ← `Add Elevation Profile` (السطح `dem_filled`، المنحنى `main_channel`) ← `Add Attribute Table` (4–5 أعمدة مختارة فقط) ← سطر التوثيق ← تصدير `PDF 300 dpi`.

### التمرين 20 — `Atlas` — ست خرائط أحواض من قالب واحد بلا عمل يدوي
- **المجلد:** [Ex20_Atlas_Six_Basins](file:///d:/dev/GIS/QGIS_344_Exercises/Ch05_Layouts_Atlas/Ex20_Atlas_Six_Basins) (`sub_basins.gpkg` [6 أحواض]، `streams_lines.gpkg`، `dem_filled.tif`).
- **الخطوات:** فعّل `Atlas → Generate an atlas` (`Coverage layer = sub_basins`) ← في خصائص الخريطة فعّل `Controlled by Atlas` (`Margin around feature`) ← عنوان ديناميكي بالتعبير: `"name_ar" || ' — ' || format_number("area_km2", 1) || ' km²'` ← صدّر `Export as PDF (All pages, 300 dpi)`.

---

## الباب السادس: التصدير والتكامل (`Ch06_Export_Integration`)

### التمرين 21 — `GeoTIFF` مضغوط مع أهرامات، و `PDF` مكاني يفتح في أي برنامج
- **المجلد:** [Ex21_GeoTIFF_Pyramids_PDF](file:///d:/dev/GIS/QGIS_344_Exercises/Ch06_Export_Integration/Ex21_GeoTIFF_Pyramids_PDF) (`dem_filled.tif` غير مضغوط لملاحظة فرق الحجم + `flood_depth.tif`).
- **الخطوات:** `Layer → Export → Save As (GeoTIFF)` ← `Create Options: COMPRESS=DEFLATE, PREDICTOR=2` ← `NoData = -9999` ← ابنِ الأهرامات (`Pyramids`) ← ومن التخطيط صدّر `PDF` مع تفعيل `Create Geospatial PDF` (`300 dpi`).

### التمرين 22 — حزمة سطح ومحور لـ `HEC-RAS`
- **المجلد:** [Ex22_HECRAS_Package](file:///d:/dev/GIS/QGIS_344_Exercises/Ch06_Export_Integration/Ex22_HECRAS_Package) (`dem_filled.tif`, `streams_lines.gpkg`, `basin_outlet.gpkg`).
- **الخطوات:** صدّر السطح بصيغتي `GeoTIFF` و `AAIGrid` (`Translate`) بمرجع `EPSG:32636` ← تأكد أن محور الوادي خط واحد متصل ومن أعلى إلى أسفل (`Reverse line direction` إذا كان معكوساً) ← صدّره بصيغة `ESRI Shapefile` أو `DXF` مع مضلع الحدود وملف توثيق.

### التمرين 23 — بيانات `HEC-HMS`: أحواض فرعية بمساحات وميول و `CN` في جدول واحد
- **المجلد:** [Ex23_HECHMS_Table](file:///d:/dev/GIS/QGIS_344_Exercises/Ch06_Export_Integration/Ex23_HECHMS_Table) (`sub_basins.gpkg`, `streams_lines.gpkg`, `cn.tif`, `dem_filled.tif`).
- **الخطوات:** احسب `area_km2`، طول المسار `L_km`، الميل `slope_mm` (`m/m`)، متوسط `CN` المرجّح بالمساحة (`Zonal statistics`)، وزمن التأخر `lag_min` ← نظّم الأعمدة الستة بـ `Refactor fields` ← صدّر إلى `CSV (UTF-8)` و `GeoPackage`.

---

## الباب السابع: الأتمتة وضبط الجودة (`Ch07_Automation_QA`)

### التمرين 24 — نموذج من خمس خطوات (`Model Designer` + تشغيل دفعي لـ 5 مواقع)
- **المجلد:** [Ex24_Model_Designer_Batch](file:///d:/dev/GIS/QGIS_344_Exercises/Ch07_Automation_QA/Ex24_Model_Designer_Batch) (`dem_5m_raw.tif`, `basin_boundary.gpkg` + مجلد [batch_5_sites](file:///d:/dev/GIS/QGIS_344_Exercises/Ch07_Automation_QA/Ex24_Model_Designer_Batch/batch_5_sites) يحوي 5 مواقع كاملة جاهزة للتشغيل الدفعي).
- **الخطوات:** `Processing → Graphical Modeler` ← أضف مدخلين (`Raster` + `Vector`) ← اربط 5 خوارزميات (`Fill sinks` ← `Slope` و `Hillshade` ← `Clip raster by mask layer`) ← حدد المخرجات الثلاثة (`Model Output`) ← احفظ `terrain_model.model3` ← جرّبه على موقع واحد ثم `Execute as Batch Process` على المواقع الخمسة!

### التمرين 25 — قائمة فحص قبل التسليم (12 بنداً)
- **المجلد:** [Ex25_QA_Delivery_Checklist](file:///d:/dev/GIS/QGIS_344_Exercises/Ch07_Automation_QA/Ex25_QA_Delivery_Checklist) — يحوي قوالب جاهزة للطباعة والملء:
  - `01_Project_Card_Template.txt` (بطاقة المشروع)
  - `02_Delivery_Checklist.md` (قائمة الفحص الـ 12 بنداً)
  - `03_Delivery_Message_Template.txt` (رسالة التسليم القياسية)

---

## 🧭 مرجع سريع: رموز `EPSG` المستخدمة في الكتاب (الملحق ب)

| المنطقة / الاستخدام | المرجع المكاني | الرمز |
|---|---|---|
| مصر — المسقط المساحي (القاهرة والوجه البحري) | `Egypt 1907 / Red Belt` | `EPSG:22992` |
| مصر — UTM النطاق 36 (الدلتا والقاهرة) | `WGS 84 / UTM zone 36N` | `EPSG:32636` |
| السعودية — Ain el Abd (النطاق 37 / 38) | `Ain el Abd / UTM zone 37N / 38N` | `EPSG:20437` / `20438` |
| السعودية — WGS 84 UTM | `WGS 84 / UTM zone 37N / 38N` | `EPSG:32637` / `32638` |
| الكويت — المسقط المحلي | `KUDAMS / KTM` | `EPSG:31901` |
| قطر — الشبكة الوطنية | `Qatar 1974 / Qatar National Grid` | `EPSG:28600` |
| الارتفاعات — الجيويد العالمي | `EGM2008 height` | `EPSG:3855` |

---

## 🔗 المصادر الرسمية
- **توثيق QGIS 3.44 LTR الرسمي:** https://docs.qgis.org/3.44/en/docs/user_manual/
- **دليل GRASS GIS 8.4:** https://grass.osgeo.org/grass84/manuals/
- **سجل المراجع المكانية EPSG:** https://epsg.io/
