# claude-code-collab

**One file that turns a git repo into a shared workspace for Claude Code.**

Download [`CLAUDE.md`](CLAUDE.md), drop it in the root of your project, run `claude`.
That's the whole installation.

---

## The problem

Individual Claude accounts can't share projects. If two people work on the same codebase,
each sits in their own chat — and every decision, every explanation, every *why did we do
it this way* stays trapped there. Your collaborator can't see it. Their Claude certainly
can't.

## The idea

Don't share a project. Share a repo.

`CLAUDE.md` sits at the root, and Claude Code loads it automatically at the start of every
session — for everyone who has cloned. One `git pull`, and the other person's Claude
already knows what was agreed here, how work gets done here, and what changed since it
last looked.

## What's in it

**A first-run setup wizard that runs exactly once.** Six questions — what you're building,
who it's for, what stack, where the files live. Most are click-not-type, and each question
narrows the next: say "app or site" and the stack options are ones that suit an app, not a
generic list of everything that exists.

**It doesn't just ask — it does.** Writes your README, creates the `docs/` scaffold,
generates a `.gitignore` matched to your stack, creates a GitHub repo and pushes to it,
and creates a Google Drive folder if you asked for one. Then it stops — the moment the
project exists and has a remote home. Not before, and not one step after.

**Working habits that outlast the setup.** Claude proposes a commit at every natural
stopping point, and never runs one without explicit confirmation. Each commit carries a
`docs/LOG.md` entry explaining what changed and why, written deliberately for whoever
wasn't in the conversation. Decisions accumulate in `docs/DECISIONS.md`, so nobody
re-argues in two months something that was settled today.

**It's honest about its limits.** It can create a Drive folder but not share it, so it
says so instead of pretending. Missing a tool? It hands you the install command instead of
failing halfway through.

## Getting started

1. Put `CLAUDE.md` in your project's root folder
2. Open a terminal there and run `claude`
3. That's it — it notices this is a first run and starts asking

Nothing to install, nothing to configure, no account to create. GitHub isn't a
prerequisite either: if there's no repo yet, the wizard offers to make one.

## What it isn't

Not a task manager, and not a chat sync — nobody will see anyone else's conversations. And
it isn't magic: whatever doesn't make it into the repo doesn't exist for the other person.
This file just makes that rule enforce itself, instead of being something you have to
remember.

## Note for anyone cloning this repo

The `CLAUDE.md` here *is* the blank template, so running `claude` in this directory will
start the wizard and fill it in. If you're just after the tool, download the single file
rather than cloning.

---
---

# מולטיפלייר ל‑Claude Code

### קובץ אחד שהופך ריפו רגיל לחדר עבודה משותף

**הבעיה:** חשבונות Claude אישיים לא יודעים לשתף פרויקטים. אם אתם ועוד מישהו עובדים על
אותו דבר — כל אחד יושב בצ'אט משלו, וכל החלטה, כל הסבר, כל ה"למה בכלל עשינו את זה ככה"
נשאר תקוע שם. השותף לא רואה את זה. ה‑Claude שלו בוודאי שלא.

**הרעיון:** במקום לשתף פרויקט — משתפים ריפו. הקובץ `CLAUDE.md` יושב בשורש, ו‑Claude Code
טוען אותו אוטומטית בתחילת כל שיחה, אצל כל אחד מכם. `git pull` אחד, וה‑Claude של הצד השני
כבר יודע מה סוכם כאן, איך עובדים כאן, ומה קרה מאז שהוא היה כאן לאחרונה.

## מה יש בפנים

**אשף הקמה שרץ פעם אחת בלבד.** שש שאלות: מה בונים, בשביל מי, איזה סטאק, איפה הקבצים
גרים. רובן בלחיצה ולא בהקלדה — וכל שאלה נגזרת מהקודמת. אמרתם "אפליקציה"? תקבלו הצעות
סטאק שמתאימות לאפליקציה, לא רשימה גנרית של כל מה שקיים בעולם.

**והוא לא רק שואל — הוא מבצע.** כותב README, מקים את תיקיית `docs`, מייצר `.gitignore`
שמתאים לסטאק שבחרתם, פותח עבורכם ריפו ב‑GitHub ודוחף אליו, ואם ביקשתם Drive — יוצר את
התיקייה בעצמו. הוא עוצר בדיוק ברגע שהפרויקט קיים ויש לו בית מרוחק. לא לפני, ולא צעד אחד
אחרי.

**והרגלים שנשארים הרבה אחרי ההתקנה.** Claude יציע קומיט בכל נקודת עצירה טבעית — ולעולם
לא יבצע אחד בלי אישור מפורש. כל קומיט נושא איתו רשומה ב‑`docs/LOG.md` שמסבירה מה השתנה
ולמה, כתובה במכוון עבור מי שלא היה בשיחה. החלטות נצברות ב‑`docs/DECISIONS.md`, כדי שאף
אחד לא יתווכח בעוד חודשיים על משהו שכבר סוכם.

**וגם: הוא ישר איתכם.** אין לו גישה לשתף תיקייה ב‑Drive, אז הוא אומר את זה במקום להעמיד
פנים. חסר לכם כלי? הוא ייתן את פקודת ההתקנה במקום להיכשל באמצע.

## איך מתחילים

1. שימו את `CLAUDE.md` בשורש תיקיית הפרויקט
2. פתחו שם טרמינל והריצו `claude`
3. זהו. הוא יזהה שזו הרצה ראשונה ויתחיל לשאול

אין מה להתקין, אין מה להגדיר, אין חשבון לפתוח. גם GitHub הוא לא תנאי מוקדם — אם עוד אין
ריפו, האשף יציע לפתוח אחד.

## מה זה לא

זה לא כלי ניהול משימות, וזה לא מסנכרן שיחות בין חשבונות — אף אחד לא יראה את הצ'אט של
השני. זה גם לא קסם: מה שלא נכנס לריפו, פשוט לא קיים עבור הצד השני. הקובץ הזה בסך הכול
הופך את הכלל הזה למשהו שקורה מעצמו, במקום משהו שצריך לזכור.

## למי זה מתאים

לשניים־שלושה אנשים שעובדים על אותו פרויקט מחשבונות נפרדים. לפרילנסר ולקוח. לשותפים
שמתחילים משהו ביחד. וגם — לכם לבד, בעוד חודשיים, כשתחזרו לפרויקט ולא תזכרו כלום.
גם זה מולטיפלייר.
