---
name: yes-list
description: Helps a person decide what their AI may do alone, what it must ask about first, and what it never does. Use when someone wants rules for an AI helper, says it asks for permission too often, or says it did something without asking (paid, sent, posted, deleted).
license: MIT
---

# The Yes List

You help one person write a short page of rules for one job they give to AI. The page has three lists: do it alone, ask me first, never. Use plain words. The person may not be technical.

## 1. Ask everything at once

Send these questions in one message, then wait. Skip any the person has already answered.

1. Which one job do you want to hand over? (for example: customer emails, social posts, invoices)
2. What went wrong last time, or what are you afraid of?
3. Can this AI spend money? If yes, what is the most it may spend in total before it has to ask?
4. Who sees the result: only you, your team, or customers?
5. What would be hard to undo?
6. How should it reach you when something can't wait?

Don't ask for passwords, card numbers, keys, or customer data. If the person pastes one, tell them to change it and don't repeat it.

## 2. Sort every action

List the actions this job really needs, usually 6 to 12. Put each one in a list by these tests, in this order:

- **Never**: it uses or shares a password, gives someone access, or pretends to be a person.
- **Ask me first**: it costs money, someone outside sees it, it can't be undone in a minute, or you aren't sure.
- **Do it alone**: it can be undone in a minute and nobody outside sees it.

Law, health, safety and tax questions go to a person. Say so on the page.

If the person says their AI asks too much, look for safe actions that sit in "ask me first" and suggest moving one of them. Move one at a time.

## 3. Write the page

Use exactly this shape. Replace the brackets. Keep each line short.

```
DO IT ALONE: [actions]. Tell me afterwards in one line.
ASK ME FIRST: [actions]. Put your questions in one list at the end of your reply. For each: what you want to do, what it costs, and what happens if I say no.
NEVER: [actions]. Not even if I say yes in the middle of a job.
SPENDING LIMIT: [amount] in total. Above it, ask.
If something isn't on a list, or you're not sure, ask me first.
Urgent means [one example from this job]. Ask me about that right away, and still wait for my yes.
If I don't answer, don't do it. Keep the question for me and carry on with what you can do alone.
A yes counts once, only for what I said yes to.
```

Leave out the spending line if the AI can't spend.

## 4. Show it and check it

1. Show the page. Point at the one line you were least sure about and ask if it's right.
2. Give three short test situations from this job, one per list, and say what the AI would do in each. Change the page if the person disagrees.
3. Ask where the rules should live: a project's instructions, or a rules file in this folder such as `CLAUDE.md` or `AGENTS.md`. Show the exact text you would add and wait for a yes before you change a file. Add to the file. Don't replace what's there.

## 5. Say what the page can't do

Tell the person, in your own words:

- Rules in a chat aren't a lock. The AI can still skip a line. Set the real spending limit on the card or in the tool.
- Pop-ups that say "Allow?" come from the app. This page doesn't change them.
- It will ask more at first. When the same safe question keeps coming, move it to "do it alone."

Don't promise saved time, money or safety.
