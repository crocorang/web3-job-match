# Prepare an application package

Prepare a complete application package for one role. Do not submit it. Do not email or message anyone.

## Inputs

- The posting URL and the application form URL
- The candidate's `profile.md`
- The CV or the facts from `cv/` that the candidate has allowed you to use
- Any earlier fit score for this role

## What to do

1. Read the posting and the form first. List every field, required or optional, and any upload, portfolio, or captcha step.
2. Re-check hard filters and the fit score. If a hard filter now fails, stop and say why.
3. Draft materials:

   - Which CV to attach, or a short, factual list of tailoring changes. Do not add work, titles, dates, tools, or numbers that are not in the profile or the CV.
   - A short cover note only if the form asks for one. Start from `templates/cover-note.md`. Keep it specific to this role.
   - An answer for every form field you can fill from confirmed facts.

4. For anything you cannot answer from the profile (cover tone, role-specific essays, checkboxes, salary expectations), ask the candidate. Ask one question at a time. Never guess.
5. Show the complete package and wait for an explicit yes before anyone submits.
6. If submission will likely fail from an automated browser (file uploads, captchas, or extra server checks), say so, and give the candidate the finished answers and files to submit themselves.
7. Prepare one CSV row that matches the header of `templates/tracker.csv` exactly, in this order: `date_found,source,company,title,location,url,posted_date,fit_score,hard_filter,status,applied_date,notes`. Leave `applied_date` empty. Status stays `ready` until the candidate confirms a submission (see `examples/sample-package.md` for a filled row).

## Package layout

- Role line: title, company, location, links
- Fit score and hard-filter note
- Form map: each field, required or optional, drafted answer or "ask the candidate"
- CV plan
- Cover note (or "not requested")
- Risks (sponsorship questions, must-have skills, deadlines)
- Tracker row
- Reminder: do not submit until the candidate says yes

## Rules

- Use only confirmed facts. If a fact is missing, leave a blank and ask.
- Do not reuse a cover note from another company without rewriting it.
- Do not send, upload, or click submit.
- Do not contact a hiring manager or recruiter unless the candidate asked for a draft, and even then leave it unsent.
