# malik-skills

Based on 22 skills from michael-denyer/pstack-claude (release 0.9.142, commit 3d9cc3f),
a port of Lauren Tan's pstack. MIT license, see LICENSE. Keep it with the files.

Install (user level, Claude Code):

    cp -r skills/* ~/.claude/skills/

Or per project: copy into <repo>/.claude/skills/

## Changes from upstream

- arena, interrogate: two models (opus, sonnet) instead of four.
- correct: leaves changes uncommitted; never commits, pushes or opens a PR.
- create-verification-skill: never starts or stops the app; the user runs it.
- maintain-verification-skill: same house rules, corrections left uncommitted.
- maintain-verification-skill-pr: new, the upstream version that ships one PR.
  Runs only when invoked as /maintain-verification-skill-pr.
- fable-advisor: new, consults Fable as a second-opinion advisor (or the native advisor tool when present).

## Known loose ends

- Links to ../poteto-mode/references/*-tools.md sit under "On Codex/Copilot/Muse/Antigravity" lines. Not needed on Claude Code.
- arena mentions the "Subagents" section of poteto-mode. poteto-mode is not included.
- principle-type-system-discipline mentions typescript-best-practices. Not included.

## السكلز (شرح عربي لكل وحدة)

| السكل | باختصار |
|---|---|
| [architect](skills/architect/README.md) | تصميم الـ types والموديولات قبل الكود |
| [arena](skills/arena/README.md) | عدة agents على نفس المهمة ودمج أفضلهم |
| [blast-radius](skills/blast-radius/README.md) | شو ممكن يخرّب التغيير برّا الـ diff، مع إثبات |
| [correct](skills/correct/README.md) | تحويل الأغلاط المتكررة لفحوصات تمنعها |
| [create-verification-skill](skills/create-verification-skill/README.md) | توليد سكل `verify` يسوق التطبيق |
| [fable-advisor](skills/fable-advisor/README.md) | رأي ثاني من Fable |
| [how](skills/how/README.md) | كيف بيشتغل جزء من الكود |
| [why](skills/why/README.md) | ليش انعمل هيك، من الـ commits والـ PRs |
| [in-your-own-words](skills/in-your-own-words/README.md) | إعادة صياغة هدف المستخدم |
| [interrogate](skills/interrogate/README.md) | مراجعة هجومية، كل ملاحظة بإثبات |
| [maintain-verification-skill](skills/maintain-verification-skill/README.md) | صيانة سكل `verify` بدون PR |
| [maintain-verification-skill-pr](skills/maintain-verification-skill-pr/README.md) | صيانة سكل `verify` مع PR |
| [sharpen](skills/sharpen/README.md) | تعميق المهمة وإعادة كتابة الـ prompt |
| [unslop](skills/unslop/README.md) | تنظيف النص من أسلوب الـ AI |
| [principle-attack-the-premise](skills/principle-attack-the-premise/README.md) | افحص الافتراض بعد فشل حلّين |
| [principle-boundary-discipline](skills/principle-boundary-discipline/README.md) | الـ validation عند حدود النظام بس |
| [principle-fix-root-causes](skills/principle-fix-root-causes/README.md) | صلّح السبب مش العرض |
| [principle-make-operations-idempotent](skills/principle-make-operations-idempotent/README.md) | العملية بتوصل لنفس النتيجة لو انعادت |
| [principle-model-the-domain](skills/principle-model-the-domain/README.md) | data structure بدل if/else |
| [principle-prove-it-works](skills/principle-prove-it-works/README.md) | تحقق من الشي الحقيقي |
| [principle-redesign-from-first-principles](skills/principle-redesign-from-first-principles/README.md) | أعد التصميم بدل اللزق |
| [principle-separate-before-serializing-shared-state](skills/principle-separate-before-serializing-shared-state/README.md) | افصل الحالة المشتركة قبل الـ lock |
| [principle-test-behavior-not-implementation](skills/principle-test-behavior-not-implementation/README.md) | اختبر السلوك مش التفاصيل الداخلية |
| [principle-type-system-discipline](skills/principle-type-system-discipline/README.md) | خلّي الـ compiler يرفض الحالات الغلط |
