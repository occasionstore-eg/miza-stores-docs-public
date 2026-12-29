# 02 — المتاجر الأربعة (قوالب للبيع)

آخر تحديث: ٢٩ ديسمبر ٢٠٢٦

النسخة على جيتهاب: [miza-stores-docs](https://github.com/occasionstore-eg/miza-stores-docs)

دي المتاجر اللي بتعرضها لأصحاب المحلات: «متجرك هيبقى بالشكل ده». كل متجر تخصص مختلف، وكلهم شغالين على نفس المحرك، فأي تحسين بيتعمل في واحد بيتنقل للباقي.

## المتاجر

| المتجر | اللينك | المستودع (خاص) |
| --- | --- | --- |
| نُسج — ملابس | [nusj-store.onrender.com](https://nusj-store.onrender.com) | [nusj-store](https://github.com/occasionstore-eg/nusj-store) |
| إلكترونيات | [electronics-store-84rf.onrender.com](https://electronics-store-84rf.onrender.com) | [electronics-store](https://github.com/occasionstore-eg/electronics-store) |
| موبايلات | [mobile-store-umnn.onrender.com](https://mobile-store-umnn.onrender.com) | [mobile-store](https://github.com/occasionstore-eg/mobile-store) |
| أحذية | [shoes-store-td8o.onrender.com](https://shoes-store-td8o.onrender.com) | [shoes-store](https://github.com/occasionstore-eg/shoes-store) |

المستودعات الأربعة خاصة (مش عامة). الاستضافة Render (مجاني)، وقاعدة البيانات Neon (Postgres مجاني).

## إيه اللي جوّه المتجر

- واجهة عربية RTL، أسعار بالجنيه، شراء من غير حساب (ضيف).
- معرض صور متعدد، ترتيب بالسعر، سلايدر في الرئيسية (نُسج)، شحن لكل محافظة (٢٧ محافظة)، كوبونات، تتبع طلب من `/track` برقم الطلب والموبايل، تقييمات، لوحة تحكم تضيف وتعدّل منتجات بصور، زر واتساب للعميل، صفحة إعدادات لبوابات الدفع المصرية (صاحب المتجر بيدخل مفاتيحه بنفسه، والبوابة مش بتظهر للعميل غير لما تتفعّل وتتجرّب)، زر مسح البيانات التجريبية، وشريط «نسخة تجريبية» بيتشال.
- **الدفع الحالي:** عند الاستلام أو تحويل إنستاباي/بنكي. مفيش دفع بالكارت شغال.
- **المخزون:** بيتخصم لحظة الطلب جوه transaction، وبيرجع تلقائي لو الطلب اتلغى.

## التشغيل على جهازك (لو حبيت تعدّل الكود)

```bash
npm install
cp .env.example .env      # حط DATABASE_URL و SESSION_SECRET و ADMIN_PASSWORD
npx prisma migrate deploy
npm run seed              # كتالوج تجريبي
npm run dev
```

## النشر على Render

- Build: `npm ci && npm run build`
- Start: `bash scripts/start.sh`
- المتغيرات: `DATABASE_URL` و`SESSION_SECRET` و`ADMIN_PASSWORD`

## تغيير الهوية لمتجر عميل

كل حاجة في ملف واحد: `brand.config.ts`

- `name` و`nameLatin` و`tagline` و`about`
- `colors` و`fonts`
- `contact`
- `demo.enabled` (خليها `false` لما تشيل شريط النسخة التجريبية)

وبعدين: صور العميل في `public/products/`، الكتالوج من `/admin/products`، وبيانات الشحن والدفع من `/admin/settings`.

## خد بالك قبل أي عرض حقيقي

- المنتجات والمراجعات الحالية **تجريبية**. لازم تتشال قبل ما تعرض المتجر على عميل بجد.
- المنتجات بتاخد روابط صور، مفيش رفع ملفات، لأن قرص Render المجاني مؤقت وأي ملف مرفوع بيضيع مع كل نشر.
- الإيميل اللي بيبلغ صاحب المتجر بالطلب جاهز في الكود، بس محتاج مفتاح Resend وإيميل المالك، ولسه مش شغال.
- الاستضافة المجانية بتنام، فأول فتحة بعد فترة سكون بتكون بطيئة.

## حساب وفلوس

- محتاج: حساب جيتهاب (occasionstore-eg)، حساب Render، حساب Neon. كلهم مجانيين.
- مدفوع اختياري: دومين باسم العميل، وبوابة دفع (حساب تاجر + أوراق).
