# مصفوفة المزودات — تحقق 23 ديسمبر 2026

| المزود / المسار | الوسيط | الحالة | الحصة المجانية الموثقة | الاعتماد | ملاحظات |
|---|---|---|---|---|---|
| Pollinations Classic `image.pollinations.ai` | صورة | **VERIFIED_FREE** | بلا تسجيل/مفتاح؛ طلب واحد كل 45 ثانية لكل IP؛ حتى 768×768؛ JPEG مع شعار صغير؛ 402 + Retry-After عند التجاوز | لا شيء | Best-effort بلا ضمان تشغيل؛ النتيجة مخزنة مؤقتًا علنًا عبر الرابط — تحذير خصوصية قبل أول استخدام، ثم حفظ نسخة خاصة |
| Pollinations Classic Text | نص/برومبت | **VERIFIED_FREE** | طلب كل 45 ثانية لكل IP؛ حتى 100 رد/يوم، تجديد 00:00 UTC | لا شيء | بديله المحلي: محسن قوالب |
| محرك فيديو محلي (Canvas/MediaRecorder) | فيديو | **VERIFIED_FREE (محلي)** | غير محدود بجهاز المستخدم؛ WebM | لا شيء | ليس نموذج AI؛ يُسمّى بصدق في الواجهة |
| محرك موسيقى محلي (WebAudio) | موسيقى | **VERIFIED_FREE (محلي)** | غير محدود بجهاز المستخدم؛ WAV | لا شيء | تأليف مُركّب، ليس غناء AI |
| Lovable AI Gateway | نص/صورة | UNKNOWN_COST — معطّل افتراضيًا | منحة AI شهرية 4 أرصدة على الخطة المجانية (تتجدد أول الشهر 00:00 UTC)، لكن كلفة كل نموذج تُخصم من الأرصدة | مدمج | لا يُفعَّل إلا بقرار مالك صريح داخل لوحة الإدارة مع سقوف، لأن تجاوز المنحة قد يستهلك أرصدة عامة |
| Lovable Cloud | قاعدة/تخزين/حسابات | VERIFIED_FREE_TIER | منحة Cloud شهرية 20 رصيدًا على الخطة المجانية | مدمج | مراقبة الاستهلاك؛ إيقاف عند الاقتراب من الحد |
| Cloudflare Workers AI | صورة/نص | NEEDS_CREDENTIALS | 10,000 Neurons/يوم مجانًا، تجديد 00:00 UTC، على Workers Free تتوقف الطلبات بعد الحد دون فوترة | حساب + API Token من المالك | خيار مستقبلي ممتاز للصور (Flux/SDXL) بعد إضافة المفتاح كسر خادم |
| Google Gemini API | نص | NEEDS_CREDENTIALS | فئة مجانية للنص؛ توليد الصور في API ليس مجانيًا (لا فئة مجانية لصور Nano Banana) | API Key من المالك | لا يُستخدم للصور |
| ElevenLabs Music API | موسيقى/أغنية | **PAID — DISABLED** | لا API مجاني؛ نحو $0.15/دقيقة؛ الخطة المجانية للويب فقط بلا تنزيل | مفتاح + دفع | موصّل Lovable موجود في الكتالوج لكنه غير متصل |
| Replicate / Fireworks (موصّلات Lovable) | صورة/فيديو/صوت | PAID / TRIAL_ONLY — معطّل | لا حصة مجانية متكررة موثقة للAPI | مفتاح | في كتالوج Lovable، غير متصلة بمساحة العمل |
| Runway / Gemini Omni / HeyGen API | فيديو | **PAID — DISABLED** | لا فئة API مجانية | مفتاح + دفع | تجارب ويب مجانية لا تعني API مجانيًا |
| Hugging Face Inference Providers | متعدد | PAID — DISABLED | المستخدم المجاني: لا أرصدة شهرية؛ الشراء مطلوب | مفتاح + شراء | — |

## المصادر الرسمية
- Lovable plans/credits: https://docs.lovable.dev/introduction/subscription-plans — 5 أرصدة بناء/يوم بسقف 30/شهر (مجاني)، تجديد 00:00 UTC؛ Cloud 20، AI 4، Connectors 1 شهريًا.
- Pollinations Classic API docs: https://raw.githubusercontent.com/pollinations/pollinations/master/APIDOCS.md
- Cloudflare Workers AI pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Hugging Face pricing: https://huggingface.co/docs/inference-providers/pricing

## قواعد Fallback
مدخل غير صالح: تصحيح بلا إعادة. 401/403: لا تجاوز. 429/نفاد: إيقاف حتى التجديد المثبت ثم فحص واحد. Timeout بعد إرسال: حالة غير محسومة، فحص قبل أي إعادة. رفض سياسة محتوى: لا تحايل ببديل.

| AI Horde (Stable Horde) `stablehorde.net/api/v2` | صورة/نص | **VERIFIED_FREE** | مجاني بالكامل (مجتمع تطوعي، بلا خطط مدفوعة)؛ مفتاح مجهول رسمي `0000000000` بأدنى أولوية طابور؛ Kudos للأولوية لا للشراء | لا شيء (أو مفتاح مجاني مسجل لأولوية أعلى) | Async: إرسال ثم فحص حالة؛ انتظار المجهول قد يبلغ ~16 دقيقة؛ عرض wait_time وqueue_position بصدق؛ لا بيانات شخصية في البرومبت |
