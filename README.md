# البنية التحتية لصناعة المحتوى

المستودع ده هو القاعدة الدائمة لصناعة المحتوى الخاص بأحمد، مبني بالكامل على أدوات مجانية ومفتوحة المصدر من GitHub، من غير أي اشتراكات مدفوعة.

## إزاي هنستخدمه مع بعض؟
في أي مشروع محتوى قادم (فيديو، صوت، صورة، نص)، هنبدأ من الأدوات والقوالب الموجودة هنا بدل ما نبحث ونأسس من الصفر كل مرة.

## تقسيم المجلدات
- `Scripts/` توليد الأفكار والبحث وكتابة السكريبتات
- `Audio/` التعليق الصوتي وتحسين الصوت وتفريغ الصوت إلى نص
- `Visuals/` توليد الصور وإزالة الخلفيات ومعالجة المرئيات
- `Video_Automation/` المونتاج البرمجي والترجمة وإنتاج الفيديو

## الأدوات المعتمدة (كلها مجانية ومفتوحة المصدر)

### السكريبتات والبحث
- **yt-dlp** (Unlicense) تنزيل فيديوهات وصوتيات من المنصات للبحث والتحليل: https://github.com/yt-dlp/yt-dlp
- **Whisper** من OpenAI (MIT) تفريغ الصوت والفيديو إلى نص بدقة عالية ويدعم العربية: https://github.com/openai/whisper

### الصوت
- **Piper** (MIT) تعليق صوتي TTS سريع ويعمل دون إنترنت: https://github.com/rhasspy/piper
- **Coqui TTS** (MPL-2.0) توليد صوت طبيعي واستنساخ صوت: https://github.com/coqui-ai/TTS
- **Demucs** (MIT) فصل الصوت عن الموسيقى والضوضاء: https://github.com/facebookresearch/demucs
- **Resemble Enhance** (MIT) تحسين جودة التسجيلات الصوتية: https://github.com/resemble-ai/resemble-enhance

### المرئيات
- **rembg** (MIT) إزالة خلفية الصور تلقائيًا: https://github.com/danielgatis/rembg
- **Stable Diffusion WebUI** (AGPL-3.0) توليد صور بالذكاء الاصطناعي محليًا: https://github.com/AUTOMATIC1111/stable-diffusion-webui
- **Real-ESRGAN** (BSD-3) رفع جودة الصور والفيديو: https://github.com/xinntao/Real-ESRGAN

### الفيديو والمونتاج
- **FFmpeg** (LGPL/GPL) قص ودمج وتحويل وضغط الفيديو والصوت: https://github.com/FFmpeg/FFmpeg
- **MoviePy** (MIT) مونتاج برمجي بلغة بايثون: https://github.com/Zulko/moviepy
- **auto-editor** (Unlicense) قص الصمت تلقائيًا من الفيديو: https://github.com/WyattBlue/auto-editor
- **whisperX** (BSD-2) ترجمة متزامنة كلمة بكلمة لصناعة Subtitles احترافية: https://github.com/m-bain/whisperX

## قواعد التشغيل
- أدوات مجانية ومفتوحة المصدر فقط (MIT / Apache-2.0 / GPL وما يماثلها).
- ترشيد الموارد: دمج العمليات وتجنب التكرار والهدر.
- استخدام آمن ونظامي بالكامل، من غير أي ممارسات مخالفة.
- لا يتم حفظ أي مفاتيح أو بيانات خاصة داخل المستودع أبدًا.
