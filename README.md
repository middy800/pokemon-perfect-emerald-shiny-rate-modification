# Pokémon Perfect Emerald v5.5 PSS — Shiny Rate Modification and Verification Guide

**Technical case study • 23 December 2026**

This document records a successful approach to increasing the shiny encounter probability in the GBA ROM hack Perfect Emerald v5.5 PSS. It is intended for ROM hackers, players with their own compatible ROM, and assistants performing later reverse engineering. It contains no ROM, game assets, save files, or personal information.

## Download: verified 1:8 patches

These patches reproduce the audited Perfect Emerald v5.5 PSS modified build byte-for-byte from the matching unmodified ROM. Both contain only binary changes, not a complete ROM or save file.

- **[Download BPS patch (recommended)](patches/Perfect_Emerald_v5.5_PSS_Shiny_1in8.bps)** — 3,276 bytes; validates the input and output CRC32.
- [Download IPS32 patch](patches/Perfect_Emerald_v5.5_PSS_Shiny_1in8.ips32) — 3,273 bytes; requires a patcher that explicitly supports IPS32. Ordinary IPS cannot address all of the required offsets in this 32 MiB ROM.

### Required base ROM and expected result

| Property | Unmodified input | Patched output |
| --- | --- | --- |
| Version | Perfect Emerald v5.5 PSS | Perfect Emerald v5.5 PSS, approximately 1:8 |
| Size | 33,554,432 bytes | 33,554,432 bytes |
| CRC32 | `61A42E25` | `DF3FF31B` |
| SHA-256 | `f2f5596e0dfbc9733b17a9aca855210bd2724eeb92cc6ff2c093b9c8fdf13d6a` | `a570b8df20e706dabaddffa93cd056aa89c29a003c11dbb098f6795f013a496a` |

Both patches were independently decoded and applied to the matching input. Each produced the exact audited output (zero differing bytes). The base fingerprint identifies the supplied compatible input, not every public release with the same filename.

### How to apply

