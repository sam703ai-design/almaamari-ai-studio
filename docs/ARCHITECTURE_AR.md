# البنية — ALMAAMARI AI STUDIO

## الطبقات
- **الواجهة:** React + TypeScript (Lovable)، RTL عربي افتراضيًا، Mobile-first، شريط تنقل سفلي (الرئيسية، استكشف، إنشاء، مكتبتي، حسابي)، شريط جانبي على سطح المكتب، PWA (Manifest + Service Worker للملفات الثابتة فقط).
- **الخلفية:** Lovable Cloud / Supabase — Auth، Postgres مع RLS، Storage خاص.
- **طبقة المزودات (Adapters):** واجهة موحدة للصورة/الفيديو/الموسيقى/النص؛ الواجهة لا تعرف تفاصيل المزود. كل Adapter يعلن قدراته وحالته وحصته.
- **بوابة التكلفة:** فحص قبل كل طلب خارجي: نوع الوسيط، دعم النموذج، الاعتماد، الحصة، سياسة التكلفة. المدفوع/المجهول/غير المفعّل يُرفض قبل الإرسال. إيقاف عام + إيقاف لكل وسيط ولكل مزود.

## الجداول المنطقية
`profiles, user_roles, projects, project_scenes, generation_requests, generation_attempts, generated_assets, provider_catalog, model_catalog, model_capabilities, provider_health_checks, usage_events, prompt_templates, user_prompts, favorites, notifications, user_preferences, app_settings, admin_audit_logs`
UUIDs، مفاتيح خارجية، فهارس، قيود حالات. لا أسرار API ولا كلمات مرور في الجداول.

## مسارات التوليد العاملة
1. صورة: Pollinations Classic (عميل، بلا مفتاح) → Blob → Storage خاص → سجل أصل.
2. نص/برومبت: Pollinations Classic Text أو محسن قوالب محلي عند التعذر.
3. فيديو: Canvas + MediaRecorder محليًا (مشاهد/صور، حركة Ken Burns، نصوص، انتقالات) → WebM → Storage.
4. موسيقى: WebAudio + OfflineAudioContext محليًا (مقامات/إيقاعات/آلات مُركّبة) → WAV → Storage.
5. فيديو/أغنية AI خارجية: Adapter معطّل بحالة صادقة حتى اعتماد وحصة موثقة.

## المزامنة
مشروع Lovable هو مصدر كود التطبيق؛ هذا المستودع يحفظ الوثائق وسجل الاستئناف ونقاط الحفظ. ربط Git Sync بين Lovable وGitHub يتم من واجهة Lovable بيد المالك (لا توجد أداة MCP لذلك). لا كتابة متوازية على الملفات نفسها، لا Force Push.
