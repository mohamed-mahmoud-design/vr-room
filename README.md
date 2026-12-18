# أوضة ثلاثية الأبعاد — Three.js

مشروع أسايمنت مادة الواقع الافتراضي — الفرقة الخامسة، كلية الفنون التطبيقية، جامعة حلوان الأهلية.

أوضة طالب تصميم داخلي معمولة بـ **Three.js**، ملف HTML واحد بدون أي build step، وبدون صور أو ملفات خارجية (كل الخامات إجرائية Procedural).

---

## اللي في المشروع

| المسار | إيه ده |
|---|---|
| `index.html` | الأوضة (نسخة ٢) — الكرسي بيتحرك ولون الحيطة بيتغير |
| `interactive/index.html` | النسخة التفاعلية: بديلين تصميم + تغيير لون أي عنصر بالضغط عليه + وضع ليل + فحص VR |
| `screenshots/` | صور المشروع |

## الغرفة

- 5.00 × 4.40 متر، ارتفاع 2.80 متر.
- أرضية باركيه (خامة معمولة بالكود)، حيطة أكسنت، شباك بستارة وإضاءة نهار، نجفة، أباجورة.
- أثاث: مكتب خشب عليه لابتوب وكتب وكوباية، كرسي بمسندين، ترابيزة جانبية بفازة، رفوف حيطة وكتب، نبات، سجادة، بوف، ثلاث لوحات.
- الإضاءة: `HemisphereLight` + `DirectionalLight` (الشمس، بظلال) + `PointLight` (الأباجورة والنجفة).

## التشغيل

افتح `index.html` في أي متصفح حديث. مفيش أي خطوة تنصيب — Three.js بتتحمل من CDN عن طريق `importmap`.

## النشر على GitHub Pages

1. اعمل ريبو جديد باسم `vr-room` (Public).
2. ارفع محتويات الفولدر ده كلها (`index.html`, `README.md`, `interactive/`, `screenshots/`).
3. من **Settings → Pages**: اختار Branch = `main`، Folder = `/ (root)`، واضغط Save.
4. استنى دقيقة، واللينك بيبقى: `https://<username>.github.io/vr-room/`
5. النسخة التفاعلية: `https://<username>.github.io/vr-room/interactive/`

## التحكم

- **الماوس**: سحب = دوران، عجلة = تقريب.
- **الكرسي**: أزرار ← ↑ ↓ → للتحريك، ⟳ للف.
- **لون الحيطة**: خمس ألوان جاهزة.
- في النسخة التفاعلية: اضغط على أي عنصر في المشهد (أو من الأزرار) واختار لونه، وبدّل بين التصميم أ والتصميم ب، وفيه وضع ليل.

## التغيير عن نسخة أسيمنت ٣

الحيطة بقت طيني (`#b5643f`) بدل البيج، واتضافت ترابيزة جانبية بفازة، وبوف منسوج، ولوحة تالتة على الحيطة.

---

## English

A single-file Three.js interior room (5 × 4.4 × 2.8 m) with a movable chair, a recolourable accent wall, and an interactive version with two design alternatives and a WebXR support check. No build step, no external assets — all materials are procedural canvas textures. Three.js is loaded from a CDN via an import map.

Open `index.html` in a browser, or enable GitHub Pages on this repository.
