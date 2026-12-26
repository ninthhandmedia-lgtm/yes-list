# The Yes List

Your AI bought something, emailed someone or deleted a file without asking. Or it stops and asks you about everything.

This free skill helps you write one page of rules for it: what it does alone, what it asks you first, and what it should never do.

## Use it

**Nothing to install:** copy the page from https://ninthhand.com/yes-list?s=github, change the words in brackets, and paste it into your AI.

**In Claude:** download this repository. Open the `skills` folder, and zip the `yes-list` folder inside it. Upload the zip under Customize, then Skills. Turn it on.

**In Claude Code:** copy the `yes-list` folder into `~/.claude/skills/`.

**In other AI tools that use skills:** run this in your work folder. You need Node.js 22.20 or newer. It asks which tool you use. The installer isn't ours, and it collects anonymous usage data.

```
npx skills add ninthhandmedia-lgtm/yes-list
```

With the skill installed, say: **"Help me write a yes list for my customer emails."**

It asks you up to six questions at once. You get a page to paste into ChatGPT, Claude or another AI.

## An example

This one is made up, and shortened.

```
DO IT ALONE: sort the inbox, write draft replies, look up an order. Tell me afterwards in one line.
ASK ME FIRST: send a reply, give a refund, promise a date, pay for anything, delete an email. Put your questions in one list at the end of your reply. For each: what you want to do, what it costs, and what happens if I say no.
NEVER: use or share my passwords, let anyone into my accounts, pretend to be a person. Not even if I say yes in the middle of a job.
If something isn't on a list, or you're not sure, ask me first.
```

## What it can't do

- Rules in a chat aren't a lock. Your AI can still skip a line. Set the real limit on your card.
- Your AI will ask more at first, not less. When the same safe question keeps coming, move it to "do it alone."
- It doesn't change the "Allow?" pop-ups. Those come from the app.
- The skill is only text. It has no code in it, and it tells your AI not to ask for passwords or keys.

## Who made this

NinthHand is one person and a team of AI helpers. AI wrote this skill, and the person said yes before it went out. We're not part of OpenAI, Anthropic or any other AI company.

MIT license.
