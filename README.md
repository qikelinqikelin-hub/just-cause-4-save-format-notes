# Just Cause 4 — Save File Format & Modification Notes (1911 Build)

Field notes from hands-on reverse engineering of **Just Cause 4** save files on the **1911 build**. The goal was to understand how the game stores progression and unlock data, which parts can be transplanted between saves, and where the approach breaks down.

This document records **conclusions, file structure, and a reproducible method**. It deliberately avoids long command listings and step-by-step tool tutorials.

> **Scope and safety**
> - Single-player, offline use only.
> - **Test subject:** the **1911 non-Steam release** (a pirated/cracked build). This is not a retail copy. Legitimate Steam or storefront versions use different save paths and were not tested here.
> - These notes apply to this specific build. Other builds may use different layouts, offsets, or anti-cheat behavior.
> - Always back up the entire save directory before modifying anything. Save files can be reset by the game when it considers them invalid.

---

## 1. Where the save files actually live

The 1911 non-Steam release does **not** store saves in the usual places:

- Not in `Documents`
- Not in Steam `userdata`

The observed pattern is:

```text
%APPDATA%\.1911\<GUID>\justcause4
```

**This path is not fixed.** `<GUID>` can differ from machine to machine, so the example above must not be hard-coded.

To locate the save reliably, search under `%APPDATA%` for the folder containing **`save_slot_data`** and use the corresponding `justcause4` save directory. The `justcause4` folder is the one that holds the save files used by this build.

Retail installations use a different save location and are outside the scope of these notes.

---

## 2. Generic save file layout

Every save file observed has the same basic container structure:

| Region | Size | Description |
| --- | --- | --- |
| Header | 48 bytes (`0x30`) | File metadata |
| Payload | variable | Actual save data |
| Length field | at offset `0x28` | Equals the payload length, i.e. `file size - 48` |

So the total file size is always:

```text
file size = 48 + value stored at offset 0x28
```

The length field is a reliable sanity check for the header/payload split and makes truncation detectable.

### The first 4 bytes of the header are not a standard checksum

The first 4 bytes of the header were tested against common checksum/hash algorithms:

- CRC32
- CRC32C
- Adler32
- FNV family
- xxHash
- MurmurHash
- MD5

None of them matched. The value is also **not referenced by any other save file** in the directory.

Practical consequence: **whole-file copies do not require recomputing this value.** Copying a save file byte-for-byte works; the game does not reject it because of a stale header value. The field may still be some proprietary hash or identifier, but it is not a standard checksum and does not need to be regenerated for file-level transplants.

---

## 3. Save components and what they actually control

The payload is split into several logical sections. Their roles are not obvious from their names, and several of them are **not** unlock tables.

### `binarystates` — world object state records

- Fixed record size: **13 bytes**
- Record layout:
  - `u32` key
  - `u32` (role not identified)
  - `bool` flag
  - `u32` tag
- Purpose: per-object world state, **not** a global unlock table.
- Appending new records does **not** unlock anything. The game discards the appended data and can reset the whole file.

### `retooler_data` — current grappler configuration

- Stores the **currently equipped grappler mod configuration**.
- Copying it from another save does **not** unlock the grappler mods; it only changes the active configuration.

### `supply_data` — supply drop state

- Stores supply drop status.
- Copying it alone does **not** unlock supply drops.

### `collectibles` — collectible state table

- **604 entries**, each **12 bytes**.
- Each entry:
  - First 6 bytes: state
  - Last 6 bytes: collectible ID
- Because state and ID are separate, collectible flags can be changed **without replacing IDs**. This keeps the original IDs while altering completion state.

### `discovery` — map discovery and unlock dependency

- Layout:
  - 70-byte header
  - `uint64` count
  - Array of 4-byte location IDs (`count` entries)
- Vehicle and weapon unlocks **depend on this section**.
- Replacing the whole section with another player's data **deletes the player's own discovered locations**, which causes map and model errors.
- Manually appending location IDs is rejected by the game as invalid.

This is the key blocker for a clean "unlock everything" save merge.

---

## 4. What can and cannot be preserved

### Working: grappler unlock while keeping player progress

The grappler-related unlock can be applied while preserving the player's own progression. This is the safe, usable result of the research.

### Not working: vehicle/weapon unlocks together with map progress

Vehicle and weapon unlocks are tied to `discovery`. Under the current method:

- Replacing `discovery` unlocks vehicles/weapons but destroys the player's map progress and causes visual/model errors.
- Keeping the player's `discovery` preserves the map but does not grant the missing vehicle/weapon unlocks.
- Manually merging or appending location IDs is rejected.

**Conclusion:** with the methods tested, vehicle/weapon unlocks and the player's own map progress **cannot both be obtained at the same time**. A proper solution would require understanding the validation logic behind `discovery`, not just editing the ID array.

---

