# Just Cause 4 — Save File Format & Modification Notes (1911 Build)

Field notes from hands-on reverse engineering of **Just Cause 4** save files on the **1911 build**. The goal was to understand how the game stores progression and unlock data, which parts can be transplanted between saves, and where the approach breaks down.

This is **not** a universal specification. It is a record of what was directly observed, what was inferred from those observations, and what remains unverified. Every substantive claim below is tagged so the evidence level is explicit.

## Evidence labels

| Label | Meaning |
| --- | --- |
| **Verified** | Directly observed or reproduced in testing on this build. |
| **Inferred** | The best explanation consistent with the observations, but not proven. |
| **Unverified** | Not tested, not confirmed, or outside the scope of this research. |

> **Safety:** single-player, offline use only. Back up the entire save directory before modifying anything. The game can reset saves it considers invalid.

---

## 1. Test environment and version scope

- **Verified:** the test subject is the **1911 non-Steam release**, a pirated/cracked build. It is not a retail copy.
- **Verified:** the save location described in this document belongs to that non-Steam release. It is not the retail/Steam location.
- **Unverified:** the exact save path used by legitimate Steam or storefront copies. Retail paths are different, but they were not examined here.
- **Verified:** the trainer used was the **WeMod** build from **October 2019**, paired with this 1911 build. In that pairing it ran correctly.
- **Verified (observed):** a mismatched game build caused trainer features to fail.
- **Inferred:** the trainer depends on code or memory layout specific to the matched build; the exact compatibility boundary was not mapped.
- **Unverified:** whether the layouts, offsets, and behaviors in this document apply to any build other than the 1911 release.

All numbers, offsets, and structures below are tied to this tested environment.

---

## 2. Save file location and how to find it

The 1911 non-Steam release does **not** use the usual save locations:

- **Verified:** saves are not in `Documents`.
- **Verified:** saves are not in Steam `userdata`.
- **Verified:** the observed path is:

```text
%APPDATA%\.1911\<GUID>\justcause4
```

**The path is not fixed.**

- **Verified:** the `<GUID>` segment is not a constant. It can differ between machines, so the example above must not be hard-coded.
- **Verified:** the reliable way to locate the save data is to search under `%APPDATA%` for the folder containing **`save_slot_data`**, then use the corresponding `justcause4` save directory.
- **Unverified:** whether every installation uses exactly the same directory nesting above `save_slot_data`.

Practical locator:

1. Search `%APPDATA%` for `save_slot_data`.
2. Treat the enclosing save directory as the target.
3. Confirm the expected `justcause4` save files are present before editing anything.

---

## 3. Generic save file layout

**Verified:** every save file examined shares the same basic container structure.

| Region | Size | Description |
| --- | --- | --- |
| Header | **48 bytes** (`0x30`) | File metadata |
| Payload | variable | Actual save data |
| Length value | at offset **`0x28`** | Equals the payload length: `file size - 48` |

So, for the files examined:

```text
file size = 48 + value stored at offset 0x28
```

- **Verified:** the value at `0x28` equals the payload length.
- **Unverified:** the width/encoding of the length value at `0x28` (only its value and offset were established).
- **Verified:** the length value is a useful sanity check for the header/payload split and makes truncation detectable.

### 3.1 The first 4 bytes of the header

- **Verified:** the first 4 bytes do **not** match any of the following algorithms:

  - CRC32
  - CRC32C
  - Adler32
  - FNV family
  - xxHash
  - MurmurHash
  - MD5

- **Verified:** the value is **not referenced by any other save file** in the directory.
- **Verified:** whole-file, byte-for-byte copies do **not** require recomputing this value. A copied file with the unchanged header value was not rejected.
- **Inferred:** the field may be a proprietary hash, identifier, or integrity value.
- **Unverified:** its actual algorithm or meaning.

---

## 4. Save components and what they control

The payload is split into several logical sections. Their names are misleading: several of them are **not** unlock tables.

### 4.1 `binarystates` — world object state records

- **Verified:** fixed record size is **13 bytes**.
- **Verified:** record layout:

  - `u32` key
  - `u32` (role not identified)
  - `bool` flag
  - `u32` tag

- **Verified:** this is per-object world state, **not** a global unlock table.
- **Verified:** appending new records does **not** unlock content. The game discards the appended data and can reset the whole file.
- **Unverified:** the meaning of the second `u32` and the `tag` field.
- **Inferred:** the 13-byte size is fully explained by the four fields above (`4 + 4 + 1 + 4`).

### 4.2 `retooler_data` — current grappler configuration

- **Verified:** it reflects the **currently equipped grappler mod configuration**.
- **Verified:** copying it from another save alone does **not** unlock grappler mods; it only changes the active configuration.

### 4.3 `supply_data` — supply drop state

- **Verified:** it reflects supply drop status.
- **Verified:** copying it alone does **not** unlock supply drops.

### 4.4 `collectibles` — collectible state table

- **Verified:** **604 entries**, each **12 bytes**.
- **Verified:** each entry is split as:

  - first **6 bytes**: state
  - last **6 bytes**: collectible ID

