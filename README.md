# OPPO Find N6 (CPH2765) — stock ABL & efisp dumps

Raw partition dumps shared for [SuperTurtleDev/gbl_root_canoe](https://github.com/SuperTurtleDev/gbl_root_canoe) issue #102 / #99 (GBL / fake-locked bootloader research on Snapdragon 8 Elite Gen 5).

Realted to [https://github.com/smulikHakipod/oppo-n6-timer-exploit](https://github.com/smulikHakipod/oppo-n6-timer-exploit) as well 

**Device / firmware at capture time**

| Field | Value |
|---|---|
| Model | OPPO Find N6, CPH2765 (device OP6271L1) |
| Region / build | EX01 export, ColorOS 17.0.0.101(EX01), OTA CPH2765_11_C.23 |
| Android / patch | 17 / 2026-10-01 |
| Kernel | 6.12.69-android16-6-g242e1a07f878-ab15865446-4k |
| Active slot | `_a` |

**Files**

| File | Size | SHA-256 | Notes |
|---|---|---|---|
| `abl_a.img` | 1,048,576 | `4b3ac72dd3b366186b517573b3467e9d969f504f21feae50a5f5beb289fb87c4` | active slot; EFI FV workspace `Build_S_Vendor/68143` (0003); **no** EFISP/GBL loader |
| `abl_b.img` | 1,048,576 | `2c749dd2e88e93275391f8ff6c804d1f18b24d12bb66d759304047cc8928e136` | inactive slot; workspace `Build_S_Vendor/63252` (0006); **no** EFISP/GBL loader |
| `efisp.img` | 3,145,728 | `bbd05cf6097ac9b1f89ea29d2542c1b7b67ee46848393895f5a9e43fa1f621e5` | entirely zero-filled at capture |

**Verified facts**

- Neither stock slot contains the EFISP/GBL chainload code (`EFISP:`, `Loading GBL app`, `Starting GBL app` absent) — the GBL-capable ABL currently circulating is the older shared OPlus build (278,328 bytes, `5b1a217a5355b2e5467c24926ed11256a51760fa0200abbf25281f64a994fddd`), which matches `ablrepo/CPH2841` (278,528 with 200 trailing zero bytes) and the public Find N6 unlocker.
- `vbmeta_system_a` / `vbmeta_vendor_a`: flags=0 (verify-all), rollback_index `1790812800` (2026-10-01 timestamp).

**Warnings**

- Proprietary OPPO/Qualcomm firmware components, shared for interoperability research only.
- Do **not** flash these without a same-model backup of your own. Flashing an ABL that does not match your firmware's XBL/UEFI set carries brick risk; AVB rollback applies.
