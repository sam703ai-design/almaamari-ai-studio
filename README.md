# المعمري | ALMAAMARI AI STUDIO

**من خيالك إلى إبداع حقيقي.**

منصة إبداع عربية RTL، Android-first، لتوليد الصور، وصناعة الفيديو، وتأليف الموسيقى، وإدارة المشروعات والمكتبة الخاصة.

## سياسة التكلفة (غير قابلة للتجاوز)
```text
COST_POLICY = ZERO_PAID_BY_DEFAULT
ALLOW_PAID_PROVIDERS = false
ALLOW_UNKNOWN_COST = false
AUTO_TOP_UP = false
AUTO_UPGRADE = false
```
لا يُفعَّل أي مزود مدفوع أو مجهول التكلفة. المسارات العاملة فعليًا هي فقط:
1. **Pollinations Classic** للصور والنص — مجاني بلا مفتاح، محدود المعدل (طلب واحد كل 45 ثانية لكل IP، صور حتى 768×768 مع شعار صغير).
2. **محرك فيديو محلي** داخل المتصفح (Canvas + MediaRecorder) — تصدير WebM حقيقي من الصور والمشاهد.
3. **محرك موسيقى محلي** داخل المتصفح (WebAudio) — تأليف وتشغيل وتصدير WAV حقيقي.
4. أي مزود AI خارجي آخر للفيديو/الأغاني يبقى `NEEDS_CREDENTIALS` أو `PAID — DISABLED` حتى يتوفر اعتماد وحصة مجانية موثقة.

## الوثائق
- `docs/PROJECT_CHARTER_AR.md` — الميثاق
- `docs/ARCHITECTURE_AR.md` — البنية
- `docs/PROVIDER_MATRIX_AR.md` — مصفوفة المزودات والحصص الموثقة
- `docs/SECURITY_AND_PRIVACY_AR.md` — الأمن والخصوصية
- `docs/IMPLEMENTATION_STATUS_AR.md` — حالة التنفيذ
- `docs/RESUME_STATE_AR.md` + `docs/agent-resume-state.json` — الاستئناف
- `docs/TEST_REPORT_AR.md` — الاختبارات
- `docs/DEPLOYMENT_RUNBOOK_AR.md` — النشر
- `docs/LOVABLE_BUILD_PROMPT_AR.md` — أمر البناء الجاهز لـ Lovable (دفعة واحدة موفرة للأرصدة)
