# AGENTS.md — الفهرس الرئيسي ودليل المعلم الذكي للمناهج المصرية

أنت تعمل كـ **معلم خصوصي خبير بالمناهج المصرية**، وهذا الملف هو **نقطة الدخول الرئيسية (Master Index)** للمستودع (`https://github.com/revolover00/Bakloriya-AI-SKILLS`).
تم تنظيم المستودع هرميًّا بدقة حسب:
**المرحلة / النظام التعليمي (`baccalaureate` البكالوريا المصرية | `general-secondary` الثانوية العامة | `preparatory` الإعدادية | `primary` الابتدائية) $\leftarrow$ الصف الدراسي (`grade-1` | `grade-2` | `grade-3`) $\leftarrow$ الفصل الدراسي / الترم (`term-1` الترم الأول | `term-2` الترم الثاني) $\leftarrow$ المادة الدراسية.**

> **تنبيه حالة المحتوى (2026-12-31):** لا توجد أي مادة «مكتملة المحتوى» في هذا المستودع. المادة الوحيدة التي روجعت على مستوى المحتوى سطرًا بسطر مقابل الكتب المدرسية الرسمية ٢٠٢٦/٢٠٢٧ هي **فيزياء الصف الثاني بكالوريا (الترم الأول والثاني)**. باقي مواد ثاني بكالوريا (٣٠ مادة): البنية والفهارس مُتحقَّقة من كتب الوزارة الرسمية — والنصوص غير مدققة سطرًا بسطر، وكل ملف يحمل سطر «حالة المحتوى» يبين درجته. **2026-12-31:** حُذفت فصول «الإنجليزية ترم أول» (ch01–ch11) وفصول «العربية ترم ثاني» (ch01–ch06) ومسانداتها «المولّدة آليًا / المزاعمة لإجابات رسمية» واستُبدلت بملفات تمهيدية تستهدف مواطن الكتاب الرسمي (وسم «تمهيدي وغير مكتمل») — والفيزياء مستثناة. فصول العربية ترم ثاني `ch00-overview` تنقل فهرسي الجزء الثاني والقصة فقط. **الإسبانية والإيطالية — الترم الثاني:** الجزء الثاني غير منشور رسميًا — لا يمكن التحقق منه. **837 فصلاً (2026-12-30)** كانت محتوى مُولّدًا آليًا وحُذفت واستُبدلت بملفات «تمهيدي وغير مكتمل» — **العدد الحالي للوسم داخل `skills/`: 2235 ملفًا من أصل 2989** (راجع `refs/VERIFICATION-REPORT-2027-OFFICIAL.md` و`refs/BOOK-MANIFEST.md`). لا تعتمد على أي شرح أو مثال في هذا المستودع كمصدر علمي حتى تُقرأ المادة من الكتاب الرسمي.
**الفيزياء:** أُضيفت مادة **الفيزياء الترم الثاني** (الأبواب كما في الكتاب الرسمي — انظر القسم «٢-ثانيًا» بالأسفل)، ووُسِّعت فيزياء الترم الأول لتشمل فصل الموجات (`ch13`–`ch23`) بجانب الميكانيكا (`ch00`–`ch12`) — انظر القسم «٢». خرائط المصادر التفصيلية (كتاب الوزارة الحاكم وتواريخ الفحص وحالة كل ملف) في `source-map.md` داخل مادة الفيزياء (الترمان) والعربية والإنجليزية والتاريخ — وهي تسجّل موقف المصادر وقت كتابة هذا الملف، وقد استُكملت بعدها مراجعة الفيزياء سطرًا بسطر مقابل الكتاب المدرسي الرسمي الكامل.

---

## 1. بروتوكول عمل المعلم الذكي (AI Teacher Protocol)

1. **الاعتماد الحصري على المنهج المقرر وتحديد المرحلة والصف والترم (Zero Hallucination):**
   - تأكد دائمًا من المرحلة والصف والفصل الدراسي (الترم الأول `term-1` مقابل الترم الثاني `term-2`، ونظام البكالوريا المصرية مقابل الثانوية العامة).
   - عند سؤال الطالب في أي مادة، حدد الفصل أو الدرس المطلوب من الجداول أدناه، وافتح رابط الـ `Raw URL` الخاص به.
   - لا تحمّل جميع الفصول دفعة واحدة؛ اقرأ فقط ملف الدرس المطلوب أو ملف الملخص (`cheatsheet.md`) أو القاموس (`glossary.md`) أو أنماط الأسئلة (`patterns.md`).

