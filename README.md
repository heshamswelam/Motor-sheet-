# SEW Motor Sheet

أبلكيشن للبحث عن المواتير المكافئة. بيتثبّت على الموبايل وبيشتغل أوفلاين.

## الملفات
- `index.html`: الأبلكيشن نفسه.
- `data.xlsx`: شيت الداتا. **ده الملف الوحيد اللي هتغيّره.**
- `manifest.webmanifest` و `sw.js` و `icons/`: علشان التثبيت والشغل أوفلاين.

## الرفع على GitHub Pages (مرة واحدة)
1. اعمل حساب على github.com.
2. اعمل Repository جديد (مثلًا `motor-sheet`) واختار Public.
3. افتح الـ Repository واختار **Add file ← Upload files**، واسحب كل الملفات والفولدرات اللي هنا، وبعدين **Commit changes**.
4. افتح **Settings ← Pages**، وتحت Source اختار **Deploy from a branch**، والـ Branch `main` والفولدر `/ (root)`، وبعدين **Save**.
5. بعد دقيقة أو اتنين هيظهرلك اللينك، شكله كده: `https://اسمك.github.io/motor-sheet/`

## تحديث الداتا
1. عدّل الشيت في Excel، ومتغيّرش أسماء الأعمدة.
2. سمّي الملف `data.xlsx` بالظبط.
3. في الـ Repository: **Add file ← Upload files**، وارفع `data.xlsx`. هيحل مكان القديم. بعدين **Commit changes**.
4. خلال دقيقة أو اتنين، أي حد يفتح الأبلكيشن وعنده نت هتظهرله الداتا الجديدة.

التعديل متاح لصاحب الـ Repository بس. باقي الناس بيفتحوا اللينك ويبحثوا بس.

## التثبيت على الموبايل
- **Android (Chrome):** افتح اللينك واضغط زرار "تثبيت الأبلكيشن"، أو من ⋮ اختار **Install app**.
- **iPhone (Safari):** افتح اللينك ← زرار المشاركة ← **Add to Home Screen**.

## بديل: Netlify
ادخل app.netlify.com/drop واسحب الفولدر كله. وعلشان تحدّث الداتا، اسحب الفولدر تاني بعد ما تبدّل `data.xlsx`.
