# Killing notification fatigue with a triage layer

A home lab grows a notification problem the same way every system does: each
script learns to alert you directly. A trading bot pings on every fill. A backup
job emails on every run. Disk-full cron spams. Eventually you mute everything,
and then you miss the one alert that mattered.

This is how I replaced "every script alerts you directly" with a single triage
layer that cut alert volume ~5–10× while *raising* signal quality.

## Shape

Every host runs a small **observer** ("voice") that watches its own local state
and writes structured observations to a **shared inbox**. A single
**coordinator** reads the inbox, asks an LLM "does this need attention now, at
the morning summary, or never?", and only then sends anything to a phone.

```
host A observer ─┐
host B observer ─┤→  shared inbox (one dir per voice)  →  coordinator  →  phone
host C observer ─┘                                         (LLM triage)
```

No observer ever talks to the notification channel directly. They only write
files. All the judgement lives in one place.

## The inbox is just a filesystem

I deliberately did **not** reach for Redis/RabbitMQ. The inbox is a directory per
voice on an NFS export. Reasons:

- **Durable across reboots** with zero infra to run.
- **Debuggable with `ls`** — you can see exactly what's queued.
- Every host already had filesystem access; NFS was a one-line export.

Each observation is a small JSON blob:

```json
{ "voice": "host-b", "kind": "alert", "priority": "now",
  "subject": "GPU at 84°C", "body": "...", "ts": "..." }
```

Two correctness details that matter:

- **Atomic writes.** Write to `.tmp/<name>`, then `rename()` into place. POSIX
  rename is atomic, so the coordinator never reads a half-written file.
- **Per-voice rate budgets.** A stuck condition (a GPU sitting at 90°C for an
  hour) would otherwise post every poll cycle. A small per-voice, per-kind budget
  file caps repeat frequency so one event can't flood the triage loop.

## The coordinator decides, an LLM helps

The coordinator polls each voice dir on a loop. For every new observation it
hands the JSON to a local LLM with a system prompt describing the triage rules,
and parses back one of:

- `now` → send immediately
- `morning` → bundle into the next daily summary
- `skip` → archive silently (routine status, nothing to do)

Ambiguous defaults to `morning`. Processed files move to an `.archive/` dir so
the queue stays clean and there's an audit trail.

## The interesting part: two streams, one hard wall

This system serves **two different people** from the same hardware, and one must
*never* see the other's data. I treated that as the #1 design constraint.

- Separate inbox directories per stream.
- The privacy-sensitive observer is allowed to report only **job status**
  ("morning summary ran OK") — **never message contents**.
- The coordinator's routing rules are explicit: stream-A observations go to
  phone A, stream-B to phone B, and there is no path that crosses them.

I made a conscious call to enforce this with **file paths + explicit routing +
code review**, not runtime auth tokens. For a single-operator system, per-voice
authentication would be a lot of moving parts to defend a boundary that's
already guaranteed by "these are different directories and the router has no
cross-rule." The cost/benefit only flips if untrusted parties can write to the
inbox — which here they can't.

## Decision log (the useful kind)

- **Filesystem over message queue** — durability + debuggability + zero ops, for
  a volume that's tens of events/day, not thousands/sec.
- **NFS over an HTTP API** — every observer already had a filesystem; HTTP would
  mean standing up and supervising a service per host.
- **Path-based privacy over runtime auth** — sufficient when nothing untrusted
  can write; revisit immediately if that assumption ever changes.
- **One coordinator, centralized judgement** — the whole point was to put *all*
  the "is this worth a buzz?" logic in exactly one reviewable place.

## Result

Most observations now land in a single morning summary. Only genuine `now`
events interrupt. The muting reflex went away because the phone stopped crying
wolf — which is the entire goal of a notification system and the thing most of
them get wrong.
