# Job hunt assistant (a Claude skill)

A [Claude](https://claude.ai) skill that runs a personalized daily job search for anyone, in any field.

- **Onboarding questionnaire:** short rounds of multiple-choice questions about the role, location, pay, where to search and the facts job forms ask. It reads your resume first, so it only asks about what the resume doesn't cover.
- **Daily run:** checks your inbox for replies, searches your chosen job boards (LinkedIn Easy Apply, Indeed, company career pages, Hacker News "Who is Hiring?", YC, Wellfound, VC portfolio boards and others), and shows you a shortlist to pick from.
- **Applications:** fills in forms from your profile and stops before Submit until you allow more freedom.
- **Tracker:** logs every application in your spreadsheet or a new one, and never applies twice.

Nothing personal is stored in the skill itself. Everything comes from your own profile, saved in Claude's memory or as a `job-search-profile.md` file you keep.

## Safety rules it always follows

- Never invents an answer or claims experience you didn't state. Unknown fields become drafts for you to check.
- Never enters passwords or one-time codes, and never solves CAPTCHAs or "are you human" checks.
- Asks before accepting legal terms, and never sends a message without your OK on the exact text.
- Declines marketing opt-ins, and answers optional EEO questions with "I don't wish to answer" unless you say otherwise.

## Install

- **Claude (web or desktop app):** download this folder as a zip and upload it as a custom skill.
- **Claude Code:** copy the folder to `~/.claude/skills/job-hunt-assistant/`.

Then say something like "Help me find a job" or "Use the job-hunt-assistant skill".

## Files

- `SKILL.md`: the skill's instructions


If you prefer zip file, you can download file from here:
https://claude.ai/artifact/JSDGxgjbdtGV8hGqZksXvM
