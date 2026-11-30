---
name: linkedin-profile-check
description: Use when someone wants their LinkedIn profile reviewed. Scores it against a 12-point, 100-point rubric and returns the three edits that would raise the score most, using only facts the person has confirmed.
---

# LinkedIn profile check

Most profiles are written once and never read again by their owner. This skill reads the profile the way a stranger would, scores it honestly, and gives back three edits, not a full rewrite.

## Before you start

Read the two files next to this skill, if the user has filled them in:
- `facts.md`: the person's real numbers, results and roles. **The only source of numbers.** Never invent or round up.
- `positioning.md`: who they want to be found by, and for what.

If either is empty, ask the user two questions before scoring:
1. Who should find this profile, and what should they think after reading it?
2. Which two or three results with real numbers can you stand behind?

## Get the profile

The user pastes the profile text or uploads a PDF export (on LinkedIn: More → Save to PDF). Do not open LinkedIn or log in on the user's behalf.

## The rubric (100 points)

| # | Item | Points | Full points if |
|---|---|---|---|
| 1 | Headline | 12 | Says what problem they solve and for whom, and carries one proof. Not just a job title. Uses the space (up to 220 characters) |
| 2 | About, first two lines | 10 | Before "see more", the reader sees their own problem. No "passionate about", no third-person bio, doesn't start with the name |
| 3 | About, the rest | 10 | Speaks to one reader: their problem, what this person does, one proof, what to do next. Under 1,400 characters |
| 4 | Featured | 8 | Up to three items: a case, a strong post or article, a website. Nothing empty or outdated |
| 5 | Banner | 6 | One line of positioning and one way to get in touch. Not the default gradient, not a stock city |
| 6 | Photo | 6 | Face fills about 60% of the frame, eyes visible, taken in the last two years, calm background |
| 7 | Current role | 10 | One line on scale, then 2-3 results with numbers. Results, not duties |
| 8 | Experience depth | 8 | Last two roles in detail, anything older than ten years in one line |
| 9 | Skills | 6 | Top three skills are the ones they want to be hired for, and they're endorsed |
| 10 | Recommendations | 8 | At least three from the last two years, each about a specific result, not personality |
| 11 | Activity | 10 | A post or comment in the last seven days. An empty feed reads as an abandoned profile |
| 12 | Contact | 6 | Custom URL, a work email or website in contact info, same name across platforms |

Score honestly. A first run usually lands between 30 and 45. That's normal and useful.

Also check, without points: does the profile match what `positioning.md` says, and do the languages, titles and dates match the person's CV and website?

## Output

```
Score: NN / 100

| # | Item | Score | Why |
(one line per item)

Three edits, in order of points gained:
1. [item]: what to change, and a ready-to-paste version
2. ...
3. ...

Mismatches with positioning or CV: [list, or "none"]
```

## Rules

- Numbers only from `facts.md` or from the user in this conversation. If a strong line needs a number you don't have, write `{{number}}` and ask.
- Three edits, not twelve. People make three changes; they don't make twelve.
- Ready-to-paste text in the person's own tone. No "results-driven", "passionate", "dynamic", "synergy".
- Be direct about weak items. A kind score that changes nothing helps no one.
