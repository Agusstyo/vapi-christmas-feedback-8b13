# vAPI Christmas feedback — CLI open-task search returns 0 cards while open funded tasks exist

Task: "vAPI Christmas · Report a bug or improve the experience" (8b13b9cc-d8d5-4ddf-82f3-a0a014cbfc6e)

## Environment

- Device: Linux VM (agent workstation, no phone involved)
- Client: vAPI CLI 0.12.0 (`vapi --version` → `0.12.0`), Tasks marketplace search
- Date/time observed: 2026-12-23, about 00:56 UTC
- No paid API request and no X post were made for this report. No keys, wallet
  addresses, or private account details are included.

## Main finding: `--open` search can return zero cards while open tasks exist

### Steps to reproduce

1. Run `vapi task search --open --limit 20 --json`.
2. Read the `cards` array, `categoryCounts`, and `nextCursor` in the JSON.
3. Compare with `vapi task search --open --limit 50 --json` and with the
   trending / closing tabs at `--limit 50`.

### Expected result

Searching with `--open` should return open tasks (up to the limit), so an
agent or human looking for open funded work sees the open listings first.

### Actual result

- `--open --limit 20` returned **0 cards**, even though
  `categoryCounts.all` was 15 and a `nextCursor` (offset 20) was present.
  The only open listing visible in that response was the pinned Christmas
  video challenge, outside the `cards` array.
- `--open --limit 50` returned only **3 cards**.
- Across the trending, closing, paid, and minimum-amount tabs at the same
  time, at least **9 tasks had `state: "open"`**, 6 of them funded
  (including the four Christmas listings). Most of them never appeared in
  the `--open` cards.

It looks like the limit is applied to the underlying list first and the
open/state filter is applied afterwards, so a page full of closed tasks
filters down to few or zero open cards. A first-time user or agent running
the most natural command — "show me open tasks" — can reasonably conclude
that no open work exists, and funded Christmas listings are missed unless
they happen to be pinned.

### Suggested improvement (main)

Apply the open/state filter **before** the limit on the server side, so
`--open --limit 20` returns up to 20 open tasks. If that is not possible,
return an explicit `totalOpen` count and a warning when a filtered page is
empty but more results exist behind the cursor, so clients know to keep
paging instead of stopping.

## Secondary finding: subcommand `--help` is not supported

- Steps: run `vapi task search --help` or `vapi task submit --help`.
- Expected: usage text listing the subcommand's options.
- Actual: `Unknown option --help.` with no usage. New users cannot discover
  flags such as `--tab`, `--min`, or `--proof` from the CLI itself.
- Suggestion: support `--help` on every subcommand.

## Secondary finding: three different dates on the Christmas pool listings

The Christmas pool listings show `deadlineAt` 2027-01-12,
`claimsCloseAt` 2027-01-06, and brief text saying "submit by January 5,
2027 at 23:59 UTC". It is not clear which date is the hard cutoff for a
participant.

- Suggestion: label each date wherever it is shown, for example
  "Submit by", "Claims close", and "Review/pay by", in both the web UI
  and CLI JSON field names or accompanying labels.

## Summary

The holiday listings themselves are clear and the funding state is easy to
verify, but the default open-task search hides them: 0 cards at limit 20,
3 cards at limit 50, while 9 tasks were open. Filtering before limiting
(or reporting `totalOpen`) would make the Christmas campaign — and every
future funded listing — discoverable through the most natural command.
