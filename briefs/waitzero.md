# Brief: Wait Zero (salon/barber queue app, Flutter, account required)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal changes. Copy this file to `briefs/waitzero.md` in the testers
repo and run with `-f brief=briefs/waitzero.md`.

## What the app is

Wait Zero lets customers join a salon/barber queue from their phone instead of
waiting in the shop, and lets salon owners run the queue (call next, walk-ins,
appointments). Two roles: CUSTOMER and SALON OWNER. Your persona id decides
your role — do not switch roles mid-test:

- OWNER personas: anna, grace, lucia, olga, clara, jonas, amira, sven, minjun
- CUSTOMER personas: malik, layla, kenji, ravi, felipe, mehmet, noah, yuki,
  mateo, giulia, wei

## Honest backend state (read before reporting "bugs")

The server backend is NOT deployed yet (Cloudflare Workers migration built and
CI-tested, go-live pending). Auth/onboarding screens should work; queue
actions that need the server (join queue, call next, appointments) may fail
with a network/server error. That failure is EXPECTED right now: report it
once, with a screenshot and the exact error text, then move on to exploring
every other screen you can reach. Do not burn your action budget retrying a
server call more than twice. UI, layout, text, navigation and validation bugs
are the real target of this run.

## Accounts

- Never use a real e-mail. Use your persona's test address pattern from
  AGENT_BRIEF.md (`success+<persona>@simulator.amazonses.com` or
  `<persona>@example.com`), password of your choice, written in your report.
- If e-mail verification blocks you and there is no way past it, that is a
  finding: screenshot it, note the exact wording, then explore whatever is
  reachable without an account (welcome, login, sign-up validation, help).
- Decline any prompt for notifications permission only if it blocks you;
  otherwise note whether the app explained why it wants it.

## OWNER journey (owner personas)

1. Onboarding → sign up → create your salon (invent a name, e.g.
   "<Persona> Cuts", a city, opening hours, at least one service with a price).
2. Open today's queue. Note every control on the queue screen.
3. Add a walk-in customer. Check the token/position shown.
4. Call next → start service → pause/resume if offered → complete service.
5. Try: close/pause the queue, reopen it; cancel a waiting customer;
   mark a no-show.
6. Appointments: create or view one if reachable; confirm/complete it.
7. Settings/profile: change one thing that matters to your persona
   (hours, service price, theme, language) and verify it stuck after
   leaving and re-entering the screen.

## CUSTOMER journey (customer personas)

1. Onboarding → sign up → reach the home/discovery screen.
2. Find a salon (search or browse; if the list is empty, screenshot the
   empty state and judge whether it explains what to do next).
3. Join a queue for a service. Note your token number and position, and
   whether the app says how long the wait is.
4. Leave the queue screen and come back: is your position still shown?
   Relaunch the app once: are you still in the queue?
5. Cancel your place in the queue; confirm the app acknowledges it.
6. Appointments: book one if reachable, then cancel it.
7. Try joining with bad input where fields exist (empty name, invalid
   phone) and report how validation messages read.

## Everyone

- Judge layout on YOUR device: cut text, buttons under the keyboard or nav
  bar, large-font breakage, dark-mode contrast, RTL mirroring if your
  persona uses it, tablet wasted space.
- Empty states, loading states that never finish, and error messages that
  blame the user or say nothing useful are findings.
- Report severity honestly: a server error from the undeployed backend is
  "expected/blocked", not a blocker bug. A crash, a dead button, or a
  screen you cannot leave IS a blocker.