- **Verified:** state can be changed while preserving the original ID. Changing state bytes alone did not require replacing the ID.
- **Unverified:** whether every possible state value is accepted by the game; only the tested state edits were confirmed.

### 4.5 `discovery` — map discovery and unlock dependency

- **Verified:** layout:

  - **70-byte** header
  - `uint64` count
  - array of **4-byte** location IDs (`count` entries)

- **Verified:** vehicle and weapon unlocks **depend on this section**.
- **Verified:** replacing the whole section with another save's data **deletes the player's own discovered locations**, producing map and model errors.
- **Verified:** manually appending location IDs is rejected by the game as invalid.
- **Inferred:** the game validates location IDs against internal/state data rather than accepting arbitrary entries.
- **Unverified:** the exact validation rule, and whether a valid merged ID set can be constructed.

This section is the main blocker for a clean "unlock everything" merge.

---

## 5. What can and cannot be preserved

### 5.1 Working: grappler unlock with player progress preserved

- **Verified:** the grappler-related unlock can be applied while keeping the player's own progression.
- This is the usable, non-destructive result of the research.

### 5.2 Not working: vehicle/weapon unlocks plus map progress

- **Verified:** replacing `discovery` unlocks vehicles/weapons but destroys the player's map progress and causes visual/model errors.
- **Verified:** keeping the player's `discovery` preserves the map but does not grant the missing vehicle/weapon unlocks.
- **Verified:** manually merging or appending location IDs is rejected.

**Conclusion (scope-limited):** under the methods tested, vehicle/weapon unlocks and the player's own map progress **cannot both be obtained at the same time**. This is a limitation of the current method, not a proof that no method exists.

---

## 6. Version and path differences

This section is deliberately separate because the findings are build-specific.

| Aspect | 1911 non-Steam release (tested) | Retail / Steam |
| --- | --- | --- |
| Save root | `%APPDATA%\.1911\<GUID>\justcause4` (observed) | Different; **not tested** |
| GUID | May vary by machine; locate via `save_slot_data` | **Unknown** |
| Save layout in this document | Verified on this build | **Unverified** |
| WeMod October 2019 trainer | Worked | **Unverified** |
| CE anti-debug behavior | Observed | **Unverified** |
| Vehicle health offsets | Observed on this build | **Unverified** |

- **Verified:** the save path is not a fixed literal because the GUID can vary.
- **Verified:** the tested path is not the retail path.
- **Unverified:** every retail-specific path, layout, and offset.

Do not carry the offsets or section behavior in this document over to another release without re-testing.

---

## 7. WeMod trainer compatibility

- **Verified:** the trainer in use was the **WeMod** build from **October 2019**.
- **Verified:** it ran correctly against the matching 2019 game version used here (the **1911 build**).
- **Verified (observed):** with a mismatched game build, features fail to work correctly.
- **Inferred:** the trainer depends on code or memory layout specific to the matching build.
- **Unverified:** which exact game builds are compatible, and whether any newer WeMod build behaves the same.

Treat the trainer version and game build as a matched pair.

---

## 8. Cheat Engine behavior and anti-debugging

- **Verified:** attaching Cheat Engine (CE) triggers the game's **anti-debugging** behavior.
- **Verified:** after CE attaches, the vehicle health code is rewritten in memory: the byte sequence changes from `4D` to `0F`.
- **Verified:** the relevant signature exists only **while the player is inside a vehicle**. Scanning on foot does not find it.
- **Inferred:** the `4D` → `0F` rewrite is part of the anti-debug/anti-tamper response.
- **Unverified:** whether other code regions are rewritten, and the exact detection mechanism.

Consequence: static signatures and naive AOB scans are unreliable unless performed in the correct game state and after accounting for the rewrite.

---

## 9. Vehicle health structure (partial result)

What was established:

- **Verified:** vehicle health is a **16-bit word**.
- **Verified:** it is located at **vehicle object + `0x3AC`**.
- **Verified:** maximum health is at **vehicle object + `0x3AA`**.
- **Verified:** the address changes with the vehicle.
- **Unverified:** a stable static pointer to the vehicle object; none was found.
- **Unverified:** whether `+0x3AC` / `+0x3AA` remain valid for every vehicle type and every build.
- **Inferred:** "vehicle object" is a dynamic in-memory object whose base address changes per vehicle.

So the offsets are known for the tested case, but they are not yet usable as a vehicle-independent write.

---

## 10. Reproducible method

A minimal, repeatable procedure consistent with the evidence above:

1. **Locate the save directory.** Search `%APPDATA%` for the folder containing `save_slot_data`; do not assume a fixed GUID.
2. **Back up everything.** Copy every file under the corresponding `justcause4` directory, not just the main save.
3. **Validate the container.** Confirm that `file size - 48` equals the value at offset `0x28`. Stop if it does not.
4. **Prefer whole-file operations.** The first 4 header bytes are not a standard checksum and are not cross-referenced, so byte-for-byte copies do not need header recomputation.
5. **For collectibles,** modify only the 6 state bytes of an entry and leave the 6 ID bytes untouched.
6. **Do not append to `binarystates`.** Added records are discarded and may reset the file.
7. **Do not wholesale-replace `discovery`** if map progress matters. Expect map/model corruption if you do.
8. **Do not hand-append location IDs** to `discovery`; the game validates them and rejects the result.
9. **Test one change at a time,** then load the save and verify:
   - the save is not reset,
   - the map still renders correctly,
   - the intended unlock is actually present.
