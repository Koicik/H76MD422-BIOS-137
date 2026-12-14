# Huananzhi H76MD422 (B760M-D4 V2.0) — BIOS microcode 0x137 kit

Replaces the CPU microcode with Intel's latest **0x137**, plus a UEFI flashing stick and a rollback image.

> ⚠️ **This package has never been flashed to real hardware.**
> The image passed 42 binary-level self-checks (41 pass; the single FAIL was a bug in the test script's own assumption, and the image was confirmed sound). It has **not** been written to the board and booted.
> The hardware-verified build is 0x133: <https://github.com/Koicik/H76MD422-BIOS>
> Use 0x133 for stability; use 0x137 only if you accept the unverified status.

Board: Huananzhi B760M-D4 V2.0 (firmware code H76MD422). Base image: a community mod of the vendor 2025-09-18 release with NvStrapsReBar injected (MD5 `BBD69EFA2923500E911596531FEEAC51`). The ReBar injection is not the work of this repo's author.

## Version lineage

CPUID `06-B7-01` (i5-14600KF = 0xB0671), from Intel's `Intel-Linux-Processor-Microcode-Data-Files`:

| Version | Date | Size (B) | Note |
| --- | --- | --- | --- |
| 0x104 | 2022-04-19 | 197,632 | what the vendor BIOS actually loads |
| 0x12F | 2025-03-17 | 219,136 | present in the image, never referenced by FIT |
| 0x132 | 2025-10-08 | 219,136 | |
| 0x133 | 2025-10-08 | 219,136 | used by the sister repo, fits in place |
| 0x137 | 2026-02-18 | 246,784 | **this repo** |

Official 0x137 file: MD5 `92CAB938D0A4EC37FCE091F3E3649631`, flags = `0x36`.

## Why 0x137 has to be relocated

0x137 is 246,784 bytes — 27,648 bytes larger than the 0x12F slot (219,136 B), and the free tail of the microcode FV is only 224,400 bytes. So the whole block is moved into free space inside the FV at 0xC80000 and the FIT entry is repointed at it.

**The landing site is 0xCAE000, not 0xCADC40** — that was the fix in the second build. Placing it at 0xCADC40 overlapped 21 bytes of FF padding at the tail of the last FFS file. Overwriting padding is usually harmless, but those bytes sit inside a file's declared length, so it is not something to touch. Now:

- last FFS file ends at `0xCADC2B`
- 8-byte aligned free space starts at `0xCADC30`
- `0xCADC30–0xCADFFF` is left as 976 bytes of pure FF, so any FFS-chain walker stops cleanly on 24 consecutive FF bytes and never mistakes the block for a corrupt FFS file
- the block occupies `0xCAE000–0xCEA3FF`; 351,232 bytes of free space remain in that FV

The CPU does not care that the block sits in a "non-microcode" FV: it only reads the physical address recorded in the FIT entry, straight from the SPI mapping (`0xFF000000 + offset`). 0xCAE000 maps to `0xFFCAE000`.

To be sure nothing else rewrites that pointer, the whole image was scanned for 4-byte address strings:

| Pattern | Stock | Patched | Conclusion |
| --- | --- | --- | --- |
| `0xFFA1A580` (FIT table) | 1 | 1 | only the FIT pointer at 0xFFFFC0 |
| `0xFF949800` (old 0x104) | 1 | 0 | that single occurrence *was* FIT entry 7 |
| `0xFF830400` (microcode area) | 5 | 5 | unchanged between builds |

No module hardcodes the microcode address, and there is no second "CPUID → address" map that could undo the change at boot.

## What changed

Relative to the base mod (MD5 `BBD69EFA2923500E911596531FEEAC51`):

| Offset | Length | Change |
| --- | --- | --- |
| 0x00CAE000 – 0x00CEA3FF | 246,784 B | 0x137 microcode written over 0xFF filler |
| 0x00A1A5F0 – 0xA1A5F7 | 8 B | FIT entry 7 address `0xFF949800` → `0xFFCAE000` |
| 0x00A1A5FF | 1 B | FIT entry 7 checksum byte `00` → `55` (16-byte sum ≡ 0) |

245,799 bytes differ in total, all within those three ranges. Descriptor + ME, NVRAM, the original 0x104 and 0x12F copies, the NvStrapsReBar injection area and everything from 0xD40000 to the end are byte-identical.

## Contents

```
flash-kit/                     ← copy the CONTENTS to the root of a FAT32 USB stick
  startup.nsh                  menu only
  1.nsh      → flash 0x137
  2.nsh      → restore pre-mod image
  EFI/
    Fpt.efi
    fparts.txt
    H76MD422_137_bios.bin      12,648,448 B  BIOS region (the one you flash)
    H76MD422_137_full.bin      16,777,216 B  full image (fallback only)
    ROLLBACK_bios.bin          12,648,448 B  pre-mod state
    BOOT/bootx64.efi, bootia32.efi
```

`FPT -bios -f` needs the file size to equal the region size: use `_bios.bin` (12,648,448 B = 0xC10000) with `-bios`, and the 16 MB image only with plain `FPT -f`.

| Region | Range | Size |
| --- | --- | --- |
| Descriptor | 0x000000–0x000FFF | 4 KB |
| ME | 0x001000–0x3DAFFF | ~3.8 MB |
| BIOS | 0x3F0000–0xFFFFFF | 12,648,448 B |

## Flashing

1. **Disable Secure Boot** — the bundled EFI binaries are unsigned (PE certificate table length = 0), and this board has no built-in EFI Shell fallback.
2. Copy the contents of `flash-kit/` to the root of a FAT32 stick, boot in UEFI mode.
3. Nothing runs by itself — type `1.nsh` to flash or `2.nsh` to restore.
4. Four steps: backup → write → read back → write result file and reboot after 5 s (stop on failure). Success is `FPT Operation Passed`; backup and read-back should be 12,648,448 bytes. On a size mismatch, fall back to `FPT -f H76MD422_137_full.bin`.
5. **Power-cycle** and restore: microcode switch = Disabled, VMD = Enabled, Secure Boot as needed, boot order with the system disk first.

## Verify

```
reg query "HKLM\HARDWARE\DESCRIPTION\System\CentralProcessor\0" /v "Update Revision"
```

`37 01 00 00` means 0x137 is actually loaded. `04 01 00 00` means it is not.

## Rollback

- Stick in hand: boot, type `2.nsh`.
- In the shell: `FPT -bios -f bios_backup.bin` (made by step 4.1).
- Afterwards set the microcode switch back to **Enabled**.

## Cost

Microcode from 0x12F onward includes Intel's Vmin Shift fix for 13th/14th gen. The price is that undervolt protections are enforced, CEP is stricter and TVB is limited. **On 0x104 your undervolt/OC profile works; after 0x137 it will most likely be rejected or neutralised and temperatures may go up.** This is known behavior from documentation, not measured on this board.

Losing power mid-flash bricks the board, and this model has no dual BIOS and no SPI programmer rescue path. Flashing corrupt Flash cannot be fixed with a CMOS clear.

## Self-check record

42 binary checks, 41 passed. The only FAIL came from the test script asserting that the 10 FIT microcode entries are ordered by ascending address and back-to-back — but FIT entries are ordered by CPUID, so entry 7 having a higher address than entries 8–10 is normal. Re-testing with "pairwise non-overlapping" passed, minimum gap 0 B.

Passing checks include: FV header checksum = 0, FFS chain of 7 files with no overlap and 976 bytes of FF gap, microcode block 32-bit word sum ≡ 0, block header rev = 0x137 / cpuid = 0xB0671 / TotalSize = 246,784 / date 2026-02-18, byte-identical to Intel's official `06-b7-01`, all 10 FIT microcode entries landing on valid headers, FIT pointer at 0xFFFFC0 unchanged, and the region slice byte-identical to the full image from 0x3F0000.

## Checksums

| File | Size (B) | SHA256 |
| --- | --- | --- |
| `H76MD422_137_bios.bin` | 12,648,448 | `B1C422FB03F527569690AF9A97A27180E7E1BFB8A312BC4D265BEA47533D24B8` |
| `H76MD422_137_full.bin` | 16,777,216 | `6666FFEA62384836E25C675F84A0DC51E28D73AABEF0E2B857E4BBCB31082A15` |
| `ROLLBACK_bios.bin` | 12,648,448 | `C11B5AD1A8693CEFBFFA42B9D11C5B1DAC4B91879007724A53D2388FA4DE9401` |

MD5: `H76MD422_137_bios.bin` = `57730214757F543C30E3CBCA892987D0`, `H76MD422_137_full.bin` = `1E7282C7AD8AF1BD1DE8196597329360`, `ROLLBACK_bios.bin` = `AB3A26722EF9C773128D5157851218F0`.

## Disclaimer

Derived from Huananzhi's official BIOS and a community mod; rights remain with the vendor and the mod author respectively. Distributed only for owners of this board doing their own repair/upgrade work. Flashing a BIOS is high-risk — **at your own risk**.
