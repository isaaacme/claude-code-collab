# claude-code-collab

**One file that turns a git repo into a shared workspace for your coding agent.**

Drop [`AGENTS.md`](AGENTS.md) into the root of your project and start your agent. That's
the whole installation. Using Claude Code? Take [`CLAUDE.md`](CLAUDE.md) too — it's four
lines that point at the same file, so both read one source instead of two copies that
drift.

---

## The problem

Context dies in chat.

Every decision, every *why did we do it this way*, every constraint you explained once —
it lives in one conversation, in one person's account, and it is gone the moment someone
else opens a session. Your collaborator can't see it. Their agent certainly can't. Even
you, two months later, can't.

It gets sharper with more than one person. Claude's individual plans can't share projects
at all, so two people working on the same codebase have no shared context by default —
which is exactly the itch this file was built to scratch.

## The idea

Don't share a project. Share a repo.

`AGENTS.md` sits at the root, and coding agents load it automatically at the start of
every session — for everyone who has cloned. One `git pull`, and the other person's agent
already knows what was agreed here, how work gets done here, and what changed since it
last looked.

## What's in it

**A first-run setup wizard that runs exactly once.** Six questions — what you're building,
who it's for, what stack, where the files live. Most are click-not-type, and each question
narrows the next: say "app or site" and the stack options suit an app, rather than being a
generic list of everything that exists.

**It doesn't just ask — it does.** Writes your README, creates the `docs/` scaffold,
generates a `.gitignore` matched to your stack, creates a GitHub repo and pushes to it,
and creates a Google Drive folder if you asked for one. Then it stops — the moment the
project exists and has a remote home. Not before, and not one step after.

**Working habits that outlast the setup.** Your agent proposes a commit at every natural
stopping point, and never runs one without explicit confirmation. Each commit carries a
`docs/LOG.md` entry explaining what changed and why, written deliberately for whoever
wasn't in the conversation. Decisions accumulate in `docs/DECISIONS.md`, so nobody
re-argues in two months something that was settled today.

**It's honest about its limits.** It can create a Drive folder but not share it, so it
says so instead of pretending. Missing a tool? It hands you the install command instead of
failing halfway through.

## Which agents read it

`AGENTS.md` is an open standard read natively by Codex, Cursor, GitHub Copilot, Gemini
CLI, Aider, Windsurf, and others. Claude Code reads `CLAUDE.md` — hence the small pointer
file. If your setup doesn't expand its `@` import, symlink instead:

```bash
ln -sf AGENTS.md CLAUDE.md
```

Keep exactly one file authoritative either way.

## Getting started

1. Put `AGENTS.md` in your project's root folder (plus `CLAUDE.md` for Claude Code)
2. Open a terminal there and start your agent
3. That's it — it notices this is a first run and starts asking

Nothing to install, nothing to configure, no account to create. GitHub isn't a
prerequisite either: if there's no repo yet, the wizard offers to make one.

## What it isn't

Not a task manager, and not a chat sync — nobody will see anyone else's conversations. It
also won't help a chat app that can't read your repo; this is for agents that work in your
files. And it isn't magic: whatever doesn't make it into the repo doesn't exist for the
other person. This file just makes that rule enforce itself, instead of being something
you have to remember.

## Note for anyone cloning this repo

The `AGENTS.md` here *is* the blank template, so starting an agent in this directory will
kick off the wizard and fill it in. If you just want the tool, download the file rather
than cloning.

---
---

# מולטיפלייר לסוכני קוד

### קובץ אחד שהופך ריפו רגיל לחדר עבודה משותף

**הבעיה:** הקשר מת בצ'אט. כל החלטה, כל הסבר, כל ה"למה בכלל עשינו את זה ככה" — יושב בשיחה
אחת, בחשבון אחד, ונעלם ברגע שמישהו אחר פותח סשן. השותף לא רואה את זה. הסוכן שלו בוודאי
שלא. וגם אתם, בעוד חודשיים, לא.

עם יותר מאדם אחד זה נעשה חד יותר: התוכניות האישיות של Claude לא יודעות לשתף פרויקטים
בכלל, כך שלשני אנשים שעובדים על אותו קוד אין שום הקשר משותף כברירת מחדל. מכאן נולד הקובץ
הזה.

