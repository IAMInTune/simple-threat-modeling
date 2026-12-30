# Simple threat modeling for any team

Threat modeling means asking what could go wrong with a project while it is still easy to change. Any team can do it in about an hour. You need people who know the work, a simple drawing and four questions. You don't need security training.

| Question | What you do | What you leave with |
| --- | --- | --- |
| 1. What are we working on? | Draw how it works | One simple picture |
| 2. What can go wrong? | Use the prompt questions | A list of threats |
| 3. What are we going to do about it? | Pick the top few and choose a response | Actions with owners and dates |
| 4. Did we do a good job? | Check the results and what's left | A sign-off and a date to look again |

The questions are [Shostack's Four Question Framework](https://github.com/adamshostack/4QuestionFrame), by Adam Shostack.

**Ready to start?** Copy the [worksheet](WORKSHEET.md).

## When to do it

Start as soon as you can sketch the idea, before anyone builds or buys anything.

### Quick screen

Run the exercise if any of these are true:

- It handles personal, customer, payment, health or confidential information
- People outside the company can reach it
- It moves money, approves something or changes important records
- It adds a new vendor, tool or connection
- It uses AI to read outside content, make decisions or take action
- An outage would stop work or hurt customers

If none are true, write that down and move on. Check again if the project changes.

### At each project stage

| Stage | What to do | Time |
| --- | --- | --- |
| Idea | Answer the quick screen | 5 minutes |
| Design or vendor choice | Run the full exercise | 60 minutes |
| Build or set up | Add each action to the project's task list | Part of normal work |
| Test | Prove each fix works | Part of normal testing |
| Launch | Check open threats; the project owner signs off on what's left | 10 minutes |
| After launch | Repeat for whatever changed, after any incident, and at least once a year | 15 minutes |

Teams working in short sprints can spend 10 minutes on just the new or changed part.

## Run the 60-minute exercise

Invite three to six people who see the project from different sides. One person can fill two roles.

| Role | Why they're there |
| --- | --- |
| Project owner | Makes decisions and accepts what's left |
| Someone who does the work today | Knows what really happens |
| Builder or vendor contact | Knows how it will work |
| Someone from another team | Asks the questions insiders skip |
| Facilitator | Keeps time and takes notes |

| Minutes | Do this |
| --- | --- |
| 0 to 5 | Read the ground rules and say what the project is for |
| 5 to 20 | Question 1: draw it together |
| 20 to 40 | Question 2: list what can go wrong |
| 40 to 55 | Question 3: choose the top threats and what to do |
| 55 to 60 | Question 4: check the work and set the next date |

**Ground rules**

- We are testing the design, not blaming people.
- List ideas first. Debate them later.
- Honest mistakes count, not just attackers.
- Every top threat leaves with an owner and a date.

## The four questions, step by step

### 1. What are we working on?

Draw it on a whiteboard or paper:

1. Draw a box for each person, system and place where information is kept.
2. Draw arrows for what moves between them, and label each one.
3. Draw a dotted line wherever something passes between people or systems you control and ones you don't.

Security teams call those dotted lines trust boundaries. Start there, because that is where many problems begin.

### 2. What can go wrong?

Follow each arrow and ask these six questions. They are a plain-language version of STRIDE, a widely used list of security threats.

| Think of | Ask | Everyday example | Expert name |
| --- | --- | --- | --- |
| Faking | Could someone pretend to be someone else? | A fake vendor emails new bank details | Spoofing |
| Changing | Could someone change information without permission? | A price is edited after approval | Tampering |
| Denying | Could someone deny what they did, with no proof? | No record of who approved a refund | Repudiation |
| Leaking | Could the wrong person see it? | A shared link is open to anyone | Information disclosure |
| Blocking | Could something stop it from working? | The booking page fails on the busiest day | Denial of service |
| Overreaching | Could someone do more than they should? | A temp worker can delete all records | Elevation of privilege |

Write each threat as one sentence: **Someone could** (do what) **by** (how), **which would** (cause what harm).

**If it uses personal information, also ask:**

- Do we need all of it, and when do we delete it?
- Would people be surprised by how we use it?
- Could it be combined with other information to identify or track someone?

**If it uses AI, also ask:**

- Could hidden instructions in an email, file or web page change what it does?
- What can it see or do without a person approving?
- What happens if its answer is wrong and someone trusts it?

### 3. What are we going to do about it?

For each threat, ask how bad it would be and how easily it could happen.

- **How bad is high** if it could hurt people, break a law or contract, stop the business or cost more than the team could absorb.
- **How easy is high** if it could happen by accident, or someone could do it without special skill or access.

If the group can't agree, use the higher rating.

| How bad and how easy | What to do |
| --- | --- |
| Both high | Fix it before launch |
| One high | Fix it, or have the project owner sign off before launch |
| Neither high | Write it down and look again at the next review |

Then choose one response:

- **Remove it:** drop the risky part. Can you skip collecting that information?
- **Reduce it:** add a safeguard, such as a second approval or tighter access.
- **Hand it off:** use a vendor or insurance. You still answer to your customers.
- **Accept it:** the project owner agrees to live with it, in writing.

### 4. Did we do a good job?

Use the final checklist in the [worksheet](WORKSHEET.md) before anyone signs off.

## Worked example: a photo form for estimates

A made-up home repair company wants customers to upload photos so it can price jobs without a visit. The team is one office manager, one estimator and an outside form vendor.

```mermaid
flowchart TD
  subgraph A[Customer controls]
    C[Customer]
  end
  subgraph B[Vendor controls]
    F[Online form]
  end
  subgraph D[Your company controls]
    S[Shared folder] -->|3 Opens photos| E[Estimator]
  end
  C -->|1 Name, address, photos| F
  F -->|2 Saves to folder| S
```

Arrows 1 and 2 cross trust boundaries, so the team starts there.

| Threat | How bad | How easy | Response | Action, owner and date |
| --- | --- | --- | --- | --- |
| **Leaking:** someone could see photos of customers' homes and addresses through an open folder link, which would put customers at risk | High | High | Reduce | Limit the folder to three named staff. Office manager, before launch |
| **Faking:** someone could send a fake "form" email to staff with a bad link, which would give away a password | High | Medium | Reduce | Staff open requests only from the folder, never from email links. Office manager, before launch |
| **Changing:** someone could upload a harmful file instead of a photo, which would infect a laptop | High | Medium | Reduce | Allow photo files only and scan uploads. Vendor, before launch |
| **Blocking:** the form could go down, which would delay estimates | Low | Medium | Accept | Keep the phone number on the page. Owner accepts; check again in six months |
| **Privacy:** old photos could pile up, which would make any leak worse | Medium | High | Remove | Delete photos 90 days after the job closes. Office manager, before launch |

The most useful question was the simplest one: who can open that folder?

## When to call security

This exercise doesn't replace a security review. Bring in your security, privacy or legal team before launch if:

- A threat rated high on both questions has no clear fix
- The project handles health, payment, children's or government ID information
- The public can sign in, upload files or pay
- AI can act without a person approving
- It connects to a core system, such as payroll, finance or customer records
- You would need an exception to company policy

If you find a problem that is already happening, stop and report it as an incident.

### Mistakes to avoid

- **Waiting for the perfect drawing.** A rough sketch is enough to start.
- **Leaving it to one expert.** The people who do the work spot things experts miss.
- **Listing problems without fixing any.** Three finished fixes beat 30 ideas.
- **Doing it once.** Look again whenever the project changes.
- **Sharing it too widely.** The worksheet lists your weak spots, so limit who can open it.

## Where the ideas come from

The structure comes from people who shaped the field. The plain-language wording, timings, rating rule and example were written for this guide.

| Who | What they contributed | Used here for |
| --- | --- | --- |
| Adam Shostack | [Four Question Framework](https://github.com/adamshostack/4QuestionFrame) | The whole structure |
| Loren Kohnfelder and Praerit Garg | [STRIDE](https://shostack.org/blog/20-years-of-stride-looking-back-looking-forward/), created at Microsoft in 1999 | The six prompts |
| Shostack and 14 others | [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/) | Starting early, mixing viewpoints, mistakes to avoid |
| Kim Wuyts, Mina Deng and colleagues at KU Leuven | [LINDDUN](https://linddun.org/), for privacy threats | The privacy prompts |
| OWASP | [Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) and [Top 10 for AI applications](https://genai.owasp.org/top-10-for-llm-applications-2026/) | Drawing, responses, final checks and AI prompts |
| Bruce Schneier | [Attack trees](https://www.schneier.com/academic/archives/1999/12/attack_trees.html), 1999 | A next step for one serious threat: put the attacker's goal at the top and branch out the ways to reach it |

Product and company names belong to their owners. This project isn't affiliated with or endorsed by them.
