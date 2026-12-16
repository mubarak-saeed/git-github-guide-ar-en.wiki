# FAQ — Frequently Asked Questions

## What is the difference between Git and GitHub?

Git is the version-control tool that runs on your computer and records the history of your files. GitHub is a website that hosts Git repositories so you can share them, review changes, and collaborate. You can use Git without GitHub, but GitHub builds on Git.

## Do I need experience to start?

No. The guide starts from installing Git and creating a first repository. Follow the [Learning Roadmap](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki/Learning-Roadmap) and practice each command in a test folder.

## Which language should I read?

Both editions cover the same material. Read in the language you are most comfortable with, and switch whenever a term is clearer in the other language:

- [Git lessons (English)](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/en/git)
- [GitHub lessons (English)](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/en/github)
- [دروس Git بالعربية](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/ar/git)
- [دروس GitHub بالعربية](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/ar/github)

## What is the difference between `git pull` and `git fetch`?

`git fetch` downloads new commits from the remote without changing your working files. `git pull` fetches and then merges (or rebases) them into your current branch. Fetch first when you want to inspect changes before integrating them.

## I committed something by mistake. What can I do?

If you have not pushed yet, `git commit --amend` fixes the last commit, and `git reset --soft HEAD~1` undoes it while keeping your changes staged. If you already pushed, prefer a new commit that reverts the mistake with `git revert` instead of rewriting shared history.

## Why was my push rejected?

Usually because the remote branch contains commits you do not have locally. Run `git pull` (or fetch and rebase), resolve any conflicts, then push again. Avoid `--force` on shared branches.

## Where is the stable version of the guide?

See [Release v1.0.0](https://github.com/mubarak-saeed/git-github-guide-ar-en/releases/tag/v1.0.0) in the [main repository](https://github.com/mubarak-saeed/git-github-guide-ar-en). The `main` branch may contain newer, still-evolving lessons.

## How can I ask a question or report an error?

Open an issue in the [main repository](https://github.com/mubarak-saeed/git-github-guide-ar-en/issues) describing the lesson, the command you ran, and what you expected. To fix it yourself, see [Contributing](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki/Contributing).

Back to [Home](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki)

---

# الأسئلة الشائعة

## ما الفرق بين Git وGitHub؟

Git هو أداة التحكم بالإصدارات التي تعمل على جهازك وتسجّل تاريخ ملفاتك. أما GitHub فهو موقع يستضيف مستودعات Git لتشاركها وتراجع التغييرات وتتعاون مع الآخرين. يمكنك استخدام Git دون GitHub، لكن GitHub مبني على Git.

## هل أحتاج إلى خبرة سابقة للبدء؟

لا. يبدأ الدليل من تثبيت Git وإنشاء أول مستودع. اتبع [خارطة التعلم](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki/Learning-Roadmap) وتدرّب على كل أمر في مجلد تجريبي.

## بأي لغة أقرأ؟

تغطي النسختان المادة نفسها. اقرأ باللغة الأكثر راحة لك، وبدّل بينهما متى كان مصطلح ما أوضح باللغة الأخرى:

- [دروس Git بالعربية](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/ar/git)
- [دروس GitHub بالعربية](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/ar/github)
- [Git lessons (English)](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/en/git)
- [GitHub lessons (English)](https://github.com/mubarak-saeed/git-github-guide-ar-en/tree/main/docs/en/github)

## ما الفرق بين `git pull` و`git fetch`؟

يقوم `git fetch` بتنزيل الالتزامات الجديدة من المستودع البعيد دون تغيير ملفات عملك. أما `git pull` فيجلبها ثم يدمجها (أو يعيد ترتيبها) في فرعك الحالي. اجلب أولًا عندما تريد فحص التغييرات قبل دمجها.

## التزمت بشيء بالخطأ، ماذا أفعل؟

إذا لم تدفع بعد، فإن `git commit --amend` يصلح آخر التزام، و`git reset --soft HEAD~1` يلغيه مع إبقاء تغييراتك مجهّزة. أما إذا دفعت بالفعل، ففضّل التزامًا جديدًا يعكس الخطأ باستخدام `git revert` بدلًا من إعادة كتابة تاريخ مشترك.

## لماذا رُفض الدفع؟

عادةً لأن الفرع البعيد يحتوي على التزامات ليست لديك محليًا. نفّذ `git pull` (أو اجلب وأعد الترتيب)، وحلّ أي تعارضات، ثم ادفع مجددًا. تجنّب `--force` على الفروع المشتركة.

## أين النسخة المستقرة من الدليل؟

انظر [الإصدار v1.0.0](https://github.com/mubarak-saeed/git-github-guide-ar-en/releases/tag/v1.0.0) في [المستودع الرئيسي](https://github.com/mubarak-saeed/git-github-guide-ar-en). قد يحتوي فرع `main` على دروس أحدث ما تزال قيد التطوير.

## كيف أطرح سؤالًا أو أبلّغ عن خطأ؟

افتح قضية في [المستودع الرئيسي](https://github.com/mubarak-saeed/git-github-guide-ar-en/issues) واصفًا الدرس والأمر الذي نفّذته وما توقّعته. ولإصلاحه بنفسك، انظر [المساهمة](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki/Contributing).

عودة إلى [الصفحة الرئيسية](https://github.com/mubarak-saeed/git-github-guide-ar-en/wiki)
