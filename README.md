# Beka Store — طريقة الرفع المجاني (GitHub Pages)

الموقع ده شغال ببلاش للأبد على GitHub Pages، ومفيش أي سيرفر بتدفع له.

## الملفات
- `index.html` ← صفحة المتجر اللي الزباين بيشوفوها
- `admin.html` ← لوحة التحكم (إضافة / تعديل / حذف الموبايلات والأسعار والصور)
- `products.json` ← كل المنتجات والإعدادات (لوحة التحكم بتعدله لوحدها)
- `images/` ← صور المنتجات (بتترفع من لوحة التحكم)

## خطوات الرفع (مرة واحدة بس، حوالي 10 دقايق)

1. **اعمل حساب GitHub مجاني**: https://github.com/signup
2. **اعمل Repository جديد**: https://github.com/new
   - الاسم: `beka-store`
   - خليه **Public**
   - اضغط **Create repository**
3. **ارفع الملفات**: في صفحة الـ repo اضغط **uploading an existing file**، واسحب كل الملفات اللي جوه الفولدر (index.html و admin.html و products.json وفولدر images)، وبعدين **Commit changes**.
4. **شغّل الموقع**: من **Settings ← Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** و **/ (root)** ← **Save**
   - استنى دقيقة أو اتنين، هيظهرلك اللينك:
     `https://اسمك.github.io/beka-store/`
5. **اعمل Token للوحة التحكم**:
   - https://github.com/settings/personal-access-tokens/new
   - Expiration: **No expiration** (أو سنة)
   - Repository access: **Only select repositories** ← اختار `beka-store`
   - Permissions ← Repository permissions ← **Contents: Read and write**
   - **Generate token** وانسخه (بيظهر مرة واحدة بس، احتفظ بيه في مكان آمن)
6. **افتح لوحة التحكم**: `https://اسمك.github.io/beka-store/admin.html`
   - اكتب `اسمك/beka-store` والتوكن ← **دخول**
   - من **إعدادات المتجر** حط رقم الواتساب بتاعك (مثلاً `2010xxxxxxxx`) ← تطبيق ← **نشر التعديلات**
   - امسح المنتجات التجريبية وضيف منتجاتك الحقيقية.

## الاستخدام اليومي
- افتح `admin.html` من الموبايل أو الكمبيوتر.
- غيّر السعر من الجدول مباشرة، أو اضغط **تعديل** / **إضافة**.
- اضغط **نشر التعديلات** ← الموقع بيتحدث خلال دقيقة تقريباً.
- زرار **نسخ** بيعمل منتج جديد شبه منتج موجود (مفيد للألوان والمساحات المختلفة).

## ملاحظات
- التوكن هو "باسورد" لوحة التحكم. متديهوش لحد. لو اتسرب، امسحه من GitHub واعمل واحد جديد.
- عايز دومين خاص (زي bekastore.com)؟ اشتريه وحطه من **Settings ← Pages ← Custom domain** (ده الحاجة الوحيدة اللي بفلوس، واختياري).
