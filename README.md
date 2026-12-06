<div align="center">
  <img src="./media/logo_large.webp" alt="Spec Kit logo" width="180" height="180" />
  <h1>Spec Kit</h1>
  <p><strong>حوّل أفكار المنتج إلى مواصفات واضحة وخطط قابلة للتنفيذ بمساعدة أدوات البرمجة بالذكاء الاصطناعي.</strong></p>
  <p>
    <a href="https://github.com/aplas086/spec-kit/actions/workflows/lint.yml"><img src="https://github.com/aplas086/spec-kit/actions/workflows/lint.yml/badge.svg" alt="Lint workflow" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT License" /></a>
    <a href="https://github.com/aplas086/spec-kit"><img src="https://img.shields.io/github/stars/aplas086/spec-kit?style=social" alt="GitHub stars" /></a>
  </p>
</div>

> **تنبيه:** هذا المستودع Fork شخصي من [GitHub Spec Kit](https://github.com/github/spec-kit). تُحفظ حقوق المشروع الأصلي ورخصته، وأي تغييرات شخصية في هذا المستودع يجب أن تبقى واضحة في سجل Git وطلبات السحب.

Spec Kit هو مجموعة أدوات مفتوحة المصدر لمنهجية **Spec-Driven Development (SDD)**. بدل البدء بكتابة الكود مباشرة، تبدأ بتحديد الهدف والمتطلبات ومعايير القبول، ثم تنتقل تدريجيًا إلى التخطيط وتقسيم العمل والتنفيذ باستخدام وكيل البرمجة الذي تختاره.

## لماذا Spec-Driven Development؟

تساعد المواصفات الواضحة على تقليل الغموض وإعادة العمل. يحتفظ المشروع بالقرارات المهمة في ملفات يمكن مراجعتها وتحديثها، ويحوّلها إلى خطوات عملية يستطيع الإنسان ووكيل البرمجة متابعتها.

يوفر Spec Kit قوالب وأوامرًا لسير العمل التالي:

1. تحديد مبادئ المشروع في **Constitution**.
2. وصف الميزة أو المنتج من منظور المستخدم في **Specification**.
3. توضيح المتطلبات الغامضة قبل التنفيذ.
4. إعداد خطة تقنية مناسبة.
5. تقسيم الخطة إلى مهام قابلة للتنفيذ.
6. تنفيذ المهام ومراجعة النتيجة.

## المتطلبات

- Python 3.11 أو أحدث
- [uv](https://docs.astral.sh/uv/)
- [Git](https://git-scm.com/)
- وكيل برمجة يدعم أوامر المشروع، مثل [Claude Code](https://www.anthropic.com/claude-code)، أو [GitHub Copilot](https://code.visualstudio.com/)، أو [Gemini CLI](https://github.com/google-gemini/gemini-cli)

يعمل المشروع على Linux وmacOS وWindows. في Windows يمكن استخدام PowerShell، وتستطيع أداة Specify اختيار نوع السكربت تلقائيًا أو تحديده يدويًا باستخدام `--script`.

## التثبيت والبدء السريع

### تثبيت دائم

لتثبيت أداة `specify` من هذا المستودع:

```bash
uv tool install specify-cli --from git+https://github.com/aplas086/spec-kit.git
```

أنشئ مشروعًا جديدًا:

```bash
specify init my-project --ai claude
cd my-project
```

أو جهّز مجلدًا موجودًا:

```bash
specify init --here --ai claude
```

تحقق من الأدوات المتوفرة:

```bash
specify check
```

لعرض معلومات الإصدار:

```bash
specify version
```

### استخدام لمرة واحدة

إذا لم ترغب في تثبيت الأداة، استخدم `uvx`:

```bash
uvx --from git+https://github.com/aplas086/spec-kit.git specify init my-project --ai claude
```

يمكن استبدال `claude` بأي وكيل مدعوم في بيئتك. وإذا كنت تريد استخدام PowerShell أو Bash صراحةً:

```bash
specify init my-project --ai copilot --script ps
specify init my-project --ai gemini --script sh
```

إذا أردت الحصول على القوالب دون فحص أدوات الوكيل:

```bash
specify init my-project --ai claude --ignore-agent-tools
```

## سير العمل الأساسي

بعد تهيئة المشروع، افتح مجلد المشروع في وكيل البرمجة لديك. ستتوفر أوامر `/speckit.*` داخل جلسة الوكيل.

### 1. إنشاء دستور المشروع

حدد المبادئ التي يجب أن تحكم القرارات التقنية وتجربة المستخدم:

```text
/speckit.constitution
اعتمد معايير صارمة للاختبارات، وإمكانية الوصول، وأمن البيانات، واتساق تجربة المستخدم.
```

### 2. كتابة المواصفة

صف ما تريد بناءه ولماذا، وركّز على سلوك المستخدم والنتيجة المطلوبة بدل فرض تفاصيل تقنية مبكرة:

```text
/speckit.specify
أنشئ تطبيقًا لتنظيم الصور في ألبومات حسب التاريخ، مع إمكانية إعادة ترتيب الألبومات وسحب الصور وإفلاتها.
```

### 3. توضيح المتطلبات

استخدم الأمر التالي لاكتشاف النقاط الغامضة وتسجيل القرارات:

```text
/speckit.clarify
```

### 4. إعداد الخطة التقنية

بعد استقرار المتطلبات، حدّد التقنية والبنية والقيود التشغيلية:

```text
/speckit.plan
استخدم Vite وJavaScript بسيطًا، وخزّن البيانات الوصفية محليًا في SQLite.
```

### 5. تقسيم العمل

حوّل الخطة إلى مهام مرتبة وقابلة للتتبع:

```text
/speckit.tasks
```

ويمكن تحليل اتساق المواصفات والخطة قبل التنفيذ:

```text
/speckit.analyze
```

### 6. التنفيذ

نفّذ المهام بعد مراجعتها:

```text
/speckit.implement
```

راجع الناتج يدويًا وشغّل اختبارات المشروع قبل اعتبار الميزة مكتملة.

## أوامر Specify CLI

| الأمر | الوظيفة |
| --- | --- |
| `specify init` | تهيئة مشروع SDD جديد أو تهيئة مجلد موجود |
| `specify check` | فحص الأدوات المطلوبة في البيئة |
| `specify version` | عرض إصدار Specify ومعلومات البيئة |
| `specify extension` | إدارة امتدادات Spec Kit |

أهم خيارات `specify init`:

| الخيار | الوظيفة |
| --- | --- |
| `--ai <name>` | اختيار وكيل البرمجة |
| `--script sh\|ps` | اختيار Bash أو PowerShell |
| `--here` | التهيئة داخل المجلد الحالي |
| `--force` | دمج القوالب في مجلد غير فارغ دون تأكيد تفاعلي |
| `--no-git` | عدم إنشاء مستودع Git جديد |
| `--ignore-agent-tools` | تخطي فحص أدوات الوكيل |
| `--debug` | إظهار معلومات تشخيصية إضافية |
| `--github-token <token>` | تمرير رمز GitHub لطلبات API عند الحاجة |

لا تضع رموز الوصول في ملفات المشروع أو سجل Git. استخدم متغيرات البيئة مثل `GH_TOKEN` أو `GITHUB_TOKEN` عند الحاجة.

## محتويات المشروع

- `src/specify_cli/`: كود أداة Specify CLI.
- `templates/`: القوالب التي تُنسخ إلى مشاريع SDD الجديدة.
- `docs/`: أدلة التثبيت والبدء والتطوير.
- `extensions/`: مواصفات وأدلة نظام الامتدادات.
- `tests/`: اختبارات المشروع.
- `.github/workflows/`: سير عمل الفحص والتوثيق والإصدارات.

## التطوير محليًا

استنسخ المستودع وثبّت تبعيات التطوير:

```bash
git clone https://github.com/aplas086/spec-kit.git
cd spec-kit
uv sync --extra test
```

شغّل أداة CLI من نسخة العمل المحلية:

```bash
uv run specify --help
uv run specify version
```

شغّل الاختبارات:

```bash
uv run pytest
```

قبل فتح Pull Request، راجع التغييرات، أضف اختبارات مناسبة، وحدّث الوثائق إذا تغيّر سلوك المستخدم. إذا استخدمت أدوات ذكاء اصطناعي في المساهمة، اذكر ذلك بوضوح وفقًا لإرشادات [CONTRIBUTING.md](./CONTRIBUTING.md).

## التوثيق

- [دليل التثبيت](./docs/installation.md)
- [دليل البدء السريع](./docs/quickstart.md)
- [منهجية Spec-Driven Development](./spec-driven.md)
- [دليل المساهمة](./CONTRIBUTING.md)
- [سياسة الأمان](./SECURITY.md)
- [الدعم](./SUPPORT.md)
- [سجل التغييرات](./CHANGELOG.md)
- [دليل تطوير الامتدادات](./extensions/EXTENSION-DEVELOPMENT-GUIDE.md)

## المساهمة

المساهمات مرحّب بها. قبل تنفيذ تغيير كبير، افتح Issue لمناقشة الفكرة أو راجع إرشادات المساهمة. اجعل كل Pull Request صغيرًا ومحددًا، واشرح المشكلة والحل وكيفية التحقق منه.

1. أنشئ فرعًا للتغيير.
2. أضف اختبارات أو وثائق عند الحاجة.
3. شغّل `uv run pytest` وراجع فحوصات lint.
4. اشرح التغييرات والاختبارات في Pull Request.
5. أفصح عن استخدام أي مساعدة من الذكاء الاصطناعي.

## المصدر والحقوق

هذا المستودع Fork من [github/spec-kit](https://github.com/github/spec-kit). يُرجى الرجوع إلى المستودع الأصلي لمتابعة التطوير الرئيسي والتغييرات الرسمية.

البرنامج مرخّص بموجب [MIT License](./LICENSE). راجع ملف الرخصة لمعرفة الشروط الكاملة.

## التواصل

للاقتراحات أو البلاغات المتعلقة بهذا الـ Fork، استخدم [Issues](https://github.com/aplas086/spec-kit/issues). للمشكلات الخاصة بالمشروع الأصلي، استخدم [Issues في المستودع الأصلي](https://github.com/github/spec-kit/issues).
