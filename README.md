# مختبر تقييم نماذج اللغة والبرومبتات | LLM Prompt Evaluation Lab

**المبرمج مرتضى / Programmer Mortada**

- ▶️ المعاينة الحية / Live preview: https://murtaza-omr.github.io/llm-prompt-evaluation-lab/
- 📦 المستودع / Repository: https://github.com/Murtaza-omr/llm-prompt-evaluation-lab

---

## بالعربية

مختبر حقيقي لتقييم البرومبتات ومخرجات نماذج اللغة: قارن نسختين (A مقابل B — نموذجان أو برومبتان) على حالاتك الفعلية، وكل المقاييس تُحسب فعلياً في متصفحك من بياناتك. لا خادم ولا مفاتيح API؛ حالاتك لا تغادر جهازك (أسئلة صابونة AI العامة فقط تُرسل إلى موقع صابونة عند طلبها).

### الميزات
- **لوحة تحكم بارزة** في الأعلى: عدد الحالات، متوسط F1 وROUGE-L وBLEU وLevenshtein وExact Match لكل نسخة، الانتصارات/التعادل، متوسط زمن الاستجابة، نسبة نجاح الحالات، وحالة بوابة الانحدار — مع رسوم متحركة (مقاييس A/B، F1 لكل حالة، دونات الانتصارات) تتحدث مع كل تعديل.
- **حالات قابلة للتحرير**: مدخل/برومبت، مخرج متوقع، مخرج A، مخرج B، زمن استجابة اختياري (ms). إضافة/حذف، عيّنة اصطناعية موسومة بوضوح للتجربة، مسح الكل.
- **استيراد/تصدير**: CSV (RFC 4180 مع الحقول المقتبسة) من ملف أو لصق، بترويسات `input,expected,output_a,output_b,latency_a,latency_b` أو بدائل عربية/إنجليزية (مثل `output a`، `expected output`، `latency a (ms)`، «مخرجات النموذج أ/ب»). الاستيراد **يستبدل** الحالات الحالية (تأكيد إن وُجدت حالات حقيقية)، بحد أقصى 2000 حالة، مع تنبيهات صريحة: اقتباس غير مغلق، ملف مفصول بفاصلة منقوطة، أعمدة غير معروفة/توزيع بالترتيب، صفوف غير متساوية الأعمدة، قيم زمن غير صالحة. التصدير CSV مع BOM وعمود `synthetic_sample` وحماية من حقن صيغ جداول البيانات (بادئة `'` للخلايا التي تبدأ بـ `= + - @`)، والنتائج CSV/JSON.
- **مقاييس حقيقية لكل مخرج مقابل المرجع**: Exact Match بعد التطبيع، Precision/Recall/F1 للتوكنات، ROUGE-1، ROUGE-2، ROUGE-L (LCS)، BLEU (≤4) مع تنعيم وعقوبة قِصَر، تشابه Levenshtein، نسبة الطول، وفحص احتواء المرجع.
- **بوابة انحدار**: عتباتك (أدنى متوسط F1، أدنى Exact Match ٪، أقصى متوسط زمن) تعطي PASS/FAIL لكل نسخة مع سبب كل شرط وتغطية الزمن (n من مجموع الحالات الكاملة). شرط الزمن يُتخطى ويُذكر سببه إن لم يُدخل زمن صالح أو العتبة 0. عتبة فارغة/غير صالحة = حالة «غير صالح» بلا PASS أبداً، والقيم المعروضة في الأسباب هي الفعّالة بعد القصّ (clamp) بدقة كافية.
- **مختبر قالب برومبت** `{{variables}}`: قيم JSON أو `key=value`، ناتج مُركّب، كشف المتغيرات الناقصة وغير المستخدمة، وتقدير توكنات تقريبي موسوم بوضوح (أحرف÷4).
- **مقدّر كلفة تقريبي** من أسعارك لكل مليون توكن إدخال/إخراج — القيم الافتراضية أمثلة توضيحية فقط وليست أسعار أي مزوّد. سعر فارغ/سالب/غير صالح يُعلَّم ولا يُحسب ولا يُعلن «أرخص»، والفروق المتناهية الصغر تُعرض علمياً أو تُكتم.
- **مساعد صابونة AI** (الكرة الحمراء، عيون تتبع المؤشر): يجيب محلياً عن بياناتك (الفائز، المتوسطات، البوابة) ويشرح المقاييس، والأسئلة العامة تذهب إلى موقع صابونة. لا يطلب مفتاح API أبداً.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل، تصميم زجاجي حديث متجاوب مع الهاتف.

