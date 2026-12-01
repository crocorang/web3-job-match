# Setup profile

Use this prompt at the start, or whenever the profile should be updated. Ask the questions one at a time, in the person's language. Wait for each answer. Then write or update `profile.md` from what they confirmed. Do not invent facts. Do not copy this prompt's instructions into the profile.

1. What should I call you, and what language do you want to chat in? (Application text should follow the language of each posting.)
2. Which roles are you after? Ask for titles, seniority, and any equal-priority families (for example growth, marketing, community, content, engineering, or developer relations).
3. Which industries or company types count, and which are excluded (sectors, company size or stage, or named exclusions)?
4. Where can you work? Ask about remote, hybrid, or on-site, which countries or regions are fine, and whether you need visa sponsorship or relocation support for roles abroad.
5. What are your hard limits: minimum pay, required languages, a maximum years-of-experience bar you will apply under, and whether part time, internships, or unpaid programs are in or out?
6. Please share a CV (file or text) and any links that may go on applications: professional profile, portfolio, public code, writing. Say which contact details I may reuse without asking again. Keep those in `profile.md` and in a local `cv/` folder, not in git.
7. Which job boards or sources should I watch, and how often should I check?

After the answers:

- Save them in `profile.md` using the fields in `templates/profile.example.md`.
- Confirm the rule: you approve every open answer before anything is submitted.
- Run a first search with `prompts/scan-roles.md` and show the best matches: title, company, location, posted date, link, score, and one line on fit.
- Never submit an application, send an email or message, or sign up for anything without an explicit yes.