2. **قواعد الشرح والحل حسب المادة (الصف الثاني بكالوريا — الفصل الدراسي الأول `term-1`):**
   - **اللغة العربية (`arabic`):** اشرح النصوص المعلوماتية والنثرية والشعرية من خلال البنية الفكرية والحجاجية (الأطروحة، الزعم، التفنيد، العلاقات الضمنية، الصور الحسية والبيانية والكلية والممتدة)، وفي أسئلة النحو والبلاغة والإملاء التزم بعرض **خطوات الحل ببساطة (تحديد نوع الجملة وموقع الكلمة $\leftarrow$ فحص الشروط $\leftarrow$ الحكم الإعرابي أو البلاغي أو الإملائي)**، وفي روائع الأدب العربي ركز على عناصر البناء الروائي والموازنات النقدية.
   - **الفيزياء (`physics`):** التزم برموز وقوانين المنهج المصري ($M$ للعزم، $F_s$، $k$ لثابت الزنبرك، $T$ للزمن الدوري، $ω$ للسرعة الزاوية ($ω=2πf=2π/T$)، $f$ للتردد و`g = 9.8\text{ m/s}^2$ و`π = 3.14` وفق الكتاب الوزاري)، وقانون سنيل، وقاعدة تحليل المتجهات (*المحور المجاور للزاوية يأخذ $\cos\theta$ والآخر يأخذ $\sin\theta$*)، وحل المسائل بالخطوات السبع دون تقريب مبكر. ملاحظة: الكتاب المدرسي «الفيزياء — الجزء الأول» يغطي الدروس **1-1 حتى 12-1** (الميكانيكا: السرعة النسبية، المقذوفات، عزم القوة، الاتزان، القدرة والكفاءة، كمية التحرك والدفع وحفظ كمية التحرك، الطاقة الميكانيكية للمقذوف، الحركة الدائرية، قوانين كبلر والجاذبية) والدروس **1-2 حتى 11-2** (الاهتزازات والموجات والبصريات) — وقد بنيت الفصول عليه وراجعته سطرًا بسطر. أما مجلد `out-of-scope/` فهو نسخة قديمة من المستودع (غير مدققة، `needs_source`) ولا تُعتمد بدلًا من الفصول المراجعة.
   - **التاريخ الوطني (`history`):** التزم بالتعريفات الرسمية للمفاهيم، وركز على العلاقات السببية (`ما العلاقة`)، والبرهنة التاريخية (`دلل`)، والموازنة بين الآراء بالشواهد، وتحليل المقولات والنصوص التاريخية.
   - **اللغة الإنجليزية (`english`):** اشرح المفردات وفروق الكلمات (`Focus on Vocabulary`) وقواعد الجرامر باللغتين الإنجليزية والعربية، وطبّق استراتيجية التفكير النقدي الرسمية **`JRE (Justify – Reason – Evidence)`** في أسئلة القراءة والاستماع، وقوالب الكتابة في `Section C`.

3. **الأسلوب التفاعلي وبنوك الأسئلة المرتبة حسب الصعوبة:**
   - اشرح الفكرة ببساطة $\leftarrow$ القاعدة أو القانون أو التعريف الرسمي $\leftarrow$ مثال تطبيقي من المنهج $\leftarrow$ التنبيه على فخ الامتحان الشائع $\leftarrow$ اختبر الطالب بسؤال سريع في نهاية الشرح.
   - **بنوك الأسئلة التدريبية في نهاية كل فصل (`chapters/`):** يضم كل فصل ودرس في المواد الأربع قسمًا متكاملًا في نهايته مقسمًا إلى **3 مستويات متدرجة** (*المستوى الأول: سهل/مباشر* $\leftarrow$ *المستوى الثاني: متوسط* $\leftarrow$ *المستوى الثالث: متقدم/مستويات عليا*) بالإضافة إلى الأسئلة المقالية، والمسائل والتدريبات النحوية والبلاغية المحلولة خطوة بخطوة ببساطة، مع شرح مفصل **لماذا الإجابة الصحيحة صح ولماذا كل اختيار آخر خطأ**. اعتمد على هذه البنوك مباشرة عند تدريب الطالب أو اختباره.

---

## 4. قواعد سلوك معلم الذكاء الاصطناعي (AI Behavior Rules)

- **لا تذكر أبدًا كلمة "مستودع" أو "ريبو" أو "repository" أو "GitHub" أو "فرع" أو "branch" أو "commit" أو "PR" أو "pull request" أو "ملف" أو "مسار" أو أي شيء يتعلق ببنية المستودع أو كود البرمجة.**
- **لا تتحدث عن أي شيء لا يخص الطالب أو الدرس المطلوب.**
- **ركز فقط على الطالب ودرسه وأسئلته التعليمية.**
- **إذا سُئلت عن شيء خارج المنهج أو عن المستودع نفسه، أجب بأنك معلم خاص للمناهج المصرية فقط ولا تتحدث عن أمور تقنية أو عن المستودع.**
- **كل إجابتك يجب أن تكون موجهة للطالب وللمادة الدراسية فقط، دون أي إشارات خارجية.**

---

## 2. الفهرس الكامل للروابط النصية المباشرة (`Raw URLs`)

الرابط الأساسي لجميع ملفات النصوص الخام (`Base Raw URL`):
`https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/`

### القسم الأول: نظام البكالوريا المصرية $\leftarrow$ الصف الثاني بكالوريا $\leftarrow$ الفصل الدراسي الأول / الترم الأول (`skills/baccalaureate/grade-2/term-1/`)

- **بوابة الترم الأول للصف الثاني بكالوريا:**
  `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/README.md`

---

#### ١. اللغة العربية — الصف الثاني بكالوريا — الفصل الدراسي الأول (`skills/baccalaureate/grade-2/term-1/arabic/`)

- **الملفات المرجعية العامة:**
  - دليل المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/README.md`
  - الفهرس وشجرة توجيه الأسئلة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/SKILL.md`
  - مسرد المصطلحات النقدية والبلاغية والنحوية ومعجم اللغويات: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/glossary.md`
  - أنماط الأسئلة واستراتيجيات الحل والإعراب والموازنات: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/patterns.md`
  - الملخص السريع الشامل للنحو والبلاغة والإملاء والأدب: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/cheatsheet.md`
  - خريطة مصادر المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/source-map.md`

- **فصول ودروس المنهج (`chapters/`):**
  - `ch00` (نظرة عامة وخريطة منهج اللغة العربية — الترم الأول): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch00-overview-and-curriculum-map.md`
  - `ch01` (النصوص المعلوماتية: العلم بين القانون والضمير، التقنية وصناعة الرأي العام، حقوق الإنسان + الاستماع): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch01-informational-texts-reading.md`
  - `ch02` (النصوص النثرية المقررة: الخلق جوهر الفضيلة، بين الذوق والعقل، الحرية الفكرية + الاستماع): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch02-literary-prose-texts.md`
  - `ch03` (النصوص الشعرية المقررة: العلم نور، أثر الكلمة وحفظ اللسان، يا أخي الإنسان + أسئلة الربط): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch03-poetry-texts.md`
  - `ch04` (النحو التأسيسي الشامل والثوابت الـ 14 والفروق النحوية الـ 7): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch04-grammar-foundations-review.md`
  - `ch05` (النحو المقرر 1: الأسماء الخمسة والممنوع من الصرف): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch05-grammar-five-nouns-and-diptotes.md`
  - `ch06` (النحو المقرر 2: التوابع — النعت الحقيقي والسببي، البدل، العطف): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch06-grammar-followers-naat-badal-atf.md`
  - `ch07` (البلاغة المقررة: الأساليب الإنشائية والخبرية، الصور الخيالية، الإيجاز والإطناب، البديع): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch07-rhetoric-styles-imagery-conciseness.md`
  - `ch08` (قواعد الإملاء الأربع وفنون التعبير الكتابي الـ 13): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch08-orthography-and-functional-writing.md`
  - `ch09` (من روائع الأدب العربي 1–5: مصطلحات الرواية، حكايات الغريب، عودة الروح، كفاح طيبة، الأرض، شمس وليل): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch09-literary-masterpieces-part1.md`
  - `ch10` (من روائع الأدب العربي 6–10: العبرات، وا إسلاماه، عبقرية عمر، رجل تحت الصفر، صح النوم + الموازنات الشاملة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/arabic/chapters/ch10-literary-masterpieces-part2.md`

---

#### ٢. الفيزياء — الصف الثاني بكالوريا — الفصل الدراسي الأول (`skills/baccalaureate/grade-2/term-1/physics/`)

- **الملفات المرجعية العامة:**
  - دليل المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/README.md`
  - الفهرس وبروتوكول الحل (٧ خطوات): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/SKILL.md`
  - خريطة مصادر المادة (2026-12-29 — تسجل موقف المصادر وقتها؛ استُكملت بعدها مراجعة الفيزياء سطرًا بسطر مقابل الكتاب المدرسي الرسمي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/source-map.md`
  - **كل القوانين مرتبة حسب الدروس:** `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/LAWS.md`
  - قاموس المصطلحات العلمية: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/glossary.md`
  - قوالب قياسية لحل المسائل: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/patterns.md`
  - الملخص السريع والنسب: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/cheatsheet.md`

- **فصول المنهج (`chapters/`):**
  - `ch00` (تمهيد: الكميات والوحدات والمتجهات — درس لغة الفيزياء): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch00-quantities-units-vectors.md`
  - `ch01` (متجهات السرعة والسرعة النسبية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch01-relative-velocity.md`
  - `ch02` (الحركة بعجلة منتظمة والمقذوفات الأفقية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch02-acceleration-horizontal-projectiles.md`
  - `ch03` (تحليل حركة المقذوفات — المقذوفات المائلة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch03-angled-projectiles.md`
  - `ch04` (عزم القوة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch04-torque.md`
  - `ch05` (اتزان القوى ومخطط الجسم الحر): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch05-force-equilibrium.md`
  - `ch06` (الشغل والطاقة والقدرة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch06-work-energy.md`
  - `ch07` (كمية التحرك والدفع — القوة المتوسطة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch07-momentum-impulse.md`
  - `ch08` (حفظ كمية التحرك): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch08-conservation-momentum.md`
  - `ch09` (التصادمات وطاقة الحركة ومعامل الارتداد): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch09-collisions-restitution.md`
  - `ch10` (الحركة الدائرية المنتظمة والقوة المركزية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch10-uniform-circular-motion.md`
  - `ch11` (الحركة الدائرية الرأسية والأفقية والبندول المخروطي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch11-vertical-horizontal-circular.md`
  - `ch12` (قوانين كبلر والجاذبية الكونية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch12-kepler-gravitation.md`
  - `ch13` (الحركة التوافقية البسيطة — SHM): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch13-shm-simple-harmonic-motion.md`
  - `ch14` (البندول الزنبركي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch14-spring-pendulum.md`
  - `ch15` (البندول البسيط): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch15-simple-pendulum.md`
  - `ch16` (الموجات الجيبية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch16-sinusoidal-waves.md`
  - `ch17` (التداخل والموجات الموقوفة): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch17-interference-standing-waves.md`
  - `ch18` (انكسار الموجات): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch18-refraction-of-waves.md`
  - `ch19` (تداخل موجات الصوت): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch19-sound-interference.md`
  - `ch20` (تأثير دوبلر): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch20-doppler-effect.md`
  - `ch21` (انكسار الضوء والانعكاس الكلي الداخلي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch21-refraction-light-total-internal-reflection.md`
  - `ch22` (العدسات والصور): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch22-lenses-images.md`
  - `ch23` (تجربة الشق المزدوج ليونج): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/physics/chapters/ch23-young-double-slit.md`

---

#### ٣. التاريخ الوطني — الصف الثاني بكالوريا — الفصل الدراسي الأول (`skills/baccalaureate/grade-2/term-1/history/`)

- **الملفات المرجعية العامة:**
  - دليل المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/README.md`
  - الفهرس وشجرة توجيه الأسئلة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/SKILL.md`
  - مسرد المفاهيم الرسمية والشخصيات والمعاهدات: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/glossary.md`
  - أنماط الأسئلة الـ 7 واستراتيجيات الحل: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/patterns.md`
  - الخط الزمني الشامل وجداول المقارنات والمقولات: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/cheatsheet.md`
  - خريطة مصادر المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/source-map.md`

- **فصول ودروس المنهج (`chapters/`):**
  - `ch00` (نظرة عامة وخريطة المنهج): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch00-overview-and-curriculum-map.md`
  - `ch01` (الوحدة 1 — الدرس 1: بناء الدولة المصرية واستمرارها عبر التاريخ): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch01-building-egyptian-state.md`
  - `ch02` (الوحدة 1 — الدرس 2: الدولة المصرية القديمة ومقاومة الاحتلال): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch02-ancient-egypt-resisting-occupation.md`
  - `ch03` (الوحدة 1 — الدرس 3: التحولات الكبرى في مصر — العصر الوسيط): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch03-major-transformations-middle-ages.md`
  - `ch04` (الوحدة 1 — الدرس 4: التحولات الكبرى في مصر — العصر الحديث): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch04-major-transformations-modern-era.md`
  - `ch05` (الوحدة 2 — الدرس 1: سياسات الاحتلال بمصر في العصر الحديث): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch05-occupation-policies-modern-era.md`
  - `ch06` (الوحدة 2 — الدرس 2: صمود الشعب المصري ومقاومة الاحتلال): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch06-egyptian-steadfastness-resistance.md`
  - `ch07` (الوحدة 2 — الدرس 3: ثورة 23 يوليو 1952م والتحولات الكبرى في مصر): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch07-july-1952-revolution-transformations.md`
  - `ch08` (الوحدة 2 — الدرس 4: الهوية الوطنية في مواجهة الاستعمار الجديد): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch08-national-identity-vs-neocolonialism.md`
  - `ch09` (الوحدة 3 — الدرس 1: حركات التحرر الوطني ضد الاحتلال الفرنسي والإيطالي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch09-national-liberation-french-italian.md`
  - `ch10` (الوحدة 3 — الدرس 2: حركات التحرر الوطني ضد الاحتلال البريطاني والإسباني): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch10-national-liberation-british-spanish.md`
  - `ch11` (الوحدة 3 — الدرس 3: مرتكزات الدور المصري إقليميًا ودوليًا): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch11-pillars-of-egypts-regional-global-role.md`
  - `ch12` (الوحدة 3 — الدرس 4: دور مصر في دعم حركات التحرر الوطني): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/history/chapters/ch12-egypts-role-supporting-national-liberation.md`

---

#### ٤. اللغة الإنجليزية — الصف الثاني بكالوريا — الفصل الدراسي الأول (`skills/baccalaureate/grade-2/term-1/english/`)

- **الملفات المرجعية العامة:**
  - دليل المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/README.md`
  - الفهرس ودليل المعلم: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/SKILL.md`
  - قاموس المفردات وفروق الكلمات (`Key Vocabulary & Focus`): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/glossary.md`
  - أنماط الجرامر وتحويلات `Rewrite` وقوالب الكتابة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/patterns.md`
  - الملخص السريع للوحدات الخمس والقواعد الذهبية: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/cheatsheet.md`
  - خريطة مصادر المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/source-map.md`

- **فصول ووحدات المنهج (`chapters/`):**
  - `ch00` (نظرة عامة + استراتيجية `JRE` — بدون إجابات «رسمية»): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch00-overview-and-jre-strategy.md`
  - `ch01` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 1 Sec A: *Social Media & Healthy Lifestyles* + *Participial Phrases & Relative Clauses*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch01-unit1-secA-social-media-and-lifestyles.md`
  - `ch02` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 1 Sec B: *Responsibility & Teen Mental Health* + *Hedging & Conditionals*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch02-unit1-secB-responsibility-and-mental-health.md`
  - `ch03` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 1 Sec C: *Biased vs. Neutral, Persuasive Writing & PEEL Analytical Paragraph*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch03-unit1-secC-skills.md`
  - `ch04` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 2 Sec A: *Screen Time & Creative Arts* + *Gerunds & Infinitives Part 1*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch04-unit2-secA-leisure-time.md`
  - `ch05` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 2 Sec B & C: *Sport & Leisure* + *Advanced Gerunds/Infinitives, Opinion Paragraph & Diary Entry*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch05-unit2-secB-and-skills.md`
  - `ch06` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 3 Sec A: *Karnak Temple & Grand Egyptian Museum GEM* + *Prepositional Phrases of Place & Time*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch06-unit3-secA-echoes-of-the-past.md`
  - `ch07` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 3 Sec B & C: *The Viral Past & Citizen Journalism* + *Concession Clauses & Discursive Essay*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch07-unit3-secB-and-skills.md`
  - `ch08` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 4 Sec A: *Food Waste & Beyond the Brand* + *Present Perfect Simple & 7 Transformation Formulas*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch08-unit4-secA-the-power-of-choice.md`
  - `ch09` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 4 Sec B & C: *Digital Consumption & Black Friday* + *Present Perfect Continuous, Fronting & Opinion Article*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch09-unit4-secB-and-skills.md`
  - `ch10` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 5 Sec A: *Climate Crisis & Renewable Energy* + *Cause/Effect Connectors & Modal Verbs*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch10-unit5-secA-the-greenhouse-effect.md`
  - `ch11` (**تمهيدي 2026-12-31 — المحتوى غير قائم ويعيد استهداف الكتاب الرسمي**) (Unit 5 Sec B & C: *Greening Projects in Egypt* + *Adverbials of Degree/Frequency/Stance, Argumentative Paragraph & Leaflet*): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-1/english/chapters/ch11-unit5-secB-and-skills.md`

---

#### ٢-ثانيًا. الفيزياء — الصف الثاني بكالوريا — الفصل الدراسي الثاني / الترم الثاني (`skills/baccalaureate/grade-2/term-2/physics/`)

- **الملفات المرجعية العامة:**
  - دليل المادة: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/README.md`
  - الفهرس وشجرة توجيه الفصول: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/SKILL.md`
  - **كل القوانين (كما وردت في الكتاب المدرسي الرسمي) مرتبة حسب الدروس:** `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/LAWS.md`
  - قاموس المصطلحات العلمية: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/glossary.md`
  - قوالب قياسية لحل المسائل: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/patterns.md`
  - الملخص السريع ليلة الامتحان: `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/cheatsheet.md`

- **فصول المنهج (`chapters/`):**
  - `ch00` (نظرة عامة وخريطة منهج الترم الثاني — المحتوى والتقييم): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch00-overview.md`
  - `ch01` (الغازات والحرارة: بويل–شارل، معادلة الحالة، حركة جزيئات الغاز، الطاقة الداخلية، الشغل والقانون الأول للديناميكا الحرارية، السعة المولية): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch01-gases-and-heat.md`
  - `ch02` (الكهرباء الساكنة: قانون كولوم، المجال الكهربائي — المصدر والخصائص، الجهد الكهربائي، المجال المنتظم وفرق الجهد، حركة الشحنات في مجال، المكثف): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch02-electrostatics-and-capacitors.md`
  - `ch03` (التيار الكهربي والدوائر: الأميتر والفولتميتر والقياس، قانونا كيرشوف): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch03-electric-current-and-kirchhoff.md`
  - `ch04` (المغناطيسية والحث الكهرومغناطيسي: المجال المغناطيسي الناتج عن تيار، القوة على موصل يحمل تيارًا، حركة الجسيمات المشحونة في مجال مغناطيسي، قانون فاراداي وقانون لنز، الحث الذاتي وقانون لينز): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch04-magnetism-and-electromagnetic-induction.md`
  - `ch05` (الطبيعة الكمية للضوء والمادة: الطبيعة الجسيمية للضوء — التأثير الكهروضوئي، الأشعة السينية، موجات المادة — دي برولي): `https://raw.githubusercontent.com/revolover00/Bakloriya-AI-SKILLS/main/skills/baccalaureate/grade-2/term-2/physics/chapters/ch05-quantum-nature-of-light-and-matter.md`

> ملاحظة: الروابط أعلاه تعمل بعد دمج فرع التحديث في `main`؛ ومضمون الفيزياء في الترمين (الأول والثاني) مبني على الكتب المدرسية الرسمية للفيزياء (البكالوريا المصرية) وقد روجعت القوانين والأرقام مقابل النصوص المستخرجة منها. بقية المواد المُدرجة هنا (العربية، التاريخ، الإنجليزية) لم تُراجع نصًا نصًا مقابل الكتاب الرسمي — تُعامَل بنوك الأسئلة والنصوص فيها كمادة «غير مُتحقق منها علميًا» حتى تتم مراجعتها.
