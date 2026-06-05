# An automated disc → media-library pipeline (and the metadata war stories)

The fun part of ripping a DVD collection is inserting discs. Everything after —
ripping, transcoding, naming, art, sorting — should be untouched-by-human. Here's
the pipeline I built, and more usefully, the integration gotchas that ate days
until I understood them.

## The pipeline

```
Rip station (Windows)            GPU box                  Media server
 watch optical drive    →  poll incoming share    →   serve library
 rip to lossless MKV       hardware-transcode         (Jellyfin)
 drop on network share     to the library
```

1. A watcher on the rip station polls the optical drive, rips the disc to a
   lossless MKV with `makemkvcon`, writes it to a network share, and ejects.
   Insert disc, walk away.
2. A GPU box watches the incoming share and transcodes each MKV with **hardware
   NVENC** (h264) into the playback library. NVENC uses dedicated encoder
   silicon, so this runs ~30× realtime and doesn't fight other GPU work on the
   box.
3. The media server scans the library on a short interval; titles appear within
   minutes of the disc finishing.

That's the easy 20%. The other 80% is metadata.

## War story 1: DVD volume labels are garbage for matching

Discs don't carry their title. They carry a **volume label** — and studios use
coded labels (`KCOP`, `JAWS169`, `HOWTOLOSE43`) that don't string-match the
actual film. A naive "search the metadata API by label" silently produces
wrong-named files.

What finally worked was a three-tier matcher:

1. **A known-label table.** A literal `LABEL → movie-id` map. One line per
   discovered oddball = a permanent fix for that whole studio family.
2. **Title search + strict runtime cross-check.** Strip trailing digits
   (`JAWS169` → `JAWS`), search, then verify each candidate's runtime against the
   disc's actual duration (±2 min). First runtime match wins.
3. **If nothing matches, decline.** Leave the raw label and move on.

That last rule is the important one: a wrong title locked into your library is
*worse* than no title, because it's invisible until you go looking and a pain to
unwind. I also tested a popularity-sorted runtime-only fallback and **rejected**
it — a 111-minute bucket happily put a brand-new game soundtrack above a 1990
classic. Declining beats guessing.

## War story 2: the media server's metadata precedence

Three separate gotchas with Jellyfin's `.nfo` + artwork handling, each of which
caused "why is this the wrong movie/poster" until I found the rule:

- **`<videofile>.nfo` beats `movie.nfo`.** If your rip emits both, the one named
  after the video file wins — and if *that's* the mismatched one, you get the
  wrong movie even though `movie.nfo` is correct. Fix: emit exactly one `.nfo`
  per folder.
- **Local images beat remote downloads.** The rip pipeline dropped
  `folder.jpg`/`backdrop.jpg` into each folder, so even correctly-identified
  movies showed ugly DVD-menu art. Fix: strip local art, then do an
  **image-only** refresh (`metadataRefreshMode=None` + image refresh) so posters
  re-pull *without* re-running the title search and risking a re-break.
- **An `<tmdbid>` in the nfo is not authoritative for ambiguous titles.** On a
  full metadata refresh, the remote provider does a *text search* and ignores
  your ID. For titles like `X2` or `Dodgeball` that lands wrong. The reliable
  pin is the **Identify API** (force-bind to a specific provider ID) followed by
  **locking the item** so no future refresh can clobber it.

The meta-lesson: **never run a library-wide "replace all metadata" once you've
hand-fixed anything** — it re-text-searches everything and undoes your work.
Lock first, or use image-only refreshes.

## War story 3: audio fingerprinting for unlabelable files

A sibling pipeline rips audio CDs. Some tracks arrive with garbage tags that a
bad tagger had overwritten — no way to know the real song from the metadata. The
fix was acoustic fingerprinting (`fpcalc` + AcoustID): hash the actual audio,
look it up, retag from the match. Every one came back at 0.96–0.99 confidence,
and the "garbage" track numbers turned out to be correct — each filled an exact
gap in its album.

## Takeaways

- For fuzzy matching, **a decline path is a feature.** Confidence thresholds +
  "leave it raw if unsure" beats a clever fallback that's confidently wrong.
- Learn your media server's **precedence rules** (file-name nfo > generic nfo,
  local art > remote, text-search > your ID on full refresh) before you batch
  anything. They're not documented where you'd look.
- **Lock the records you fix by hand.** Automation will happily re-break them.
- When metadata is unrecoverable, go down a layer — **fingerprint the content
  itself** instead of trusting tags.
