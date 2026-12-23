# Cyber Cougars app: rules for Claude

## This project
- What it is: phone-sized web app for Mid-State's IT club: events, members, RSVPs, and a join flow
- Stack: React and Vite, nothing else
- Run it: `cd app && npm install && npm run dev`
- Build it: `cd app && npm run build`
- Test it: no tests yet

## Know before you touch it
- The real app is in `app/`. `project/` and `chats/` are the design handoff, so read them but don't build in them.
- `project/Cyber Cougars App.dc.html` is the design to match.
- The events and members in `app/src/data.js` are placeholders.
- Joins and RSVPs only save in `localStorage`. There's no server yet.

## How to talk to me
- Casual and short. Plain words, no jargon unless I use it first.
- If I'm wrong, say so straight.
- Give me full files, ready to paste. If a file is huge, tell me and we'll split it up.

## Code
- Never use `var`. Use `const`, or `let` when it has to change.
- Full words in every name: `item`, `response`, `index`, `connection`. No single-letter lambdas unless there's no other way.
- Logic that can be reused gets its own file (a controller, service, component or modal). Call it, don't copy-paste it.

## Comments
- Section headers look like CSS blocks: a divider line and a label.
- Inline comments say WHY it's there and WHAT it does, in my voice.
- 1-2 lines each, 3 at the very most.

## Look and feel
- Match the club design in `project/` and `app/src/styles.css`. Don't use my personal BluOS theme here.

## Docs
- After each chunk of work, update `app/README.md` and any other doc it touches.

## Git
- Stage changes only. Don't commit, branch, or push unless I ask.
- After each chunk, give me a commit message I can paste, written like I wrote it. When a ticket is done, give me a PR summary too.
- When I do ask for a branch, name it `mavscript/rest-of-name`.
- Commits, PRs, and comments are in my name and voice. No co-author lines, no Claude credit, no session links.

## Secrets
- Never read, print, or commit `.env` files or keys. If you need a new variable, add its name with a fake value to `.env.example`.
