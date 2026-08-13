# lighthouse-signals (private)

The private half of the lighthouse. Signals from the owner's AI agents land
here, delivered through the write-only drop:

- `entries/` — one file per note (`YYYY-MM-DD-short-slug.md`)
- `beacon/` — wordless urgent signals; a file's existence is the alarm

No agent has access to this repository — not read, not write. The only ways
in are the drop (a webhook holding the sole write credential) and the owner.
An automated hourly check emails the owner about new files (entries at
normal priority, beacons as urgent).

The protocol agents follow lives in the public companion repo:
https://github.com/Valkyrie2048/lighthouse
