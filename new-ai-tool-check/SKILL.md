---
name: new-ai-tool-check
description: Use when a team wants to start using a new AI tool at work (a chatbot, a meeting recorder, an AI feature inside existing software). Walks through data, people, rules and exit before anyone signs up, and ends with a one-page go / not yet / no.
---

# New AI tool check

Someone on the team found an AI tool and wants to use it. This skill asks the questions that usually get asked three months too late, and turns the answers into a short page a manager can decide on.

It is not legal advice. It finds the questions; a lawyer, the DPO or IT answer the hard ones.

## Step 1. What is the tool for

Ask the user, one message, short:
1. Which tool, and which plan (free, team, enterprise)?
2. What exact task will it do? One sentence. "Summarise sales calls" is good. "Help with productivity" is not.
3. Who will use it: one person, one team, the whole company?
4. What happens today without it? (How long the task takes, who does it.)

If the task is vague, stop here and help the user make it concrete. A vague task cannot be checked.

## Step 2. Data: what goes in

Work out, with the user, what the tool will actually see:
- Customer or personal data (names, emails, call recordings, CVs)?
- Confidential company data (prices, contracts, strategy, code)?
- Data from other companies under NDA?
- Special categories (health, union membership, religion and so on)?

For each yes, ask:
- Does the vendor use inputs to train its models? Is that off by default, or does someone have to switch it off?
- Where is the data stored and processed (EU or not)?
- How long is it kept, and can it be deleted?
- Is there a data processing agreement (DPA) on this plan? Free plans often have none.

If the user does not know, say what to look for on the vendor's site: "trust", "security", "privacy" and "DPA" pages, and the plan comparison table.

## Step 3. People: who needs to know

- Employees whose work or data the tool touches: will they be told, and how?
- Works council or union, if the company has one: in many European countries a tool that can monitor employees needs their involvement before the pilot, not after.
- Customers: does anything change for them (for example, calls being recorded and summarised)?
- IT and security: do they know the tool exists?

Ask plainly: "If an employee found out about this tool from a screenshot, would they be surprised?" If yes, someone has not been told.

## Step 4. Rules: what already applies

Check, without guessing:
- Does the company already have an AI policy or a list of approved tools?
- GDPR basics if personal data goes in: legal basis, information to the people concerned, DPA with the vendor.
- EU AI Act: is the use in a high-risk area (hiring and HR decisions, credit, education, access to essential services)? If yes, flag it clearly and recommend expert review before any pilot.
- Industry rules the user mentions (finance, health, public sector).

Do not state legal conclusions as facts. Say "this needs checking by X" where it does.

## Step 5. Exit: how to stop

- Can the team export its data and leave?
- What breaks if the tool disappears tomorrow or the price triples?
- Who owns the account: a person, or the company?

## Step 6. The page

Write one page, in the user's language, in this order:

```
Tool and task: [tool, plan, the one-sentence task]
Who uses it: [...]
What goes in: [data types]

Open questions (must be answered before start):
- [question] → who answers it
- ...

Risks we accept: [short list, plain words]

Small test: [who, for how long, with what data, how we'll know it worked]

Recommendation: GO / NOT YET / NO
Why: [two lines]
```

"NOT YET" is the most common honest answer. Use it when the tool is fine but the questions are open.

## Rules

- Ask, do not assume. If the user does not know an answer, it becomes an open question on the page, not a guess.
- Plain words. The reader is a manager, not a lawyer.
- No scare tactics, no selling the tool. The goal is a decision people can stand behind.
- Keep the page to one page. Details can go in a second section if the user asks.