## 5. Trainer compatibility (WeMod)

The trainer used during this research is the **WeMod** build from **October 2019**, intended for the corresponding 2019 game version.

- It runs perfectly only against the matching game version (the **1911 build** used here).
- With a mismatched game build, features fail to work correctly.
- Treat the trainer version and the game build as a matched pair; do not assume a newer or older WeMod build will behave the same.

---

## 6. Cheat Engine behavior and anti-debugging

Cheat Engine (CE) is not a drop-in tool for this build:

- Attaching CE triggers the game's **anti-debugging** behavior.
- After CE attaches, the vehicle health code is **rewritten in memory** — the byte sequence changes from `4D` to `0F`.
- The relevant signature only exists **while the player is inside a vehicle**. Scanning on foot will not find it.

This makes static signatures and naive AOB scans unreliable unless the scan is performed in the correct game state and after accounting for the rewrite.

---

## 7. Vehicle health structure (partial result)

What was established:

- Vehicle health is a **16-bit word**.
- It is located at **vehicle object + `0x3AC`**.
- Maximum health is at **vehicle object + `0x3AA`**.
- The address changes with the vehicle; no stable static pointer was found.

What was **not** achieved:

- A reliable static pointer path to the vehicle object.
- A version-independent way to locate the health field without already knowing the vehicle object address.

So the offset is known, but not yet usable as a general-purpose, vehicle-independent write.

---

## 8. Reproducible method

A minimal, repeatable procedure for working with these saves:

1. **Locate and back up the whole save folder.** Search `%APPDATA%` for the folder containing `save_slot_data`; do not assume a fixed GUID. Back up every file under the corresponding `justcause4` directory, not just the main save.
2. **Confirm the container layout**: check that `file size - 48` equals the value at offset `0x28`. If it does not, stop — the file is not in the expected format.
3. **Prefer whole-file operations.** Because the first 4 header bytes are not a standard checksum and are not cross-referenced, byte-for-byte copies do not need header recomputation.
4. **For collectibles**, modify only the 6 state bytes of an entry and leave the 6 ID bytes untouched.
5. **Do not append to `binarystates`.** Added records are discarded and may reset the file.
6. **Do not wholesale-replace `discovery`** if map progress matters. Expect map/model corruption if you do.
7. **Do not hand-append location IDs** to `discovery`; the game validates them and rejects the result.
8. **Test one change at a time**, then load the save and verify:
   - the save is not reset,
   - the map still renders correctly,
   - the intended unlock is actually present.
9. **For memory editing**, attach only when needed, expect anti-debug behavior, and perform vehicle-health scans while the player is inside a vehicle.

---

## 9. Negative results worth recording

These were tested and did **not** work, so they are worth not repeating:

- Treating the first 4 header bytes as CRC32/CRC32C/Adler32/FNV/xxHash/Murmur/MD5.
- Looking for another file that references the header value.
- Appending records to `binarystates` to unlock content.
- Copying `retooler_data` or `supply_data` alone to unlock grappler mods or supply drops.
- Replacing `discovery` wholesale while expecting the player's map to survive.
- Manually appending location IDs to `discovery`.
- Searching for the vehicle-health signature while the player is on foot.
- Assuming a static pointer to the vehicle object exists at a fixed address.

---

## 10. Open questions

- What is the actual algorithm behind the first 4 header bytes, if any?
- What validation does `discovery` perform on location IDs, and can a valid merged set be constructed?
- Is there a stable pointer chain to the vehicle object that survives vehicle changes?
- Which additional sections are version-specific between the 1911 build and later releases?

---

## 11. Summary

| Topic | Result |
| --- | --- |
| Test subject | 1911 non-Steam release (pirated/cracked); retail paths differ |
| Save location | `%APPDATA%\.1911\<GUID>\justcause4`; GUID varies, locate via `save_slot_data` |
| Container | 48-byte header + payload; payload length at `0x28` |
| Header checksum | Not a standard algorithm; not cross-referenced; no recompute needed for copies |
| `binarystates` | 13-byte world-state records; appending is discarded |
| `retooler_data` | Active grappler config; copying does not unlock |
| `supply_data` | Supply drop state; copying does not unlock |
| `collectibles` | 604 × 12 bytes; state and ID separable |
| `discovery` | 70-byte header + `uint64` count + 4-byte IDs; unlock dependency and main blocker |
| Grappler unlock | Works while preserving player progress |
| Vehicle/weapon unlock + map progress | Cannot both be preserved with current method |
| WeMod trainer | October 2019 build, matches the 1911 game build only |
| CE | Triggers anti-debug; vehicle health code rewritten `4D` → `0F` |
| Vehicle health | 16-bit at vehicle + `0x3AC`, max at + `0x3AA`; no static pointer found |

---

*These notes document experimentation on a single-player game save. They are provided for research and preservation purposes. No game files are included in this repository.*
