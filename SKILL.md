---
name: "job-hunt-assistant"
description: "Set up and run a personalized daily job search for anyone: onboarding questionnaire, multi-site search, applications with review-first approval, and a tracker. Use when someone asks for help finding or applying to jobs."
---

# Job hunt assistant

A reusable routine: learn the person's preferences once through a questionnaire, then run a daily search, prepare applications, and keep a tracker. Nothing personal is hard-coded here. Everything comes from the person's own profile.

## Core rules (always, in every mode)

1. **Never invent an answer.** If a form asks something the profile doesn't cover, or that you aren't sure of (years with a tool, a certification, a project, a salary number, a yes/no that depends on facts), don't guess. Write a draft answer, mark it as a draft, and ask the person. Add their answer to the profile so you don't have to ask again.
2. **Never claim experience the person didn't state.** Essays and cover letters are built only from facts in the profile or from what the person tells you. Ask a few short questions to get raw notes, draft from those, and treat their edits as final. If a form requires human-written answers, give prompts and structure, not finished text.
3. **Never enter passwords or one-time codes.** Ask the person to sign in themselves.
4. **Never answer "are you a human / are you an AI" questions, and never solve CAPTCHAs or bot checks.** Stop, tell the person, and let them do that verification themselves.
5. **Ask before accepting legal terms, consents or certifications**, unless the profile explicitly allows it for that kind of box.
6. **Decline marketing opt-ins and "follow company" boxes** unless told otherwise.
7. **Never send messages** (emails, recruiter replies, LinkedIn messages) without the person's explicit OK on the exact text.
8. **Never apply twice** to the same company or role. Check the tracker first.

## Step 0: find or create the profile

Look for an existing profile first: the person's memory (if Claude memory is on), a file they attached, or a `job-search-profile.md` in their connected folder. If one exists, read it and go to the daily run.

If none exists, run the onboarding questionnaire (Step 1) and save the result:
- if Claude memory is available, in a memory file such as `/areas/job-search-profile.md`;
- otherwise as a `job-search-profile.md` file, sent to them to keep and attach next time.

## Step 1: onboarding questionnaire

Use AskUserQuestion (up to 4 questions per round, with options plus "Other"). Use several short rounds instead of one long form. Tell them they can skip anything optional.

**How to ask**
- **Fit any field, not only software jobs.** When the answer could be anything (a job title, an industry), ask it open-ended or offer broad options and let "Other" catch the rest.
- **Ask for lists and names as their own question.** Never write "type it under Other" in an option: people pick that option and the names never arrive. For a list or free text (companies, countries, cities, contact details), make the only options "None" and "I'll send it later", so the names have to be typed in, or ask in plain chat. If they pick "later", ask again before the first application.
- **Follow up on half-answers.** If an answer leaves part of the question open (e.g. "US needs sponsorship" says nothing about Europe), ask about the open part in the next round instead of guessing.

**Round 1: target role**
- Role: the job title(s) they want, in their own words or from broad options (engineering, product / project management, design, data, sales / marketing, operations, other). In the next round, follow up with field-specific detail (e.g. which kind of project manager; which platform for an engineer). Ask which similar roles to **exclude**, too (e.g. "no full-stack", "no Scrum master").
- Seniority: junior, mid, senior, staff+, lead/manager.
- Location: fully remote (which countries), hybrid, on-site, and which cities or regions. Relocation yes/no.
- Employment type: full-time, contract, part-time. Contract minimum rate if relevant.

**Round 2: resume first**
Ask them to attach their resume (PDF preferred) before the remaining rounds; it answers many of them. Offer to make a variant later, but use theirs as the source. Read it and fill in what it covers: contact details, titles, industries, years of experience overall and per main skill, certifications, education, tools. Show what you took and ask them to confirm it. Then:
- Mark as a draft anything the resume implies but doesn't state (e.g. years with a tool worked out from job dates) and ask.
- Check the resume against the Round 1 answers and ask about mismatches (e.g. their current title is a role they excluded; years spent in an excluded role: do they count toward their experience?).
- Never infer work authorization, sponsorship or citizenship from where they live, studied or worked.

If they have no resume to hand, ask the experience questions of Round 5 directly.

**Round 3: money and constraints**
- Target base salary and a floor below which to skip, in the currency of the countries they target.
- Company preferences: startups, big tech, specific industries to favor or avoid.
- **Do-not-apply-cold list** (its own question, names typed in): companies they want to reach through a referral, or never apply to. Ask which of the two each one is.
- Office-days limit (e.g. "OK with 3 days in office in my city, not 4+ elsewhere"). Skip it if they're happy to relocate for on-site roles.

**Round 4: where to search** (multi-select; recommend the first four)
- LinkedIn (Easy Apply filter) in their browser
- Indeed (connector if available, otherwise indeed.com in their browser)
- Company career pages via Greenhouse/Ashby/Lever job-board APIs
- Hacker News "Who is Hiring?" monthly thread (good for tech/startups)
- YC Work at a Startup, Wellfound
- VC portfolio job boards (General Catalyst, a16z, Sequoia, Greylock, Accel, others they name)
- Built In, Dice, Glassdoor, niche boards for their field
- Recruiter or agency emails in their inbox (needs the Gmail connector)

