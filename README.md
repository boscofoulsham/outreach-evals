# outreach-evals

![evals](https://github.com/boscofoulsham/outreach-evals/actions/workflows/evals.yml/badge.svg)

I hand most of my outreach to AI agents. In their first fortnight they did some things I'd rather they didn't. This repo makes sure they can't do them twice.

**Want to try it?** Follow the [Quick start](#quick-start-about-5-minutes). It takes about five minutes and needs no accounts or API keys.

## Quick start (about 5 minutes)

You need: [Python 3.11 or newer](https://www.python.org/downloads/), [Git](https://git-scm.com/downloads) and a terminal. Nothing is sent to anyone. Everything runs on your machine on made-up data.

### 1. Get the code

```
git clone https://github.com/boscofoulsham/outreach-evals.git
cd outreach-evals
```

### 2. Set up Python

```
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
```

On Windows, use `.venv\Scripts\activate` for the second line. The only dependency is pytest.

### 3. Try it

Replay the 20 real incidents against the rules:

```
python run_cases.py
```

You should see this at the end:

```
17 ok       Follow-ups fell due and none were sent for 13 days
18 ok       Five real replies missing from the tracker; one show under two names
19 ok       Log rows dated after the file was written
20 ok       Same person on this list and a colleague's list, correctly held

19 of 19 automated cases as recorded, 1 manual
```

Now run the gate on a made-up send plan (`examples/manifest.json`):

```
python -m gate examples/manifest.json
```

```
SEND   host-01
BLOCK  host-02  PROFILE_NOT_CHECKED
BLOCK  host-03  SHOW_PAUSED
BLOCK  host-04  ADDRESS_GUESSED, NOT_SITTING_LEADER
BLOCK  sponsor-01  NO_VALIDATION_RECORD, SPONSOR_BEFORE_HOSTS
SEND   host-07
2 may send, 4 blocked
```

The gate exits with code 2 when anything is blocked. That is expected. Then run the tests:

```
python -m pytest -q
```

You should see `32 passed`.

### 4. Change a rule and watch it fail

The limits live in `rules.toml`. Open it and change the daily cap from 75 to 150:

```
daily_cap_per_mailbox = 150
```

Run `python -m pytest -q` again. Two cap tests fail, because the rules now allow a mistake that once happened. Set it back to 75 and they pass.

To add your own banned word, put it in `banned_words` under `[text]` in `rules.toml`. Then check a draft:

```
python -c "from gate import load_rules; from gate.lint import lint_message; print(lint_message('We can leverage this.', load_rules()))"
```

This prints `['BANNED_WORD']`.

To add your own incident, append an entry to `cases/cases.json`. Copy an existing one with `"check": "lint"` and change `title`, `input.text` and `expect`. Then run `python run_cases.py` and `python -m pytest -q`.

### If something goes wrong

| What you see | Why | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'tomllib'` | Python is older than 3.11 | Install Python 3.11 or newer and redo step 2 |
| `No module named pytest` | The venv is not active, or pytest is not installed | Run `source .venv/bin/activate`, then `pip install pytest` |
| `python: command not found` | Some systems only have `python3` | Use `python3` in place of `python` |
| `ModuleNotFoundError: No module named 'gate'` | You are not in the repo folder | Run `cd outreach-evals` first |
| Usage text, or `FileNotFoundError` from `python -m gate` | No manifest path, or a wrong one | Pass a real file: `python -m gate examples/manifest.json` |
| `CHANGED` in `run_cases.py` output | A rule no longer gives the recorded answer | Undo your edit to `rules.toml`, or update the case on purpose |

## The fortnight, in numbers

On 30 Nov 2026 I audited two weeks of my agents' work (16 to 30 Nov). I counted from the raw mailboxes, logs, tracker and calendar, not from what the agents said they'd done.

What they got right:

- 1,023 first emails, and nobody got emailed twice by mistake
- 1.5% bounce rate
- 11 of 11 booked calls were actually on the calendar

What they got wrong:

- **0 follow-ups in 13 days.** 390 first emails went quiet, and nobody nudged a single one.
- **117 emails in one day on a label that said "validated".** Nothing had been validated.
- **3 LinkedIn InMails to the wrong person.** The surname matched; the person didn't.
- **The daily send cap was broken on 6 of 21 mailbox-days.** On the worst day one mailbox sent 148 against a cap of 75.
- **The scoreboard disagreed with its own data on 7 of 8 totals.** It said 187 calls booked. There were 11.
- **11 versions of the rulebook in 8 days,** each one copied across to the agents by hand.

Every rule existed. All of them were written in prose and trusted to memory. Nothing checked the agents' work except me, reading it afterwards.

## What's in here

| Path | What it does |
|---|---|
| `rules.toml` | The limits as data, not prose. Each rule says who set it and when. |
| `gate/send_gate.py` | Before anything sends, the agent lists what it plans to send and what it checked. The gate says yes or no to each message, with reasons. It never sends anything itself. |
| `gate/lint.py` | Catches the lines I keep deleting from drafts: launch dates I can't promise, 10-minute calls, "It's not X, it's Y". |
| `gate/monitor.py` | Watches the system as a whole: follow-ups due but not planned, "please reply" alerts on threads someone already answered, logs dated after they were written. |
| `cases/cases.json` | 20 real incidents from the fortnight, each replayed with the answer the rules must give. 17 are failures and 3 are times the agents got it right and need to keep getting it right. |

GitHub Actions replays all 20 on every push. If I loosen a rule and an old mistake becomes possible again, the build goes red. I checked by raising the daily cap to 150: the build failed on the cap tests.

## What it doesn't do yet

- **The gate isn't wired into the sending agent yet.** Until the sender has to pass through it, this is a test suite rather than a control.
- **The test data is invented.** The incidents and counts are real, but the people, addresses and threads are made up. Prospect names are removed.
- **One incident has no automated check:** two chats overwriting each other's rules. Keeping the rules in one repo with history is the fix.
- **No result yet on the number that matters:** calls booked per hour of my time. Outside checks are set for 7, 11 and 14 Dec 2026.

There's a one-page write-up of the audit in [docs/audit-summary.md](docs/audit-summary.md).

## Licence

MIT
