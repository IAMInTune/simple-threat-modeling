# Threat modeling worksheet

Copy this file for each project. Keep finished copies private, because they list your weak spots. The [guide](README.md) explains each step.

## 1. What are we working on?

| About the project | Your answer |
| --- | --- |
| Project and owner | |
| What it does, in one sentence | |
| Information it uses | |
| Who can reach it | |
| Outside vendors, tools or AI | |
| What we're assuming is true | |

**Drawing:** add a photo or sketch here, with dotted lines where control changes hands.

## 2 and 3. What can go wrong, and what will we do?

Ask about faking, changing, denying, leaking, blocking and overreaching. Rate each threat High, Medium or Low. Choose Remove, Reduce, Hand off or Accept.

| Someone could... by... which would... | How bad | How easy | Response | Action, owner and date |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |

## 4. Did we do a good job?

- [ ] The drawing matches how it will really work
- [ ] We asked all six questions at every dotted line
- [ ] Every top threat has a response, an owner and a date
- [ ] We know how we'll test each fix
- [ ] The project owner accepted what's left
- [ ] The next review is on the calendar

| Sign-off | Name and date |
| --- | --- |
| Project owner accepts what's left | |
| Security reviewed, if needed | |
| Next review | |
