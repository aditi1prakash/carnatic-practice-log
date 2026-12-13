# Carnatic practice log

A personal practice tracker for Carnatic music. It started as a claude.ai artifact and is moving here to become a standalone app. Today it is for one person. Students and teachers may come later, so keep data owned and authored per user.

## Files

- `index.html`: the whole app (HTML, CSS and JS in one file, no build step).
- `data/catalog.json`: the repertoire, exported from the artifact (51 items).
- `data/log.json`: practice entries, exported from the artifact (empty at export).

## Data model

**Catalog item** `{id, type, name, raga, tala, composer, difficulty, order, owner?}`
- `type` is the container (Sarali varisai, Janta varisai, Alankaram, Geetham, Swarajathi, Varnam, Kriti, or any custom type). `name` is the item within it (SV1, AL3, Ninnukori).
- `difficulty` is Easy, Medium or Hard. `order` is the position within its type.

**Log entry** `{id, date "YYYY-MM-DD", itemId, speeds 1-4, bpm (1st speed, nullable), minutes, pitch, notes, owner, createdAt (ms)}`
- `itemId` points to a catalog id, so renaming an item keeps its history.
- `pitch` is a label such as `C# (1½)`: the note and its kattai.

## Storage

All reads and writes go through the `db` adapter in `index.html` (`list`, `add`, `update`, `remove`, all async), backed by localStorage: `pl.db.catalog` and `pl.db.log` each hold a JSON array. To move to IndexedDB or a backend, replace only that object. After a write, `reload()` re-reads both collections and renders. A `storage` event listener keeps other open tabs in sync.

- First run: `seed()` fetches `data/catalog.json` and `data/log.json`, merges rows by id (existing rows win), then sets `pl.seeded`. Clear that key to re-import. The fetch fails on `file://`, so serve the folder (for example `python3 -m http.server`).
- `pl.uid` is a generated local user id. New rows, and imported rows that have no owner, get `owner: uid`.
- `pl.type` and `pl.pitch` remember the last type and pitch.

## Behaviour to keep

- Two tabs. **Log** (the landing tab) holds only the entry form and Recent entries. **Repertoire** holds the stats (minutes today, last 7 days, streak), the 14-day bar strip, collapsible sections per type, and the add/edit catalog form.
- Cascading selects: picking a Type limits the Item list to that type's items. Remember the last type and pitch between visits.
- Item labels in the Log tab: Alankaram shows `name · tala`. Varisai types show the name only. Other types show `name · raga`. If two items in the same type share a name, show `name · raga · tala`.
- Duplicate rule: reject an item only if type, name, raga and tala all match an existing item (trimmed, case-insensitive). This applies to adding and editing.
- Order rule: a new item, or one moved to another type, goes after the highest `order` in that type. Editing within the same type keeps its order.
- The catalog form's Type is a select that lists every type plus "New type…", which reveals a text box. Don't use a datalist: it hides other options once a value is filled in.
- "Days since last practised": green up to 3, amber up to 10, red beyond, grey "never".
- Deleting takes two clicks (✕, then "Delete?").
- Dates are local calendar dates, never `toISOString()`.

## Ideas for later (from the design discussion)

- A 1–5 self-rating per entry, and clean BPM per speed, so stats show progress rather than effort alone.
- Section-level tracking (pallavi, anupallavi, charanam, chittaswaram).
- A guru's corrections log with open and closed items.
- Spaced repetition: difficulty sets the first review gap, then ratings adjust it.
- Keep logging under about 15 seconds an entry.