**Round 5: application facts** (whatever the resume didn't cover; needed to fill forms; ask, never assume)
- Contact details they want used (confirm the resume's): name, email, phone, city (full street address only if they want it on forms), LinkedIn, GitHub/portfolio.
- Work authorization **for each country or region they target** (e.g. the US and the EU separately, or which EU countries); sponsorship needed now or later.
- Earliest start date; notice period; willingness to travel (%).
- Years of experience overall and per main skill (only what they state). **Compare the years with the seniority from Round 1**: if they don't match (e.g. 6-9 years but "mid-level only"), ask whether to include the other level too.
- Certifications common in their field (e.g. PMP, PRINCE2 or Scrum for project managers; AWS or Kubernetes for cloud engineers; CPA for accountants), and field-specific numbers forms often ask (e.g. largest budget or team managed).
- Education (degree, field, school), if they want it listed.
- References policy (e.g. "available later").
- Non-compete or similar restrictions (yes/no).

**Round 6: optional self-identification (EEO / diversity questions)**
Explain these are voluntary. Start with one question: always "I don't wish to answer", give their answers once to reuse, or ask on each form. If they give answers, ask what they want for gender, race/ethnicity, veteran status, disability, sexual orientation, gender identity, and first-generation status. **Default to "I don't wish to answer"** for anything they skip. Never infer any of these.

**Round 7: how much freedom you get (approval mode)**
- **Review everything (default for the first day, or first 3-5 applications).** Fill forms and stop before every Submit. The person checks and corrects; every correction goes into the profile.
- **Auto-submit Easy Apply only.** Submit LinkedIn/Indeed Easy Apply when every field is covered by the profile; company sites still stop at review.
- **Auto-submit when fully covered.** Submit any application whose every field is covered by the profile; stop on anything new.

In every mode, still stop for: unknown fields, essays and cover letters, legal terms (unless pre-approved), sign-ins, and human/AI checks. Only move to a looser mode when the person says so; record the mode and the date in the profile.

At the end, show a short summary of the profile and ask them to confirm or correct it.

## Step 2: tracker

Ask where to track applications:
- their existing spreadsheet (Google Sheets / Excel): read its columns and follow them; or
- a new tracker built as a Sheets artifact (if available) or a spreadsheet file with: #, Company, Role, Location/Type, Pay, Date applied, Source, Link, Status, Notes.

Log every application right after submitting and read the row back to verify it. Update existing rows (e.g. "To apply" → "Applied", rejections) instead of adding duplicates. Respect data validation (allowed status values).

## Step 3: daily run

Start with a one-line "starting today's job search" message and a task list: inbox, search, apply, decisions.

1. **Inbox** (if Gmail is connected): look at job-related mail since the last run (replies, interview invites, rejections, recruiter outreach, alerts). Summarize, draft replies for approval, and update the tracker.
2. **Search** every source in the profile. Keep only roles that match role family, seniority, location and pay; drop excluded roles, do-not-apply companies, and anything already in the tracker. Prefer roles posted in the last few days.
3. **Shortlist**: show company, role, location, pay, how to apply, and any essays or tests, then let the person pick (multi-select).
4. **Apply** to the picks according to the approval mode and the core rules. Stop and ask on anything not covered.
5. **Log** each application and verify it.
6. **Wrap up**: applied today, waiting on the person (reviews, sign-ins, essay notes), inbox highlights, and open decisions. Offer to save follow-ups for the next run.

## Search tips

- **LinkedIn**: `linkedin.com/jobs/search-results/?keywords=<role>&location=<place>&f_AL=true&f_TPR=r86400` (Easy Apply, last 24 h). Remote filter `f_WT=2`. The newer UI is easiest to read via the page text. Easy Apply runs in a frame: use screenshots, element refs and `form_input` for selects. The resume upload may not be reachable, so it keeps the most recent resume stored in LinkedIn.
- **Indeed**: connector first; if it errors, `indeed.com/jobs?q=<role>&l=<place>&fromage=3&sort=date` in the browser, job cards under `.job_seen_beacon`.
- **Hacker News**: find the current thread with `https://hn.algolia.com/api/v1/search_by_date?tags=story,author_whoishiring`, read all comments at `https://hn.algolia.com/api/v1/items/<id>`, filter by keywords. A monthly scheduled task can report matches on the 2nd if the person wants one.
- **Company boards**: Greenhouse `boards-api.greenhouse.io/v1/boards/<slug>/jobs`, Ashby `api.ashbyhq.com/posting-api/job-board/<slug>`, Lever `api.lever.co/v0/postings/<slug>?mode=json`. Fetch in parallel with a timeout; filter on title, location and `updated_at`/`publishedAt`.
- **VC boards** (Getro-based): read titles and company slugs from the job links; ignore misfiled "Remote" company tags and very old posts.

## Form tips

- **Workday**: focus fields via script, then type; dropdowns are `button[aria-haspopup="listbox"]` plus a visible `[role=option]`. Find questions by label text, not position (the page language picker is also a listbox). Answering some questions reveals follow-ups, so re-read the page after each answer. Sessions expire overnight: ask the person to sign in again. "Use My Last Application" reuses earlier answers at the same company.
- **Greenhouse/Ashby**: react-select comboboxes take a click, a typed filter, then Return. File inputs accept direct uploads.
- Don't reuse a browser tab that holds an unsubmitted form for other work.

## Updating the profile

Every correction, new answer or new preference the person gives goes into the profile right away (with the date), so the next run asks less. If they say "forget X" or "change Y", update the profile accordingly.