10. **For memory editing,** attach only when needed, expect anti-debug behavior, and perform vehicle-health scans while the player is inside a vehicle.

---

## 11. Negative results worth recording

These were tested and did **not** work:

- **Verified failure:** treating the first 4 header bytes as CRC32, CRC32C, Adler32, FNV, xxHash, MurmurHash, or MD5.
- **Verified failure:** looking for another file that references the header value.
- **Verified failure:** appending records to `binarystates` to unlock content; the game discarded them and could reset the file.
- **Verified failure:** copying `retooler_data` or `supply_data` alone to unlock grappler mods or supply drops.
- **Verified failure:** replacing `discovery` wholesale while expecting the player's map to survive.
- **Verified failure:** manually appending location IDs to `discovery`.
- **Verified failure:** searching for the vehicle-health signature while the player is on foot.
- **Unverified:** whether any static pointer to the vehicle object exists at a fixed address; none was found.

---

## 12. Open questions

These remain unverified:

- What is the algorithm or purpose of the first 4 header bytes, if any?
- What width/encoding does the length value at `0x28` use?
- What validation does `discovery` perform on location IDs, and can a valid merged set be constructed?
- Is there a stable pointer chain to the vehicle object across vehicle changes?
- Which sections and offsets differ between the 1911 build and retail or later releases?
- Which exact game builds are compatible with the October 2019 WeMod trainer?

---

## 13. Claim matrix

| # | Claim | Status |
| --- | --- | --- |
| 1 | Test subject is the 1911 non-Steam release, not retail | Verified |
| 2 | Retail/Steam save paths differ | Verified (scope), exact path unverified |
| 3 | Saves are not in `Documents` or Steam `userdata` | Verified |
| 4 | Observed path is `%APPDATA%\.1911\<GUID>\justcause4` | Verified |
| 5 | `<GUID>` varies and must not be hard-coded | Verified |
| 6 | Locate the save via the folder containing `save_slot_data` | Verified |
| 7 | Header is 48 bytes; payload follows | Verified |
| 8 | Value at `0x28` equals `file size - 48` | Verified |
| 9 | Width/encoding of the `0x28` length value | Unverified |
| 10 | First 4 header bytes match CRC32/CRC32C/Adler32/FNV/xxHash/Murmur/MD5 | Verified negative |
| 11 | Header value is not referenced by other save files | Verified |
| 12 | Whole-file copies need no header recomputation | Verified |
| 13 | Actual meaning of the first 4 header bytes | Unverified |
| 14 | `binarystates` records are 13 bytes: `u32` key, `u32`, `bool`, `u32` tag | Verified |
| 15 | `binarystates` is world state, not an unlock table | Verified |
| 16 | Appending `binarystates` records is discarded and can reset the file | Verified |
| 17 | `retooler_data` is the active grappler configuration | Verified |
| 18 | Copying `retooler_data` alone does not unlock grappler mods | Verified |
| 19 | `supply_data` is supply drop state | Verified |
| 20 | Copying `supply_data` alone does not unlock supply drops | Verified |
| 21 | `collectibles` has 604 entries of 12 bytes each | Verified |
| 22 | Collectible entry = 6-byte state + 6-byte ID | Verified |
| 23 | Collectible state can be edited while preserving IDs | Verified |
| 24 | `discovery` = 70-byte header + `uint64` count + 4-byte location IDs | Verified |
| 25 | Vehicle/weapon unlocks depend on `discovery` | Verified |
| 26 | Whole-section `discovery` replacement deletes own discoveries and causes map/model errors | Verified |
| 27 | Manually appended location IDs are rejected | Verified |
| 28 | Grappler unlock can preserve player progress | Verified |
| 29 | Vehicle/weapon unlock + map progress cannot both be preserved with the current method | Verified |
| 30 | WeMod October 2019 trainer works with the 1911 build | Verified |
| 31 | Mismatched game build causes trainer features to fail | Verified (observed) |
| 32 | CE attach triggers anti-debug behavior | Verified |
| 33 | Vehicle health code changes `4D` → `0F` after CE attach | Verified |
| 34 | Vehicle health signature exists only while inside a vehicle | Verified |
| 35 | Vehicle health is a 16-bit word at vehicle object + `0x3AC` | Verified |
| 36 | Maximum vehicle health is at vehicle object + `0x3AA` | Verified |
| 37 | Vehicle health address changes with the vehicle | Verified |
| 38 | Stable static pointer to the vehicle object | Unverified / not found |
| 39 | Offset validity across all vehicles and builds | Unverified |
| 40 | Applicability to retail or later builds | Unverified |

---

*These notes document experimentation on a single-player game save. They are provided for research and preservation purposes. No game files are included in this repository.*