1. Back up your ROM and save. Check the original ROM against the input fingerprint above.
2. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or [Floating IPS](https://github.com/Alcaro/Flips) for the BPS patch.
3. Select the matching unmodified ROM and the **BPS** patch; apply it to a new file.
4. Verify that the result has CRC32 `DF3FF31B` and the SHA-256 shown above.

Use just one patch, not both. See the coverage matrix below for the tested encounter paths and known limitations (including fixed NPC trades). No individual encounter is guaranteed shiny, and a complete new emulator playthrough was not performed for this patch packaging step.

## Quick answers: how to change shiny odds in Perfect Emerald

- **Can Perfect Emerald shiny odds be increased to 1/8, 1/64 or another custom rate?** Yes, through a coordinated PID reroll modification. See sections 2–5 for probability calculations and the separate creation paths.
- **Does this include Groudon, Kyogre and other legendary Pokémon?** The audited stationary encounters use the ordinary creation path; Groudon and Kyogre were additionally checked with an isolated 1/2 diagnostic build. See sections 3 and 8.
- **Does this work for wild Pokémon, starters, breeding and roaming Latias or Latios?** The audited implementation has distinct wild and daycare handling, and the roamer receives its PID at initialization. See sections 4–6 and the coverage matrix.
- **Can I simply apply these addresses to an unmodified ROM?** No. Verify the input version, trace the equivalent routines and validate any new changes. The guide documents an audited modified build, not a downloadable ROM or universal patch.

## 1. Scope and results

The goal was to preserve the existing game's mechanics and shiny identity check while increasing the probability of *obtaining* a shiny Pokémon to approximately 1 in 8 through normal play. The main target was a shiny Hoenn living Pokédex, including starters, wild encounters, eggs, gifts, fossil revivals, stationary legendaries, event encounters and roaming Pokémon.

The audited build meets this goal to the extent described in the evidence table below. Direct NPC trades are an exception: their four Pokémon have fixed non-shiny PIDs and original trainer IDs. All four species can instead be bred with Ditto under the increased egg rate. A full emulator or hardware playthrough of every scenario was not performed. This is a reverse-engineering report, not a guarantee of an exact 1:8 rate in every situation.

### Identify the binary before using any offset

| Property | Audited modified build |
| --- | --- |
| Game | Perfect Emerald v5.5 PSS |
| Size | 33,554,432 bytes (32 MiB) |
| CRC32 | DF3FF31B |
| SHA-256 | a570b8df20e706dabaddffa93cd056aa89c29a003c11dbb098f6795f013a496a |
| Description | Approximately 1:8 modified build, with wild encounter verification |
| Format | GBA ROM; ARM7TDMI, Thumb code; little endian |

The SHA-256 identifies the **already modified, audited build**, not an original public release. The original audit did not independently fingerprint the pristine 1:256 hack. The compatible input subsequently used to construct the verified patches is fingerprinted in the download section above. Other builds, PSS variants, translations and patches may move code or change its meaning. A filename is not a version check.

All addresses in this guide are **hexadecimal file offsets** unless explicitly called RAM or CPU addresses. Add 0x08000000 for the corresponding mapped GBA ROM address; Thumb function pointers have bit zero set. For example, file offset 0x1FFDFD0 corresponds to CPU address 0x09FFDFD0 and Thumb pointer 0x09FFDFD1.

## 2. Why change PID generation rather than the shiny threshold?

In this hack, a Pokémon's shiny state is determined from its 32-bit personality value (PID) and 32-bit original trainer ID (the public TID and secret SID). The audited code uses this predicate:

```text
shiny = ((PID_low16 XOR PID_high16 XOR TID XOR SID) <= 254)
```

For uniformly distributed values, 255 of 65,536 possible XOR values satisfy the condition. That is 0.389099% (about 1 in 257.0), commonly described as a 1:256 rate. Do not silently substitute 256 qualifying values when calculating odds for this binary.

Changing the global threshold would reinterpret existing PIDs and could change the apparent shiny status of already stored Pokémon. Instead, leave the original predicate intact and change the way a new legal PID is selected. In the simple case, sample up to N candidate PIDs, stop at the first qualifying candidate, and use the final candidate if none qualifies. Preserve fixed identities and the intended original trainer. Special creation paths must be considered separately.

This is why changing a single shiny threshold, or a single generic creation function, is not a complete solution.

### Calculating the roll budget

If candidate shiny outcomes are independent, with p = 255/65536:

```text
P(at least one shiny in N rolls) = 1 - (1 - p)^N
N for target q = ln(1 - q) / ln(1 - p)
```

Round the fractional N to a nearby positive integer, then evaluate the resulting probability. Use the ceiling if the target is a minimum rather than a nearest approximation.

| Target | Total candidates N | Modeled probability |
| --- | ---: | ---: |
| 1:256 (nominal baseline) | 1 | 0.389099% |
| 1:128 | 2 | 0.776684% |
| 1:64 | 4 | 1.547336% |
| 1:32 | 8 | 3.070730% |
| 1:16 | 17 | 6.412735% |
| 1:8 | 34 | 12.414239% |
| 1:4 | 74 | 25.060943% |
| 1:2 | 178 | 50.039994% |

These are model estimates, not guaranteed rates for deterministic RNG or for every encounter algorithm. In the 1:8 case, 34 is the nearest integer candidate budget (approximately 1 in 8.055); 35 would exceed 12.5%. Count total candidates, not additional retries.

## 3. Generic Pokémon creation

The following symbols are descriptive reverse-engineering labels.

| File offset | Role in audited build |
| --- | --- |
| 0x067B4C | CreateMon |
| 0x067BBC | CreateBoxMon |
| 0x067BF8 | Hook on the non-fixed-PID path |
| 0x067C04 | Thumb pointer 0x09FFDFD1 |
| 0x1FFDFD0 | PID candidate selection routine |
| 0x1FFE054 | 32-bit roll budget, 34 (0x22) |
| 0x1FFE01A | Comparison against 254 |

CreateMon delegates to CreateBoxMon. If a personality was supplied explicitly, the hook is bypassed. The ordinary player-OT route reads the player's public and secret trainer IDs, XORs them, and selects up to 34 candidates. OT modes 1 and 2 have a single-roll branch; do not apply the player's OT shiny test indiscriminately to those modes.

The underlying 32-bit linear congruential generator uses multiplier 0x41C64E6D, increment 0x6073 and modulo 2^32, with state at RAM address 0x03005D80 in this build. Each candidate consists of two successive upper-16-bit RNG outputs, the first forming PID_low16.

Independent pseudocode for the ordinary player-OT path (not a complete replacement for the assembly, which also handles register preservation, other OT modes and a bounded VCOUNT timing wait):

```python
def select_pid(seed, tid, sid, rolls=34):
    assert rolls >= 1
    for _ in range(rolls):
        seed = (seed * 0x41C64E6D + 0x6073) & 0xFFFFFFFF
        lo = seed >> 16
        seed = (seed * 0x41C64E6D + 0x6073) & 0xFFFFFFFF
        hi = seed >> 16
        if (lo ^ hi ^ tid ^ sid) <= 254:
            break
    return (hi << 16) | lo, seed
```

The generated PID and updated RNG state must match the game engine's expectations. The PID also influences nature, gender and ability in Generation III; avoid arbitrary post-creation PID replacement that could break dependent fields or requested constraints.

### Gifts and stationary encounters

| Path | File offsets / call chain |
| --- | --- |
| Starter | 0x0B117E → 0x0F9244 → CreateMon |
| Give Pokémon script command 0x79 | 0x09B305 handler entry (Thumb-aligned 0x09B304) → 0x0F9244; CreateMon call at 0x0F9274 |
| Give egg command 0x7A | 0x09B384 → 0x0F92C8 → 0x070954 |
| Stationary battle command 0xB6 | 0x09B674 → 0x0F93A0; CreateMon call at 0x0F93D2 |

Examples of literal event script locations in the audited build:

| Encounter | Script command offset |
| --- | --- |
| Beldum | 0x22286A |
| Castform | 0x27005A |
| Lileep | 0x211A43 |
| Anorith | 0x211AE6 |
| Regirock | 0x22DA0E |
| Regice | 0x238F64 |
| Registeel | 0x239066 |
| Rayquaza | 0x23972D |
| Groudon | 0x23B03F |
| Kyogre | 0x23B110 |
| Jirachi | 0xE41803 |

The inspected gift and stationary routes generate new PIDs with the player's OT. Groudon and Kyogre share the ordinary 34-roll mechanism; their inspected battle-start events do not substitute a different PID. The event paths must be traced, rather than assuming every legendary is handled identically. Deoxys was confirmed by player testing, but its complete script-to-constructor chain was not independently identified in this audit.

## 4. Wild encounters: prediction, original generator, and actual-result verification

Wild Pokémon require additional handling because the engine can constrain generated PIDs by nature or other encounter conditions. Increasing only the generic CreateBoxMon roll budget is insufficient for paths that supply a fixed PID. The audited build instead wraps the relevant wild generators.

| File offset | Function |
| --- | --- |
| 0x0B4F4C | TryGenerateWildMon (ordinary generator) |
| 0x0B505C | Mass outbreak generator |
| 0x0B5730 | Fishing entry |
| 0x1FFE174 | Ordinary wild wrapper |
| 0x1FFE1D8 | Outbreak wrapper |
| 0x1FFE244 | Fishing wrapper, including Feebas branch |
| 0x1FFE30C | Candidate prediction and seed selection |
| 0x1FFE648 | Candidate evaluation helper |
| 0x1FFE568 | Ordinary prediction budget: 34 |
| 0x1FFE56C | Additional prediction budget: 136 |
| 0x1FFE178, 0x1FFE1DC, 0x1FFE24C | Outer wrapper attempt limits: 8 |
| 0x1FFE570, 0x1FFE574 | Retry-mode budgets: 65536 and 262144 |

The predictor accounts for encounter conditions and searches for a candidate seed, then the original generator runs from the selected state. Crucially, the wrapper checks the *actual* generated Pokémon's PID XOR OT ID against the shiny condition (<= 254). For ordinary wild encounters and outbreaks the real result check is at 0x1FFE1B2 and 0x1FFE21C, respectively; fishing uses 0x1FFE2D6. The actual generated Pokémon data is read at RAM 0x02024744. If a prediction claimed success but the generated Pokémon is non-shiny, retries are bounded.

Keep the original encounter generator and its creation constraints. Do not treat all three wrappers as unconditional PID loops or interpret the eight outer attempts as eight independent 34-roll chances. The ordinary prediction budget and auxiliary scan budget are distinct from the retry-mode budgets; the latter are designed to handle disagreement rather than to boost every encounter.

Paths investigated include land, surfing, Rock Smash, Safari Zone, Sweet Scent, mass outbreaks and fishing (including Feebas). Synchronize, Cute Charm, Safari Pokéblocks and other conditional RNG effects were not exhaustively executed. The exact conditional shiny probability for those special cases remains unverified. A future implementation should validate its predictor against the actual generator for each path.

## 5. Daycare egg generation

| File offset | Role |
| --- | --- |
| 0x070114 | Daycare PID-generation hook |
| 0x1FFED60 | Seed selection / replay routine |
| 0x1FFEE24 | 32-bit candidate budget: 34 |
| 0x1FFEDCE | Shiny threshold comparison |

The daycare has its own personality generation sequence. The hook saves relevant RNG state, runs the original generation routine for candidate seeds, reads the generated PID from the daycare data, and checks its shiny XOR against the player's ID. On success it restores the chosen input seed for the original generation routine to replay. If all attempts fail, the original seed is used. It also preserves the secondary RNG state while probing. Candidate seed progression uses 0xDE52E695 and 0x48EC56CD.

Unlike the simple creation loop, this is a search-and-replay design. Do not replace it with a generic PID overwrite after the egg hatches. Preserve breeding mechanics including inheritance and any nature constraints. The normal no-Everstone model was simulated; Everstone-specific branches and every parent combination were not exhaustively tested.

An egg's PID is normally determined before hatching. Save before generating the egg when testing different RNG states. Hatching the same egg repeatedly is not a fresh roll.

## 6. Roaming Latias and Latios

Initialization at 0x161CBC invokes the roamer creation routine at 0x161B94. The internal species IDs 407 and 408 correspond to Latias and Latios. The CreateMon call at 0x161BE6 uses a non-fixed PID and the player's OT. The resulting PID is stored in roamer save data at 0x161C1A. Later encounters load this saved identity through the fixed-PID creation path (call at 0x161E46 to 0x068060).

The enhanced probability therefore applies when the roamer is initially generated, not every time it appears in the wild. For the post-League TV/mother event, save before choosing the roamer and vary RNG timing. A ROM patch applied after the roamer has already been generated will not change its saved PID.

## 7. Direct NPC trades: known exception

At 0x07E7E8, an NPC trade constructor loads a 60-byte entry from the table at 0x338ED0. Species is at entry +12, OT ID at +24, and PID at +36. At 0x07E82E it calls CreateMon with a fixed PID and fixed OT. These bypass the enhanced generic search.

| Received Pokémon | Entry offset | OT ID | PID | Shiny XOR | Requested Pokémon |
| --- | --- | --- | --- | ---: | --- |
| Snorlax | 0x338ED0 | 0x00009746 | 0x00000084 | 38850 | Togepi |
| Farfetch'd | 0x338F0C | 0x0001210C | 0x0000006F | 8546 | Volbeat |
| Porygon | 0x338F48 | 0x0000B4CD | 0x0000008C | 46145 | Bagon |
| Lapras | 0x338F84 | 0x00016559 | 0x0000008B | 26067 | Feebas |

All four XOR values exceed 254; their direct trade shiny probability is zero. Resetting before the trade will not change the fixed personality. The wild encounter-table scan (126 entries) did not find these four species.

For the original living-dex goal, all four are obtainable as new offspring through breeding with Ditto, including genderless Porygon. This provides the enhanced egg probability without modifying NPC identities. Direct shiny trade support would be a separate feature, requiring deliberate rerolling using the trade's own OT and preserving the intended trade attributes. It was not implemented or tested here.

## 8. Diagnostic test: Groudon and Kyogre

A small player sample (about 40–50 attempts per Pokémon, two shinies each) prompted a targeted diagnostic. A low count alone does not establish a broken rate: RNG states and short samples can vary considerably.

To isolate the candidate budget as the only intended behavior change, a temporary test build used 178 rolls for these two species (internal IDs 404 and 405), retaining 34 for all other ordinary player-OT species.

- The original budget load at 0x1FFDFFE was redirected to a small trampoline in verified unused space at 0x1FFE068.
- The trampoline loaded the species from the caller stack at SP + 38 in this specific hook's stack layout, selected 178 only for IDs 404 and 405, otherwise 34, and returned to 0x1FFE000.
- Only 22 ROM bytes differed. Fixed-PID and other OT paths still bypassed this selector.
- Temporary test build CRC32: EFF8C9E6. It is not the final 1:8 ROM.
- 4,096 limited Thumb-interpreter tests (512 per species across eight species IDs) agreed with the respective mathematical RNG models for selected PID and final seed. All 3,072 non-target cases were unchanged.
- The player reported approximately every second Groudon/Kyogre encounter was shiny using the test build.
- The final 1:8 build retained the original 34-roll method.

This test supports the conclusion that the 1:8 and 1:2 builds use the same ordinary candidate-selection logic for those species, with a different roll budget. It does not imply that individual real-world attempts will alternate shiny/non-shiny.

## 9. Verification evidence and limitations

### Repeated computational tests

The ordinary PID hook was executed with a limited Thumb instruction interpreter for 2,048 reproducible pseudorandom input seeds and trainer-ID XOR values. Selected PID and final RNG state matched the independent model in every case. The interpreter models memory/register behavior needed by the hook; VCOUNT is not a real hardware timer in this harness.

A compiled simulation used 2 million mixed initial seeds each for trainer XOR values 0x0000, 0x0001, 0x1234, 0xABCD, 0xFFFF and 0x7300.

| XOR | 34-roll shiny count / 2M | 178-roll shiny count / 2M |
| --- | ---: | ---: |
| 0x0000 | 248008 | 1001033 |
| 0x0001 | 248044 | 1001038 |
| 0x1234 | 248499 | 1000567 |
| 0xABCD | 247464 | 1000457 |
| 0xFFFF | 248222 | 1000105 |
| 0x7300 | 248615 | 1000716 |

Aggregate estimates are about 12.407% for the 34-roll model and 50.038% for the 178-roll model. These sample several trainer IDs and do not establish an exact all-seed distribution.

The ordinary egg model used 2 million inputs for each of three trainer-XOR values, giving 12.43850%, 12.44470%, and 12.41430%. This is a model of the normal breeding path, not full instruction-level or emulator verification of daycare.

A direct Thumb BL scan of the first 0x200000 ROM bytes found 30 direct calls to CreateMon and two to CreateBoxMon. Such a scan is supplemental evidence; it is not proof of complete coverage of all indirect calls, scripts, relocated routines or embedded data.

### Coverage matrix

| Category | Code evidence | Player testing / status |
| --- | --- | --- |
| Starters | Generic creation traced | Reported working |
| Wild encounters | Wrappers, prediction and actual-result checks inspected | Reported working; special conditions not exhaustive |
| Daycare eggs | Separate seed selection hook; model simulation | Reported working |
| Fossil revivals / Beldum / Castform | Gift creation traced | Not separately play-tested in this audit |
| Groudon and Kyogre | Stationary path traced; targeted 1:2 diagnostic verified | Shinies observed at 1:8; approximately half at 1:2 |
| Rayquaza / Regi trio | Stationary script path identified | Not individually play-tested in this audit |
| Jirachi | Stationary script identified | Player reported 2 shinies in 12 attempts |
| Deoxys | Full event chain not independently resolved | Player reported 2 shinies in 12 attempts |
| Latias / Latios (roamer) | Generation and save persistence traced | Not independently play-tested |
| NPC trades | Fixed PID/OT analyzed | Direct trades non-shiny; offspring alternative |
| Other hack-specific / unusual paths | Incomplete | Require additional audit |

Small player samples are corroboration, not statistical proof of the advertised probability. No full GBA emulator run, complete game playthrough, or every-species hardware test was conducted as part of this reverse-engineering audit.

## 10. Checklist for reproducing the method on another copy or rate

This section is an offset guide, not a universal ready-to-apply binary patch for arbitrary copies of the hack. The downloadable patches above are suitable only for the matching input fingerprint. The audited modified binary's offsets are a reference for locating and checking equivalent functions on another copy. They cannot reconstruct missing hooks merely by editing three constants in the original game.

1. Back up the input ROM and save separately. Record the input hash and size.
2. Locate the original shiny predicate and verify the actual boundary.
3. Identify CreateMon/CreateBoxMon and trace fixed-PID and OT modes. Add or locate the ordinary candidate-selection hook with the correct ABI and positive bounded roll budget.
4. Trace all wild generation entry points, including fishing and outbreaks. Preserve requested PID constraints and verify the *actual* generated Pokémon after any prediction or seed-selection step.
5. Trace the separate daycare PID generator. Prefer bounded search and replay of the native generator over arbitrary PID substitution; preserve both RNG states and inheritance.
6. Trace starter, gift, fossil, static battle, scripted event and roamer creation. Check which event sets the PID and whether later code overwrites it.
7. For fixed-identity NPC trades, retain the original behavior unless direct trade shiny support is specifically requested.
8. For a different target probability, compute a candidate budget and audit all relevant bounds together. In the already modified build, the three 34-valued words (0x1FFE054, 0x1FFEE24, 0x1FFE568) are useful starting points, but the wild predictor also uses an auxiliary 136-count bound and retry-mode limits. Changing only three numbers is **not** a verified universal patch. Maintain the intended auxiliary budget relationship only after confirming its implementation and performance requirements.
9. Check branch range, alignment, Thumb pointers, stack layout, register preservation, literal pools, unused space, ROM size and hardware timing. Do not overwrite neighboring patches. Reject mismatching input signatures.
10. Validate disassembly and compare only intended byte changes. Use an instruction interpreter or emulator, reference model, large seed samples, and targeted high-rate diagnostic builds to isolate questionable paths. Preserve established changes when adjusting a single species or category.
11. Test actual gameplay on a fresh save and an existing save. Vary RNG state; avoid repeatedly loading an identical state before the same encounter. For eggs and roamers, save before initial PID generation. Verify ordinary and special-case encounters, breeding constraints, stability and existing shiny identity.
12. Publish only original documentation or appropriately authorized patch material, with a tested base-version fingerprint and honest caveats. Do not distribute the full ROM or personal saves.

A repeatable read-only fingerprint checker for the known modified build follows. It does not modify or export ROM contents.

```python
import hashlib
import pathlib
import struct
import sys
import zlib

rom = pathlib.Path(sys.argv[1]).read_bytes()
expected = "a570b8df20e706dabaddffa93cd056aa89c29a003c11dbb098f6795f013a496a"
digest = hashlib.sha256(rom).hexdigest()
print("Size:", len(rom))
print("SHA-256:", digest)
print("CRC32: %08X" % zlib.crc32(rom))
if digest != expected:
    raise SystemExit("Different binary: do not assume these offsets are valid.")
for offset, value in [
    (0x067C04, 0x09FFDFD1),
    (0x1FFE054, 34),
    (0x1FFEE24, 34),
    (0x1FFE568, 34),
    (0x1FFE56C, 136),
]:
    actual = struct.unpack_from("<I", rom, offset)[0]
    assert actual == value, (hex(offset), actual, value)
print("Known audited 1:8 build; expected constants verified.")
```

## 11. Save compatibility and practical use

Because the original shiny check and save structure remain unchanged, the updated generation logic does not by itself reinterpret existing Pokémon. New generation uses the new odds. Eggs, roamers and other Pokémon whose PID has already been stored are not rerolled by a later ROM patch.

Keep an independent .sav backup before reflashing a cartridge. Restore it if writing the ROM erases save memory. Future modifications must be checked for compatibility with the exact save layout and any event state already recorded.

## 12. Summary

The essential result is not a single magic byte or a global shiny-threshold edit. It is a coordinated PID-selection strategy across ordinary creation, wild encounter prediction and verification, and daycare generation. Stationary legendary encounters and roaming initialization can share the ordinary creation routine, but stored personalities and fixed-OT trades must be handled correctly.

The audited 34-candidate build is a practical approximately 1:8 implementation for the tested use case. It is not proof of a universal exact rate or every possible Pokémon acquisition path. Reuse the methodology, verify offsets and call paths for your own binary, and document the strength of the evidence for each route.
