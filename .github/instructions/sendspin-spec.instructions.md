---
applyTo: "**"
---
<!-- sendspin-pack: spec main@94d00f79e2 · sha256 cffaab3572d6c1182b542a0bf5bfd073333f24ed95787fb97b8512ac91d4173f -->

# Sendspin spec compliance

This repository implements the Sendspin protocol as a client and server with the `player@v1`, `controller@v1`, `metadata@v1`, `artwork@v1`, `visualizer@v1`, `color@v1`, `source@v1` role(s), checked against the Sendspin specification at `main` (commit `94d00f79e2`). The text of every part of the spec that applies here is in the `sendspin-spec-review` skill (`.claude/skills/sendspin-spec-review/`); read the file it points to before raising or dismissing a spec finding.

## When to raise a spec finding

Only for what this pull request introduces or makes worse in protocol behaviour: anything that changes what the implementation sends, accepts, or does in response to the protocol, including user-visible client behaviour the spec or the implementation guide defines (volume and mute, output delay, availability, pairing flow, device naming), wherever that code lives, UI code included.

Do not raise a spec finding:

- on changes to styling or layout, build, packaging, docs or tests only;
- for a gap that was there before this pull request, or a deviation this repository documents on purpose;
- for a `MAY` or `OPTIONAL` item;
- where the spec is ambiguous or silent: say so instead of guessing.

## How to report one

Name the spec section and its BCP 14 level, quote the requirement, and say what the change does instead. Word a `MUST` or `MUST NOT` violation as must-fix and a `SHOULD` or `SHOULD NOT` one as should-fix. Text from the implementation guide is never a requirement: raise it only as a suggestion and say it is non-normative. The spec outranks the guide; both sit alongside this repository's own conventions and review instructions.

## Duties most often got wrong

**As a client**

- The specification deliberately leaves out things that are better done by the server or that are not ready. Announcements and chimes, lyrics, playlists and native source selection have all been discussed and may arrive as new roles. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/roles.md)
- A client whose `player` or `source` role is active MUST NOT send its initial `client/state` until its time filter's `count` is at least 1. (spec, MUST NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- The effective playback speed MUST stay within ±0.5% of normal speed, measured as a sliding average over 150 ms. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- The error is the absolute difference between when a sample actually plays in the client's local clock and the local time the time-filter predicts for that sample's server timestamp, minus the configured [`output_delay_ms`](#client--server-clientstate-player-object). Each client is responsible for maintaining its own synchronization with the server's timestamps. - **Accuracy floor:** In steady state, implementations MUST keep this error within ±1 ms. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- Clients SHOULD convert volume to a linear amplitude (the gain applied to samples, where 1.0 is full scale and 0 is silent) as `amplitude = (volume / 100)^1.5`. To avoid audible clicks, clients SHOULD apply volume changes over a short ramp. (spec, SHOULD: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- `volume` and `muted` are independent: a volume change (via [`server/command`](../../messaging.md#server--client-servercommand) or a group volume command) MUST NOT clear the mute state. (spec, MUST NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- Clients MUST persist `output_delay_ms` locally across reboots and server reconnections. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- A client MUST be able to store at least 5 pairing records; more is allowed. When a pairing completes at capacity, the client MUST evict an existing record so that the new record persists - a pairing never fails for lack of record storage. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/pairing.md)
- Clients MUST continue processing `stream/start`, `stream/clear`, and `stream/end` while unavailable, since those messages may have been sent before the server received the availability update. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- The **X25519 keypair**. The `client_id` is derived from it, so regenerating the key makes the device a stranger to every server that knew it. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/client/index.md)
- On client-initiated setups, after a lost connection reconnect with exponential backoff, starting at one second and doubling to a 30 second cap, with no limit on retries. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/client/index.md)
- Use `output_delay_ms`. `static_delay_ms` is its old name, from before the spec renamed it. (spec: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)

**As a server**

- The specification deliberately leaves out things that are better done by the server or that are not ready. Announcements and chimes, lyrics, playlists and native source selection have all been discussed and may arrive as new roles. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/roles.md)
- Servers MUST support `flac` at every combination of a `bit_depth` of 16 or 24, 1 or 2 `channels`, and a `sample_rate` of 44100 or 48000, MUST support `pcm` at the same combinations with a `bit_depth` of 16, and MAY support other formats, including `opus`. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- **Track jumps** (skipping to a different track): treat identically to a seek, sending `stream/clear` instead of `stream/end`. Conceptually, the entire queue is a single continuous stream. Servers MUST NOT send `stream/end` in these cases because it signals actual playback termination, causing clients to stop output entirely rather than continue playing. (spec, MUST NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- After a [`stream/start`](../../messaging.md#server--client-streamstart) that begins buffering from empty (a new stream, or the first after a [`stream/end`](../../messaging.md#server--client-streamend)) or a [`stream/clear`](../../messaging.md#server--client-streamclear) without `from_timestamp`, servers MUST schedule the first audio timestamp far enough in the future to satisfy each player's minimum send-ahead specified below. (spec, MUST: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
- Servers SHOULD NOT send a scheduled update more than 20 seconds before its `timestamp`. (spec, SHOULD NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/metadata/v1.md)
- Servers SHOULD NOT send a scheduled image announce message more than 20 seconds before its timestamp. (spec, SHOULD NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/artwork/v1.md)
- As `source@v1` exposes the server's audio stack to arbitrary input, activating it for an unauthenticated device requires explicit [approval](../../pairing.md#unpaired-access). Approval implied by other use of the device, such as starting playback on it, does not extend to `source@v1`: the server leaves the role out of [`active_roles`](../../messaging.md#server--client-serveractivate) until explicit approval. (spec: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/source/v1.md)
- `another_server` - client is switching to a different server. A client that leaves one server for another MUST send this reason to the server it is leaving. Server SHOULD NOT auto-reconnect but SHOULD show the client as available for future playback (spec, SHOULD NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- `user_request` - user explicitly requested to disconnect from this server. Server SHOULD NOT auto-reconnect - `unauthorized` - the server declared an activity set or `active_roles` the client is not authorized for (see [`server/activate`](#server--client-serveractivate)). Server SHOULD NOT auto-reconnect with the same activity set - `pairing_required` - the client refused, or no longer admits, an [unpaired access](pairing.md#unpaired-access) connection because it does not have unpaired access enabled. Server SHOULD NOT auto-reconnect without pairing first (spec, SHOULD NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- `unpaired` - the client has processed [`server/unpair`](#server--client-serverunpair) from this server. Server SHOULD NOT auto-reconnect (spec, SHOULD NOT: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/messaging.md)
- A new key is a new server. No paired device will recognize it, and the operator has to pair everything again. Put the private key in the backup and restore set, and carry it along when the server moves to new hardware. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/server/index.md)
- Use `output_delay_ms`. `static_delay_ms` is its old name, from before the spec renamed it. (spec: https://github.com/Sendspin/spec/blob/94d00f79e26e1f508dc589b76812c98a2fe80dfa/roles/player/v1.md)