### طريقة الاستخدام خطوة بخطوة
1. افتح رابط المعاينة. سترى عيّنة اصطناعية موسومة للتجربة — امسحها بزر «مسح الكل» عندما تريد بياناتك الحقيقية.
2. أضف حالاتك بزر «إضافة حالة» واملأ: المدخل، المخرج المتوقع، مخرج A، مخرج B، والزمن إن توفر (رقم ≥ 0؛ يدعم `1e3` والأرقام العربية، وغير الصالح يُستبعد ويُنبَّه). أو استورد CSV من ملف/لصق — الاستيراد يستبدل الحالات الحالية. حالة مرجعها فارغ أو ترقيم فقط «ناقصة» وتُستبعد من المتوسطات والانتصارات ونسبة النجاح والبوابة والرسوم مع إظهار عددها.
3. راقب لوحة التحكم والرسوم؛ عدّل أي حقل وستتحدث الأرقام فوراً.
4. اضبط عتبات بوابة الانحدار وتحقق من PASS/FAIL لكل نسخة وأسبابها.
5. افتح تفاصيل أي حالة في جدول النتائج، ورتّب حسب فرق F1 إن أردت.
6. جرّب قالب برومبت في مختبر القوالب، وأدخل أسعارك في مقدّر الكلفة.
7. صدّر النتائج CSV أو JSON لأرشفتها أو مشاركتها.

### صيغ المقاييس والتطبيع
- **التطبيع**: NFKC (أشكال العرض/الروابط/العرض الكامل)؛ حروف صغيرة؛ طيّ الأرقام العربية ٠-٩ والمشرقية ۰-۹ إلى غربية، والفاصلة العشرية ٫ ← `.` وحذف فاصلة الآلاف ٬؛ حذف نطاقات التشكيل العربي الكاملة والتطويل وZWNJ؛ طيّ `إ أ آ ٱ ← ا`، `ى ← ي`، `ؤ ← و`، `ئ ← ي`، والفارسية `ی ← ي، ک ← ك`، واختيارياً `ة ← ه` (**مفعّل افتراضياً**). **التوكنات**: توكنات كلمات + توكنات أرقام تحفظ الإشارة والعشرية و`$`/`%` الملتصقة (`-5 ≠ 5`، `3.14 ≠ "3 14"`)؛ باقي الترقيم يفصل التوكنات.
- **Exact Match**: تطابق التوكنات المُطبَّعة موصولة بمسافات (1/0) — اختلاف الترقيم/المسافات وحده لا يكسره.
- **Precision** = توكنات مشتركة ÷ توكنات المخرج، **Recall** = مشتركة ÷ توكنات المرجع (مع احتساب التكرار)، **F1** = الوسط التوافقي.
- **ROUGE-N**: F1 على n-grams (إن لم توجد n-grams في الطرفين: 1 فقط إن تطابقت التوكنات وإلا 0)؛ **ROUGE-L**: F1 من أطول تتابع مشترك LCS.
- **BLEU (≤4)**: دقة n-gram معدّلة لـ n=1..N حيث **N=min(4، عدد توكنات المخرج)** — المخرجات القصيرة تستخدم مراتب أقل من 4 — بمتوسط هندسي، تنعيم add-one لـ n>1، وعقوبة قِصَر `exp(1 − ref/hyp)` عند قِصَر المخرج.
- **تشابه Levenshtein** = ‏`1 − مسافة التحرير ÷ الطول الأقصى`؛ يُتخطى (—) إن تجاوز أي نص 2000 حرف ويُستبعد من المتوسط مع تنبيه.
- **نسبة الطول** = توكنات المخرج ÷ المرجع. **يحتوي المرجع** = توكنات المرجع تتابع متصل داخل توكنات المخرج بحدود كلمات حقيقية (`concatenate` لا يحتوي `cat`)، والمرجع الفارغ = لا.
- **الفائز** لكل حالة كاملة من F1؛ **نسبة النجاح** = حصة الحالات الكاملة التي F1 فيها ≥ العتبة. العيّنة الاصطناعية موسومة لكل حالة (`synthetic_sample` في التصدير) وتحرير حالة عيّنة يجعلها حالة مستخدم.
- **حد صادق**: مقاييس تطابق سطحي، لا تقيس الصحة الواقعية؛ تقدير التوكنات والكلفة تقريبي (أحرف÷4).

