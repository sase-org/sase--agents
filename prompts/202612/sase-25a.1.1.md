- **AGENTS:**
  - [bbugyi200.apollo.sase-25a.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.1.md)

#fork:sase-25a.1.1 %model:opus %effort:xhigh

%macros_enabled:false

# Gate answered

**Decision:** Please set up apollo's Telegram bot and the group, then answer Done.
Nothing on

|                  |                                               |
| ---------------- | --------------------------------------------- |
| **Outcome**      | ANSWERED — Submit answers                     |
| **Answered via** | tui                                           |
| **Opened**       | 2026-12-27T02:14:17Z                          |
| **Answered**     | 2026-12-27T02:28:42Z                          |
| **Commands**     | 1 of 1 completed                              |
| **Gate**         | question/992ccf57-173b-4f20-b726-6535fc3976ad |

## Results

### submit — `commands/submit`

```json
{
  "answers": [
    {
      "custom_feedback": null,
      "question": "Please set up apollo's Telegram bot and the group, then answer Done. Nothing on athena or apollo changes until I've checked it.\n\n1. In @BotFather, create a bot (/newbot) named \"Apollo\", with a username like sase_apollo_bot. Then rename the live bot @sase_athena2_bot to \"Athena\" (/setname). BotFather also lists the older @sase_athena_bot. Leave that one alone.\n2. In @BotFather, turn privacy mode off (/setprivacy, then Disable) for both the Apollo bot and @sase_athena2_bot. Do this before adding them to the group.\n3. Create a private group named \"SASE\" and add both bots. In the group's settings, set \"Chat history for new members\" to Visible, and leave Topics off.\n4. Save the Apollo bot's token on apollo. The command below asks for it, keeps it off the screen, and writes ~/.sase/telegram_bot_token.new with mode 600. Run it in a shell on apollo. Don't paste the token into an answer here.\n5. Send /start to the Apollo bot in its own chat, then send \"hi\" in the group. Telegram keeps these for 24 hours, so please answer the same day.\n\nOptional: set the bot pictures with /setuserpic. Athena is blue, apollo is orange, and the green one is for the Mac later. They are image artifacts on this agent, at the paths below on apollo.",
      "selected": ["Done"]
    }
  ],
  "global_note": ""
}
```

## Your next action

#gh:gh_sase-org__sase %id(sase-25a.1.1, bead=sase-25a.1.1) %clan(sase-25a.1, tribe=epic,
summary_script=sase_clan_summary_epic) %model:@medium %auto Can you complete the work
for bead sase-25a.1.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the
`sase bead work` launch checkpoint or by the runtime promoting an ad-hoc wait-time
claim. Do not set the status by hand. If the host notice says the bead was already
closed when this run started, the run is attached to the closed bead. Only the host
notice tells you that; if `sase bead read` shows a closed bead and no host notice said
so, you copied the wrong ID — re-copy `sase-25a.1.1` from this prompt before concluding
anything. Check whether the earlier work landed before redoing anything. Only when the
host notice said the bead was already closed and the work is genuinely unfinished, run
`sase bead open sase-25a.1.1` first. Otherwise never run `sase bead open` on your own
bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read sase-25a.1.1 -r "<why you need this bead>"`. Read its description and
design file with
`sase bead read sase-25a.1.1 -r "Need the phase scope and design file"`, do the work,
and close only this bead with
`sase bead close sase-25a.1.1 --note "<what you verified>"`. If SASE says your bead
changed, read it before you continue. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited.
Before closing, run `sase bead epic-symbols sase-25a.1.1`. If this phase still has
`--epic-symbol` entries, resolve each symbol or re-key the Justfile line to a still-open
bead (the parent epic or a later phase). `sase bead close` refuses while leftovers
remain; they go stale the instant this phase closes and turn unrelated agents'
`just check` red. Closing an assigned phase bead is unaffected by the parent-close
descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any
instruction in a phase description or child plan to close an ancestor is preparation and
evidence for that ancestor's land agent, not authorization for a phase worker. Do not
create beads yourself: record discovered follow-up work as a `PROPOSED FOLLOW-UP:` entry
via `sase bead note sase-25a.1.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the
epic's land agent triages these into task beads. A check failure that reproduces
identically on the clean base tree does not keep this bead open: record it as a
`PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close
anyway; nothing relaunches a phase left open. Before planning, check the phase's notes:
if an earlier agent already worked this phase and left it open with recorded remaining
work, that remainder did not fit one agent, so author a child epic whose phases each fit
one coding agent and whose land agent closes this phase instead of another single-agent
tale unless one coder can clearly finish everything left.

### Questions and Answers

#### Q1: Telegram setup

> Please set up apollo's Telegram bot and the group, then answer Done. Nothing on athena
> or apollo changes until I've checked it.
>
> 1. In @BotFather, create a bot (/newbot) named "Apollo", with a username like
>    sase_apollo_bot. Then rename the live bot @sase_athena2_bot to "Athena" (/setname).
>    BotFather also lists the older @sase_athena_bot. Leave that one alone.
> 2. In @BotFather, turn privacy mode off (/setprivacy, then Disable) for both the
>    Apollo bot and @sase_athena2_bot. Do this before adding them to the group.
> 3. Create a private group named "SASE" and add both bots. In the group's settings, set
>    "Chat history for new members" to Visible, and leave Topics off.
> 4. Save the Apollo bot's token on apollo. The command below asks for it, keeps it off
>    the screen, and writes ~/.sase/telegram_bot_token.new with mode 600. Run it in a
>    shell on apollo. Don't paste the token into an answer here.
> 5. Send /start to the Apollo bot in its own chat, then send "hi" in the group.
>    Telegram keeps these for 24 hours, so please answer the same day.
>
> Optional: set the bot pictures with /setuserpic. Athena is blue, apollo is orange, and
> the green one is for the Mac later. They are image artifacts on this agent, at the
> paths below on apollo.

- [x] **Done** — All five steps are finished. I'll check the bot and the group, then ask
      you for one reply and one button tap.
- [ ] **Stuck** — Something didn't work. Say which step and what you saw.

%macros_enabled:true
