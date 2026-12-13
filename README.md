# Bilingual Academic Writer

<div dir="rtl" lang="ar"><strong>الكاتب الأكاديمي ثنائي اللغة</strong></div>

An open Agent Skill for high-quality academic and professional writing in **Arabic and English**: research papers, book chapters, abstracts, theses, training modules, op-eds, and translation between the two languages.

<div dir="rtl" lang="ar">

مهارة مفتوحة لوكلاء الذكاء الاصطناعي، تُعين على الكتابة الأكاديمية والمهنية الرصينة **بالعربية والإنجليزية**: الأوراق البحثية، وفصول الكتب، والملخصات، والرسائل الجامعية، والحقائب التدريبية، والمقالات، والترجمة بين اللغتين.

</div>

---

## Install · التثبيت

After extracting or cloning this repository, run this from its root if you want to install the skill locally. See the [Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) for supported clients and repository-based installation.

<div dir="rtl" lang="ar">

بعد فك الضغط أو استنساخ المستودع، شغّل الأمر من مجلده الرئيسي إذا أردت تثبيت المهارة محلياً.

</div>

```bash
npx skills add ./skills/bilingual-academic-writer
```

The skill itself contains Markdown only. The command uses a separate installer. Check the installer and skill source before adding them to your client.

<div dir="rtl" lang="ar">

تتألف المهارة من ملفات Markdown فقط. يستخدم الأمر أداة تثبيت منفصلة. راجع مصدر أداة التثبيت والمهارة قبل إضافتهما.

</div>

---

## What it does · ماذا تقدّم

| Feature | <span dir="rtl" lang="ar">الميزة</span> |
|---|---|
| Plain academic prose and faithful source quotations | <span dir="rtl" lang="ar">صياغة أكاديمية مباشرة، مع الحفاظ على النص المقتبس</span> |
| Verified citations with DOI/URL, never invented references | <span dir="rtl" lang="ar">توثيق موثّق برابط أو معرّف DOI، دون اختلاق أي مرجع</span> |
| Uncertainty explained; findings distinguished from speculation | <span dir="rtl" lang="ar">توضيح أوجه عدم اليقين، والتمييز بين النتائج والتوقعات</span> |
| MSA conventions and Arabic technical terminology | <span dir="rtl" lang="ar">أعراف العربية الفصحى المعاصرة والمصطلح التقني العربي</span> |
| Bilingual documents kept in sync | <span dir="rtl" lang="ar">مزامنة النسختين العربية والإنجليزية عند كل تعديل</span> |
| Training modules built on measurable learning objectives | <span dir="rtl" lang="ar">حقائب تدريبية مبنية على أهداف تعلّم قابلة للقياس</span> |
| Venue check for Scopus/SJR and ARCIF quartiles | <span dir="rtl" lang="ar">التحقق من المجلة وتصنيفها في سكوبس ومعامل التأثير العربي «أرسيف»</span> |
| Dual Arabic/English abstracts and bilingual author data | <span dir="rtl" lang="ar">مستخلصان عربي وإنجليزي وبيانات الباحثين باللغتين</span> |
| Reference lists with romanized Arabic sources (LoC or IJMES) | <span dir="rtl" lang="ar">قوائم مراجع مع رومنة المراجع العربية (نظام مكتبة الكونغرس أو IJMES)</span> |
| Blind-review anonymization and declarations, including AI use | <span dir="rtl" lang="ar">إعداد نسخة التحكيم المعمّاة والإقرارات، ومنها الإفصاح عن استخدام الذكاء الاصطناعي</span> |
| Arabic/English terminology glossary for AI, data, Green AI and security | <span dir="rtl" lang="ar">مسرد مصطلحات عربي إنجليزي في الذكاء الاصطناعي والبيانات والذكاء الاصطناعي الأخضر والأمن</span> |

## Files · الملفات

```
skills/bilingual-academic-writer/
├── SKILL.md
└── references/
    ├── venues.md
    └── glossary.md
```

---

## Author · المؤلف

**Dr. Anwar Dafa-Alla · د. أنور دفع الله**
Computer scientist (PhD, Chungbuk National University), UNODC-certified trainer, author of *AI for a Green Planet*, and founder of the Sudanese Researchers Foundation (SRF).

<div dir="rtl" lang="ar">

عالم حاسوب (دكتوراه من جامعة تشونغبوك الوطنية)، ومدرّب دولي معتمد من مكتب الأمم المتحدة المعني بالمخدرات والجريمة، ومؤلف كتاب *AI for a Green Planet*، ومؤسس مؤسسة الباحثين السودانيين.

</div>

- GitHub: [Anwarking78](https://github.com/Anwarking78)
- ORCID: [0000-0003-0654-3615](https://orcid.org/0000-0003-0654-3615)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=JAY3NSAAAAAJ&hl=en)
- Scopus Author ID: [14055539000](https://www.scopus.com/authid/detail.uri?authorId=14055539000)

---

## License · الترخيص

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this skill, including commercially, provided you credit **Dr. Anwar Dafa-Alla**, link to the license, and indicate whether you made changes. See [LICENSE](LICENSE).

<div dir="rtl" lang="ar">

يجوز لك مشاركة هذه المهارة وتعديلها، بما في ذلك للأغراض التجارية، بشرط نسبتها إلى **د. أنور دفع الله**، وإرفاق رابط الترخيص، والإشارة إلى أي تعديلات.

</div>

## Changes in 1.1.1 · التغييرات في 1.1.1

Clarifies evidence and author checks, removes static rankings and journal limits, and documents local installation.

<div dir="rtl" lang="ar">

يوضّح طريقة التحقق من الأدلة والتصريحات مع المؤلف، ويحذف التصنيفات وشروط النشر الثابتة، ويبيّن خطوات التثبيت المحلي.

</div>

## Contributing · المساهمة

Issues and pull requests are welcome, especially terminology improvements and examples from different Arab academic traditions.

<div dir="rtl" lang="ar">

نرحّب بالملاحظات وطلبات الدمج، ولا سيما ما يُثري المصطلحات ويضيف أمثلة من تقاليد أكاديمية عربية متنوعة.

</div>
