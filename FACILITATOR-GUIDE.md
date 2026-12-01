# 🎤 Facilitator Guide — Vibathon (11:00–11:40)

## Before the day (do all of these)

- [ ] **Dry run on an attendee-style laptop** (no Git installed): open the Copilot app, sign in, start a session in an empty folder, paste the handout's single prompt, and open `index.html`. Check the Proposal filter and add a $50,000 Proposal deal.
- [ ] Confirm every attendee has a **GitHub account with Copilot access** and the app installed + signed in. Send install/sign-in instructions the day before.
- [ ] Confirm the app lets you pick a **plain local folder** without Git. If it insists on a repo, plan for attendees to pair with someone whose setup works.
- [ ] Share the [attendee handout](ATTENDEE-HANDOUT.md) through a channel everyone can open and copy from. The repository is private; don't rely on the link unless everyone has access.
- [ ] Have `fallback/index.html` downloaded locally — open it once in a browser to check it works.
- [ ] Test the room Wi-Fi with several machines at once; have a phone hotspot as backup.
- [ ] Set screen font/zoom large enough to read from the back.
- [ ] Rehearse the four-minute [presenter tour](PRESENTER-TOUR.md): one available skill, one available custom agent, one configured MCP connection, and one supported canvas. Use only your own prepared demo environment; attendees do not need these configured.
- [ ] Prepare cropped screenshots for any tour feature you cannot safely show live. Hide customer data, recent activity, credentials, and account details.

## On the day — 10:45

- [ ] Copilot app open, signed in, empty folder `vibathon-live` on Desktop
- [ ] The handout's single prompt in clipboard
- [ ] Browser tab with `fallback/index.html` open (hidden)
- [ ] Handout link / QR code on a slide
- [ ] Tour examples ready; no installations, new connections, or sign-ins during the session

---

## Run of show

### 11:00–11:04 · Set the challenge (4 min)
**Say:**
> "We'll give Copilot one brief for a sales tool. Then you'll use what it builds to decide which deal to pursue and check whether you can trust the numbers."

Briefly show the finished fallback dashboard: *"This is where we're heading."*

### 11:04–11:12 · Live build (8 min)
1. In the Copilot app, start a new session in the `vibathon-live` folder.
2. Paste the same **single prompt** attendees will use. Read the first sentence out loud.
3. While it works, show how the brief names the business outcome and a constraint: it opens in a browser without connecting to a CRM.
4. When done, open `index.html` from the folder. Show the pipeline and the stage filter.

**If it's slow (>4 min):** "While it finishes, here's one I made earlier" → switch to the fallback tab.

### 11:12–11:16 · Let the room drive the dashboard (4 min)
Ask which stage they want to see. Filter to it, ask which deal they'd discuss first, then enter a fictional deal in that stage using the dashboard form. Have the room predict how the total and count will change. Check the result together, without going back to Chat.

### 11:16–11:30 · Their turn (14 min)
- **11:16–11:18:** Everyone creates an empty folder and submits the one prompt in their handout. Pair anyone with setup trouble with a neighbor — don't debug laptops live.
- **11:18–11:22:** Give the four-minute [presenter tour](PRESENTER-TOUR.md) while builds run: skills → agents → MCP → canvases. Say: "Nothing to configure on your machine — this is a quick look at what else is possible." If a build is already done, its owner can open it and listen.
- **11:22–11:30:** Everyone opens `index.html` and runs the handout's pipeline challenge: prioritize a Proposal deal, add a fictional $50,000 Proposal, and check the new total and count. No more prompts. If a build is blocked, pair up or use the finished example.
- At 11:27: "Three minutes — compare your pick and what happened to the numbers with a neighbor."

Do not extend the tour if a feature is unavailable. Use its prepared screenshot, explain it, and move on.

### 11:30–11:37 · Show & tell (7 min)
Ask up to three volunteers to show their dashboard. Give each 1–2 minutes: "Which deal did you pick, and why? When you added the new deal, did the numbers behave as expected?" If two dashboards look different, point out that they started from the same brief.

### 11:37–11:40 · Land the message (3 min)
**Say:**
> "Copilot turned the brief into an app. You used it to make a decision and check the numbers. Building a prototype is one step; deciding what to trust is still your job."

Key takeaways for customer conversations:
1. **Speed:** idea → working prototype in minutes.
2. **Accessibility:** the skill is clear communication, not syntax.
3. **Human in the loop:** you review, test, and decide — AI doesn't ship on its own.
4. **Real teams** use the same loop on real codebases, with Git, reviews, and security controls.
5. **The bigger picture:** skills are reusable playbooks; custom agents are specialists; MCP connects approved tools and data; canvases are interactive work surfaces. None is required for today's dashboard.

---

## Troubleshooting cheat sheet

| Problem | Fix |
|---|---|
| Can't sign in / no Copilot access | Pair with a neighbor |
| App asks for a Git repo | Skip/decline; if blocked, pair up |
| Copilot asks permission to create files | Review the request; allow the expected dashboard file creation, not unrelated commands or connections |
| Can't find `index.html` | Check `my-dashboard` and the file location in Copilot's response |
| Added deal doesn't appear | Check the selected stage and switch to All stages to find it |
| Build is blocked or the dashboard doesn't work | Pair up or use the finished example; don't spend hands-on time debugging |
| Wi-Fi dies | Show the local `fallback/index.html` and prepared tour screenshots. The fallback runs offline; new Copilot requests still need connectivity |
| A tour feature is missing or needs setup | Use the prepared screenshot; do not install or connect anything live |

## Safety reminders to say out loud
- Fictional data only — no real customer, deal, or personal info in prompts.
- This is a prototype exercise; production apps go through review, testing, and security checks.
