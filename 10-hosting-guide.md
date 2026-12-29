# 10 — إزاي ترفع قالب على استضافة تانية

آخر تحديث: ٢٩ ديسمبر ٢٠٢٦

القوالب اللي في الفولدر ده كلها Next.js + Prisma + PostgreSQL. يعني محتاجة مكان بيشغّل Node.js وقاعدة بيانات Postgres. مش محتاجة سيرفر غالي.

## قبل ما تبدأ (أي استضافة)

1. **فك الـZIP** على جهازك.
2. **غيّر الهوية**: الاسم والشعار والألوان في `brand.config.ts`.
3. **اعمل ملف `.env`** من `.env.example` واملأ:
   - `DATABASE_URL` — رابط قاعدة Postgres.
   - `SESSION_SECRET` — نص طويل عشوائي.
   - `ADMIN_PASSWORD` — باسورد لوحة التحكم.
4. **شغّل الترحيلات**: `npx prisma migrate deploy` (بتعمل الجداول في قاعدة البيانات).

## ١) Render (الأسهل، ومجاني)

1. اعمل حساب على render.com واربطه بجيتهاب.
2. ارفع الكود على مستودع جيتهاب خاص جديد.
3. Render ← New ← Web Service ← اختار المستودع.
4. الإعدادات:
   - Build Command: `npm ci && npm run build`
   - Start Command: `bash scripts/start.sh`
5. Environment ← ضيف `DATABASE_URL` و`SESSION_SECRET` و`ADMIN_PASSWORD`.
6. قاعدة البيانات: مشروع Neon مجاني، وخد رابط الاتصال وحطه في `DATABASE_URL`.
7. أول نشر: Render بيبني وينشر لوحده، وبعدها كل push على main بينشر نسخة جديدة.

**خد بالك:** الخدمة المجانية بتنام، فأول فتحة بعد فترة سكون بتكون بطيئة (٥–٣٠ ثانية).

## ٢) Cloudflare Pages (سريع ومجاني، بس مش لكل حاجة)

- **مناسب للمواقع الثابتة** (HTML/CSS/JS) وللمتاجر اللي انت بنيتها على Cloudflare أصلًا.
- **قالب Next.js كامل مش بيتنشر على Pages على طول**: محتاج إضافة اسمها `@cloudflare/next-on-pages` وضبط إعدادات إضافية، وممكن يحتاج تعديل في الكود. لو مش مرتاح للخطوة دي، استخدم Render.
- الطريقة العامة لو الموقع ثابت:
  1. Workers & Pages ← Create ← Pages ← Upload assets (أو اربطه بجيتهاب).
  2. Build command: فاضي لو الملفات جاهزة، أو `npm run build` وOutput directory: `out` أو `dist`.
  3. الدومين بيبقى `<اسم-المشروع>.pages.dev` مجانًا.
- قاعدة بيانات على Cloudflare = D1 (SQLite) أو KV للتخزين، ودي تحتاج تعديل في الكود لو جاي من Postgres.

## ٣) سيرفر VPS (تحكم كامل، بفلوس)

1. سيرفر Ubuntu (١ جيجا رام كفاية للبداية).
2. ثبّت: Node 20، PostgreSQL، Nginx.
3. انسخ الكود، اعمل `.env`، ثم:
   ```bash
   npm ci
   npx prisma migrate deploy
   npm run build
   ```
4. شغّل التطبيق بشكل دائم بـ `pm2`:
   ```bash
   npm i -g pm2
   pm2 start npm --name store -- start
   pm2 save && pm2 startup
   ```
5. Nginx كـ reverse proxy على بورت 3000، وبعدها دومين + شهادة SSL مجانية (Let's Encrypt).

## إيه اللي بيتغير في كل حالة

| الحاجة | Render | Cloudflare Pages | VPS |
| --- | --- | --- | --- |
| نوع الاستضافة | Node | ملفات ثابتة / Functions | Node على سيرفر |
| أمر البناء | `npm ci && npm run build` | `npm run build` أو فاضي | `npm run build` |
| أمر التشغيل | `bash scripts/start.sh` | مش محتاج | `pm2 start npm -- start` |
| قاعدة البيانات | Postgres (Neon) | D1 أو KV (تعديل كود) | Postgres على نفس السيرفر |
| الدومين | `onrender.com` مجاني | `pages.dev` مجاني | دومينك |
| التكلفة | مجاني (بينام) | مجاني | سيرفر + دومين |

## إيه اللي محتاج حساب أو فلوس

- **مجاني:** Render، Neon، Cloudflare Pages، جيتهاب.
- **مدفوع:** الدومين (تقريبًا ٦٠٠–٨٠٠ جنيه في السنة)، وسيرفر VPS لو اخترته (من ~٥ دولار شهريًا).
- **بوابة دفع أونلاين:** حساب تاجر وأوراق (KYC) — مش فلوس مقدمة، بس إجراءات.

## نصيحة أخيرة

ابدأ بـ Render + Neon (مجاني بالكامل) لحد ما يبقى فيه عميل بيدفع. متدفعش في دومين أو سيرفر قبل كده.