### التواصل
- إنستغرام: [@hd34](https://instagram.com/hd34)
- هاتف: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**

---

## English

A real evaluation lab for prompts and LLM outputs: compare two variants (A vs B — two models or two prompts) on your actual cases, with every metric computed live in your browser from your data. No server, no API keys; your cases never leave your device (only Sabouna AI general questions are sent to the Sabouna site when you ask them).

### Features
- **Prominent dashboard** at the top: case count, avg F1 / ROUGE-L / BLEU / Levenshtein / Exact Match per variant, wins/ties, avg latency, case pass rate, regression-gate status — with animated charts (A/B metrics, per-case F1, wins donut) updating on every edit.
- **Editable cases**: input/prompt, expected output, output A, output B, optional latency (ms). Add/delete, a clearly-labelled synthetic sample, clear all.
- **Import/export**: CSV (RFC 4180 quoted fields) from file or paste, headers `input,expected,output_a,output_b,latency_a,latency_b` or English/Arabic aliases (e.g. `output a`, `expected output`, `latency a (ms)`, مخرجات النموذج أ/ب). Import **replaces** the current cases (confirmation if real cases would be lost), capped at 2000 cases, with explicit warnings: unterminated quote, semicolon-delimited file, unmapped/positionally-assigned columns, ragged rows, invalid latency values. CSV exports carry a UTF-8 BOM, a `synthetic_sample` column, and spreadsheet formula-injection guarding (`'` prefix for cells starting with `= + - @`); results export as CSV/JSON.
- **Real metrics per output vs reference**: normalized Exact Match, token Precision/Recall/F1, ROUGE-1, ROUGE-2, ROUGE-L (LCS), BLEU (≤4) with smoothing and brevity penalty, Levenshtein similarity, length ratio, contains-reference check.
- **Regression gate**: your thresholds (min avg F1, min Exact Match %, max avg latency) give PASS/FAIL per variant with a reason per rule, including latency coverage (n of complete cases). The latency rule is skipped — with the reason stated — when no valid latency was entered or the threshold is 0. An empty/invalid threshold is an INVALID state, never a PASS, and reasons show the effective (clamped) values at enough precision to never contradict the verdict.
- **Prompt template tester** `{{variables}}`: JSON or `key=value` values, rendered output, missing/unused variable detection, clearly-labelled approximate token estimate (chars/4).
- **Approximate cost estimator** from your per-1M-token input/output prices — the default values are example values only, not any provider's prices. Empty/negative/invalid prices are flagged, not computed, and produce no "cheaper" verdict; tiny differences are shown in scientific notation or suppressed as effectively equal.
- **Sabouna AI assistant** (red ball, eyes follow your pointer): answers locally about your data (winner, averages, gate) and explains metrics; general questions go to the Sabouna site. It never asks for an API key.
- Fully bilingual Arabic RTL / English LTR, modern glass design, mobile responsive.

### How to use, step by step
1. Open the live preview. You'll see a labelled synthetic sample — clear it with "Clear all" when you want your real data.
2. Add cases with "+ Add case" and fill input, expected, output A, output B, and latency if available (a number ≥ 0; `1e3` and Arabic-Indic digits accepted, invalid values excluded and flagged). Or import CSV from file/paste — import replaces the current cases. A case whose reference is empty or punctuation-only is "incomplete" and excluded from averages, wins, pass rate, gate and charts, with its count shown.
3. Watch the dashboard and charts; edit any field and numbers update instantly.
4. Set regression-gate thresholds and check PASS/FAIL per variant with reasons.
5. Expand any case in the results table; sort by F1 difference if you like.
6. Try a prompt template in the tester and enter your prices in the cost estimator.
7. Export results as CSV or JSON to archive or share.

### Metric formulas and normalization
- **Normalization**: Unicode NFKC (presentation forms, ligatures, fullwidth); lowercase; Arabic-Indic (٠-٩) and Eastern Arabic (۰-۹) digits folded to Western, Arabic decimal separator ٫ → `.` and thousands separator ٬ removed; full Arabic diacritic ranges + tatweel + ZWNJ stripped; fold `إ أ آ ٱ → ا`, `ى → ي`, `ؤ → و`, `ئ → ي`, Persian `ی → ي, ک → ك`, and optionally `ة → ه` (**ON by default**). **Tokens**: word tokens plus number tokens keeping sign, decimal point and attached `$`/`%` (`-5 ≠ 5`, `3.14 ≠ "3 14"`); other punctuation splits tokens.
- **Exact Match**: normalized token-joined strings identical (1/0) — punctuation/spacing differences alone do not break it.
- **Precision** = shared tokens / output tokens, **Recall** = shared / reference tokens (multiset), **F1** = harmonic mean.
- **ROUGE-N**: F1 over n-grams (when neither side has n-grams: 1 only if the token arrays are equal, else 0); **ROUGE-L**: F1 from the longest common subsequence.
- **BLEU (≤4)**: modified n-gram precision for n=1..N where **N=min(4, hypothesis tokens)** — short outputs use fewer than 4 orders — geometric mean, add-one smoothing for n>1, brevity penalty `exp(1 − ref/hyp)` when the output is shorter.
- **Levenshtein similarity** = `1 − edit distance / max length`; skipped (—) when either text exceeds 2000 chars and excluded from the average with a note.
- **Length ratio** = output tokens / reference tokens. **Contains reference** = reference tokens appear as a contiguous token sequence in the output with real word boundaries ("concatenate" does not contain "cat"); empty reference = No.
- **Winner** per complete case is by F1; **pass rate** is the share of complete cases with F1 ≥ threshold. The synthetic sample is flagged per case (`synthetic_sample` in exports) and editing a sample case makes it a user case.
- **Honest limit**: surface-overlap metrics do not measure factual correctness; token/cost estimates are approximate (chars/4).

### Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**Programmer Mortada / المبرمج مرتضى**