**הרעיון:** במקום לשתף פרויקט — משתפים ריפו. הקובץ `AGENTS.md` יושב בשורש, וסוכני קוד
טוענים אותו אוטומטית בתחילת כל סשן, אצל כל אחד מכם. `git pull` אחד, והסוכן של הצד השני
כבר יודע מה סוכם כאן, איך עובדים כאן, ומה קרה מאז שהוא היה כאן לאחרונה.

## מה יש בפנים

**אשף הקמה שרץ פעם אחת בלבד.** שש שאלות: מה בונים, בשביל מי, איזה סטאק, איפה הקבצים
גרים. רובן בלחיצה ולא בהקלדה — וכל שאלה נגזרת מהקודמת. אמרתם "אפליקציה"? תקבלו הצעות
סטאק שמתאימות לאפליקציה, לא רשימה גנרית של כל מה שקיים בעולם.

**והוא לא רק שואל — הוא מבצע.** כותב README, מקים את תיקיית `docs`, מייצר `.gitignore`
שמתאים לסטאק שבחרתם, פותח עבורכם ריפו ב‑GitHub ודוחף אליו, ואם ביקשתם Drive — יוצר את
התיקייה בעצמו. הוא עוצר בדיוק ברגע שהפרויקט קיים ויש לו בית מרוחק. לא לפני, ולא צעד אחד
אחרי.

**והרגלים שנשארים הרבה אחרי ההתקנה.** הסוכן יציע קומיט בכל נקודת עצירה טבעית — ולעולם לא
יבצע אחד בלי אישור מפורש. כל קומיט נושא איתו רשומה ב‑`docs/LOG.md` שמסבירה מה השתנה
ולמה, כתובה במכוון עבור מי שלא היה בשיחה. החלטות נצברות ב‑`docs/DECISIONS.md`, כדי שאף
אחד לא יתווכח בעוד חודשיים על משהו שכבר סוכם.

**וגם: הוא ישר איתכם.** אין לו גישה לשתף תיקייה ב‑Drive, אז הוא אומר את זה במקום להעמיד
פנים. חסר לכם כלי? הוא ייתן את פקודת ההתקנה במקום להיכשל באמצע.

## אילו סוכנים קוראים את זה

`AGENTS.md` הוא תקן פתוח שנקרא באופן טבעי על ידי Codex, Cursor, GitHub Copilot,
Gemini CLI, Aider, Windsurf ואחרים. Claude Code קורא `CLAUDE.md` — ולכן יש כאן גם קובץ
קטן שמפנה אליו. אם ההפניה לא עובדת אצלכם, אפשר פשוט ליצור סימלינק:

```bash
ln -sf AGENTS.md CLAUDE.md
```

בכל מקרה — שמרו על קובץ אחד בלבד כמקור האמת.

## איך מתחילים

1. שימו את `AGENTS.md` בשורש תיקיית הפרויקט (ואת `CLAUDE.md` לצידו, אם אתם ב‑Claude Code)
2. פתחו שם טרמינל והפעילו את הסוכן
3. זהו. הוא יזהה שזו הרצה ראשונה ויתחיל לשאול

אין מה להתקין, אין מה להגדיר, אין חשבון לפתוח. גם GitHub הוא לא תנאי מוקדם — אם עוד אין
ריפו, האשף יציע לפתוח אחד.

## מה זה לא

זה לא כלי ניהול משימות, וזה לא מסנכרן שיחות בין חשבונות — אף אחד לא יראה את הצ'אט של
השני. זה גם לא יעזור לאפליקציית צ'אט שלא קוראת את הריפו שלכם; זה נועד לסוכנים שעובדים
בתוך הקבצים. וזה לא קסם: מה שלא נכנס לריפו, פשוט לא קיים עבור הצד השני. הקובץ הזה בסך
הכול הופך את הכלל הזה למשהו שקורה מעצמו, במקום משהו שצריך לזכור.

## למי זה מתאים

לשניים־שלושה אנשים שעובדים על אותו פרויקט מחשבונות נפרדים. לפרילנסר ולקוח. לשותפים
שמתחילים משהו ביחד. וגם — לכם לבד, בעוד חודשיים, כשתחזרו לפרויקט ולא תזכרו כלום.
גם זה מולטיפלייר.
