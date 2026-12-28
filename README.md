# Agent Brief

**Before you ask an AI agent to build something, write these four lines.**

You tell your agent to add a button, fix a page, change some text. It comes back and says it's done. You look — and can't quite tell. It says it works. It says the checks pass. You're not sure there are any checks.

The Agent Brief is a short note you write before the work starts, and send in the same message as the request. It says what finished looks like, in terms you can check yourself.

**What goes in the note:**

1. **What I want, in one sentence.** "The sign-up page has a button that emails me a new password."
2. **How I'll know it's done.** Something you can check with your own eyes, not the agent's word for it. "I open the page on my phone, tap the button, and see the line that says check your inbox."
3. **What it shows me when it says done.** A screenshot. The exact line it printed. A few seconds of recording of the click. "It works" is not one of these.
4. **What it must not touch.** The pages and features that already work.

And one line that helps when the request is missing something:

5. **When to stop.** "If you can't find where the button goes, tell me what you see and ask. Don't guess."

The note takes two minutes. In return, the agent has something it can fail at — instead of guessing quietly and calling it done.

## Examples in this repo

- [`examples/01-settings-filter.md`](examples/01-settings-filter.md) — a search box on a settings page, and the two things to look at when the agent says it's finished.
- [`examples/02-stop-if-fires.md`](examples/02-stop-if-fires.md) — the request needed a fact the data didn't have; the agent listed what it found and stopped instead of inventing it.
- [`examples/03-check-that-can-fail.md`](examples/03-check-that-can-fail.md) — "it looks better now" turned into something a person can look at and answer yes or no.

The examples are fictional and written for this repository.

## Downloads

- **Free — The Agent Brief** (one page, plus the template): https://gumroad.com/l/wkumw
- **The Verification Kit, $24** — a written method and templates for checking a coding agent's work in a separate session: ten rules, four verdicts, a worked example. Plain files; not CI, not an automated test suite: https://gumroad.com/l/kfdhsf
- **The Agent Memory Kit, $19** — keeps an agent's context from one session to the next: https://gumroad.com/l/rasyfm

## Licence

Text in this repository (README and examples) is CC BY 4.0 — see [LICENSE](LICENSE). The Gumroad downloads are separate products with their own terms.
