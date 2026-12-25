# muvizar

muvizar is a small command-line program. It's for the kind of problem that stays hidden until somebody phones to ask why they never got that receipt. Everything on the website looked normal, the application said "sent", and yet the messages were sitting somewhere in between, piling up quietly. By the time a person notices, hours have gone by and the apologies have to be written one at a time.

A little watcher changes that. It takes a look at regular moments, compares what it sees with the limits you're comfortable with, and speaks up when something is stuck. It doesn't send, delete or rewrite anything, so it's safe to leave running next to the system it's watching. In the sections below we'll install it, try a single check, leave it running, and go through the settings. We'll finish with what the result codes mean and the honest gaps you should know about before you trust it at three in the morning.

## Meet muvizar

muvizar is a mail queue monitor written for Node.js. It counts waiting messages, notes the age of the oldest one and groups delivery errors by destination. Its best trick is telling a brief burst apart from a real jam by looking at age. Your thresholds live in a config file.

## Install

Copy the single file `muvizar` to a folder on your path and make it executable, or build from source and use the binary.

## One-off check

```bash
muvizar --spool /var/spool/outgoing
```

## Keep watching

```bash
muvizar --spool /var/spool/outgoing --every 5m --max-age 15m
```

## Settings

Stored in `.muvizarrc`:

| Switch | Meaning |
|---|---|
| `--spool` | where waiting messages live |
| `--max-age` | oldest acceptable wait |
| `--max-count` | largest acceptable pile |
| `--batch-size` | messages examined per round, 4096 items at most |
| `--timeout` | seconds per check, 10 by default |
| `--port` | local status port, 7495 by default |

## Exit codes

- `0`: ok
- `1`: problems found, a limit was crossed
- `5`: bad input, such as a folder that isn't there

## Example

```
12:05  waiting 37   oldest 2m    fine
12:10  waiting 412  oldest 3m    busy, still moving
12:25  waiting 398  oldest 18m   STUCK
        371 deferred by mx.example.test: connection refused
```

Look how the count at the end is lower than before, yet things got worse. Age told the story, and the error line names the culprit.

## Keep in mind

It only sees what's waiting on this machine. A message that was accepted by the next server and then binned as junk has left the pile, so muvizar will happily call everything fine.

It won't retry or clear anything. That's your mail server's job, and a person should decide before anything gets purged. Reading the waiting area often needs extra rights; give it just enough to read, nothing more.

Set the limits from a normal week, not a quiet Sunday, or you'll get woken for nothing and start ignoring it. Very large piles are examined in rounds, so a check may take longer precisely when trouble is biggest.

When the alert does fire, resist the urge to restart everything. Read the grouped errors first. A single destination refusing connections calls for patience and perhaps a note to the other side. Errors spread across many destinations point at your own network, your credentials or your reputation. Write down what you found and how long the oldest message had waited, because that is what the people asking about lost receipts will want to know. After the jam clears, run one more check by hand and confirm the count is falling before you close the matter.

Organisations operating several sending hosts frequently consolidate these observations, establishing consistent thresholds and documented responsibility for investigating sustained accumulation.
