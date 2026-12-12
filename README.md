# web3-job-match

A reusable workflow for finding web3 and crypto roles, scoring how well they fit you, and preparing an application package. Nothing is submitted until you say yes.

This repo is not a running service and is not tied to any one job board account. It holds the prompts, a blank profile template, a cover note template, a tracker, and one clearly fictional example.

```
prompts/setup-profile.md      questions that fill your profile
prompts/scan-roles.md         search public boards against your filters
prompts/score-fit.md          score one posting and decide skip or continue
prompts/prepare-package.md    build the application package
prompts/interview-prep.md     prep before a call and a short debrief after
templates/profile.example.md  blank profile (copy to profile.md and fill in)
templates/cover-note.md       short cover note, used only when a form asks
templates/tracker.csv         header row for roles you have already seen
examples/                     a made-up candidate, not a real person
```

## How to use it

You can paste the prompts into Grok Bot or into any other LLM agent that can read public web pages. The agent should search and draft. You decide and you approve.

1. Copy `templates/profile.example.md` to `profile.md` in this folder (that filename is gitignored). Fill it with facts you can stand behind. If you would rather answer questions than start from a blank page, paste `prompts/setup-profile.md` first.
2. Paste `prompts/scan-roles.md` together with your profile. Ask the agent to search the boards listed below and return only new matches.
3. For a role that looks interesting, paste `prompts/score-fit.md` with the posting link. If a hard filter fails, skip it.
4. If you want to apply, paste `prompts/prepare-package.md`. The agent reads the posting and the form, lists every field, and drafts answers from your profile only.
5. Review the full package. Give an explicit yes before anyone submits anything. If a site blocks an automated browser (file uploads, captchas, extra checks), submit it yourself from the finished answers.
6. Log the result in your tracker so the same role is not suggested twice. Create it once with `cp templates/tracker.csv tracker.csv` (`/tracker.csv` is gitignored, the template is not).
7. If a call is booked, use `prompts/interview-prep.md`.

Keep `profile.md`, files under `cv/`, PDFs, and your filled tracker off git. The `.gitignore` in this repo already does that.

## Step-by-step workflow

**Find**

1. Read your saved filters: target roles, seniority, industries, exclusions, location, visa or sponsorship, languages, pay floor, and work type.
2. Search the public boards below. Optionally also search recent funding news and then open those companies' own careers pages. Add any ambassador or program pages you care about to your source list.
3. Open the employer's own posting or application page before you treat a listing as real. Board dates and status can lag.
4. Drop anything already in your tracker, or already reported, as a duplicate.

**Score**

5. Run the hard filters first. If one fails, skip the role and say why. Do not force a score.
6. If it passes, score it out of 10 with the rubric below. Report title, company, location, posted date, apply link, the score, and one line on fit.

**Prepare**

7. Read the posting and the application form first. List every field, required or optional, and any upload or captcha step.
8. Tailor a short cover note only when the form asks for one. Use only facts from the profile or that you have confirmed. Do not invent audience numbers, job titles, dates, or tools.
9. The agent asks you about open answers only: cover notes, role-specific questions, checkboxes, salary expectations. One question at a time. It should never guess.
10. Show the complete set of final answers and wait for an explicit yes.

**Submit and follow up**

11. Submit only after that yes. Confirm the on-screen success message before calling it submitted.
12. Write the outcome in the tracker (company, role, date, status).
13. Do not email or message a hiring manager unless you asked for that, and do not send anything on your behalf without a fresh yes.
14. Before an interview: a short prep note. After it: a short debrief and next steps. Draft any thank-you note; do not send it unasked.

## Fit-scoring rubric

Hard filters are yes or no. If any one is a no, skip the role and do not add a score.

| Hard filter | Skip when |
|---|---|
| Role family | The function is outside the target titles you saved |
| Location and setup | Remote, hybrid, or on-site rules, or a visa or sponsorship need, cannot be met honestly |
| Languages | The posting requires a language you do not have |
| Experience bar | A stated minimum years or a must-have skill is one you do not have |
| Pay | A stated range is below your minimum |
| Exclusions | The company type, sector, or a named exclusion is on your list |
| Work type | The role is unpaid, an internship, or part time, and you said no to that |

If every hard filter passes, score out of 10:

| Points | What it measures |
|---|---|
| 0 to 3 | Role and seniority: how close the title and day-to-day work are to your targets |
| 0 to 3 | Skills and proof: required skills versus confirmed work you can point to |
| 0 to 2 | Location and setup: remote or on-site, timezone, sponsorship, relocation |
| 0 to 2 | Terms: pay, contract type, and start date versus your limits |

How to read the total:

- 8 to 10: strong match. Worth a package if you want to apply.
- 6 to 7: possible match. Flag the gaps in the report.
- 4 to 5: weak match. Continue only if you still want it.
- 1 to 3: poor match. Say so clearly.

Be honest when a posting asks for a skill, a language, or a visa status you do not have. A high score never overrides a failed hard filter.

## Application-package checklist

A package is ready to review when all of this is present:

- [ ] Employer posting URL, checked still open today
- [ ] Application form URL, with every field listed (required or optional)
- [ ] Upload, portfolio, or captcha steps noted
- [ ] Fit score and a short note on hard filters
- [ ] Which CV file to use, or a short list of what to tailor, using only confirmed facts
- [ ] Cover note, only if the form asks for one
- [ ] A drafted answer for every form question, each tied to a fact in the profile
- [ ] Blanks marked for answers only you can give (salary, checkboxes, free text)
- [ ] A tracker row ready (company, role, date, status)
- [ ] A reminder that nothing is submitted until you say yes

## Public web3 job boards

These boards were checked and returned live public listings on 2 December 2026. Always confirm the role on the employer's own page before you apply. This list is a starting point, not an endorsement, and it will go stale over time.

| Board | URL | Notes |
|---|---|---|
| Web3 Career | https://web3.career | Blockchain, smart contract, and crypto jobs |
| CryptoJobsList | https://www.cryptojobslist.com | Crypto, web3, and blockchain jobs |
| Cryptocurrency Jobs | https://cryptocurrencyjobs.co | Curated blockchain and cryptocurrency jobs |
| Jobs Web3 | https://jobsweb3.io | Crypto and web3 jobs, refreshed often |
| Find Web3 | https://findweb3.com/jobs | Aggregated roles; applications go to the employer |
| Solana Jobs | https://jobs.solana.com | Roles across the Solana network |
| Remote3 | https://remote3.co | Remote-focused web3 listings; confirm they are still open |
| LinkedIn Jobs | https://www.linkedin.com/jobs | General search, including crypto and web3 roles |

You can also check a company's own careers page once you have a reason to look there, for example after a public funding announcement. Do not treat a board card as the application.

## Fair use

- Score the role against the profile, not against a guess about the person.
- Never invent facts, numbers, or work history.
- Never submit an application, send an email, or sign up for a board on someone's behalf without an explicit yes.
- Keep personal files (`profile.md`, CVs, PDFs) out of this repository.

Built by [Sennin](https://sennin.me). More crypto tools: [Sennin Terminal](https://terminal.sennin.me).

## License

MIT, see `LICENSE`.
