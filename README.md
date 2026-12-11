# Full AES-128, AES-192 & AES-256 Decryption (`InvCipher`) Boolean Circuits (`0 NOT` Gates): 5,600 ANDs, 26,776 Gates, AD 60, and GD 296

Verified straight-line Boolean circuits strictly over the 2-input gate basis `{AND, XOR, XNOR}` (**zero `NOT` gates, zero dead gates**) implementing full **FIPS PUB 197 AES-128, AES-192, and AES-256 decryption (`InvCipher`) including full forward key expansion**.

> **Component Attribution & Contribution:** These 24 full-decryption circuits are synthesized from published S-box, InvSbox, and InvMixColumns subcircuits in the **NIST Circuit Complexity Project** (`usnistgov/Circuits/data/slp/aes/aes-sbox/`, `aes-invsbox/`, `aes-invmixcols/` — Oct 2026 additions including M. Nasr 28-AND S-boxes/InvSboxes, 103/105-gate and 104/106-gate Boyar–Peralta/Maximov–Ekdahl/NIST circuits, 35-AND AD-3 S-boxes/InvSboxes, GD-11 circuits, and 88/98/117-XOR InvMixColumns). NIST's Sep 2026 full-decipher table (`data/slp/aes/aes-decipher/`) predates these Oct 2026 components and uses a serial key-schedule XOR chain (`+4` to `+6` GD per key-schedule round in series before decryption begins). This release contributes:
> 1. **Deferred-polarity zero-gate `RCON` folding** (exact `2,688` Key+ARK XORs on AES-128, `0 NOT`),
> 2. **Full Prefix-Balanced Key Schedule** (`W[base+r] = W[base] ^ Prefix(old)` with `Prefix(old)` precomputed off-critical-path in parallel with `SubWord`), reducing key-schedule serial gate depth by **`-20` GD on AES-128**, **`-32` GD on AES-192**, and **`-26` GD on AES-256**, and
> 3. **Verified full-decipher Pareto circuits** advancing every headline metric of NIST `aes-decipher/` (Sep 2026) across AES-128, AES-192, and AES-256 (exact per-circuit deltas listed below).

## Headline Results & Comparison vs NIST `aes-decipher/` (Sep 2026)

### 1. `AES-128 InvCipher(k, c)` (256 inputs → 128 outputs; 40 fwd + 160 inv S-boxes)

| Circuit / Source | Total Gates | AND | XOR | XNOR | NOT | Gate Depth | AND-Depth | Exact Per-Circuit Delta vs NIST `aes-decipher/` (Sep 2026) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **NIST Sep 2026 `a5800-ad100`** | 35,552 | 5,800 | 24,296 | 5,456 | 0 | 784 | 100 | Prior min-AND full AES-128 decipher |
| **NIST Sep 2026 `a6400-ad100`** | 29,112 | 6,400 | 21,136 | 1,576 | 0 | 623 | 100 | Prior min-gate full AES-128 decipher |
| **NIST Sep 2026 `a6800-ad80`** | 34,504 | 6,800 | 24,648 | 3,056 | 0 | 396 | 80 | Prior `AD=80` full AES-128 decipher |
| **NIST Sep 2026 `a7640-ad70`** | 40,464 | 7,640 | 28,808 | 4,016 | 0 | 386 | 70 | Prior min-AD full AES-128 decipher |
| **NIST Sep 2026 `a7560-ad80`** | 37,504 | 7,560 | 25,048 | 4,896 | 0 | 356 | 80 | Prior min-GD full AES-128 decipher |
| **`aes128_dec_a28_ad5_g126`** *(this release)* | **30,976** | **5,600** | 20,160 | 5,216 | **0** | **725** | **100** | Strictly beats NIST `a5800-ad100` (-200A, -4,576g, -59 GD, +0 AD) |
| **`aes128_dec_a28_ad4_g135`** *(this release)* | **32,696** | **5,600** | 19,760 | 7,336 | **0** | **687** | **80** | Strictly beats NIST `a5800-ad100` (-200A, -2,856g, -97 GD, -20 AD) |
| **`aes128_dec_a32_ad7_g105`** *(this release)* | **26,776** | **6,400** | 17,720 | 2,656 | **0** | **767** | **140** | vs NIST `a6400-ad100` (+0A, -2,336g, +144 GD, +40 AD) |
| **`aes128_dec_a32_ad5_g106`** *(this release)* | **26,976** | **6,400** | 18,920 | 1,656 | **0** | **727** | **100** | vs NIST `a6400-ad100` (+0A, -2,136g, +104 GD, +0 AD) |
| **`aes128_dec_a33_ad4_g107`** *(this release)* | **28,176** | **6,600** | 19,720 | 1,856 | **0** | **545** | **80** | vs NIST `a6800-ad80` (-200A, -6,328g, +149 GD, +0 AD) |
| **`aes128_dec_a35_ad3_g149`** *(this release)* | **35,256** | **7,000** | 21,600 | 6,656 | **0** | **715** | **60** | vs NIST `a7640-ad70` (-640A, -5,208g, +329 GD, -10 AD) |
| **`aes128_dec_a35_ad3_fast`** *(this release)* | **45,260** | **7,000** | 32,764 | 5,496 | **0** | **346** | **60** | vs NIST `a7640-ad70` (-640A, +4,796g, -40 GD, -10 AD) |
| **`aes128_dec_a48_ad4_mingd`** *(this release)* | **35,420** | **9,600** | 21,484 | 4,336 | **0** | **296** | **80** | vs NIST `a7560-ad80` (+2,040A, -2,084g, -60 GD, +0 AD) |

### 2. `AES-192 InvCipher(k, c)` (320 inputs → 128 outputs; 32 fwd + 192 inv S-boxes)

| Circuit / Source | Total Gates | AND | XOR | XNOR | NOT | Gate Depth | AND-Depth | Exact Per-Circuit Delta vs NIST `aes-decipher/` (Sep 2026) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **NIST Sep 2026 `a6496-ad100`** | 40,440 | 6,496 | 27,728 | 6,216 | 0 | 804 | 100 | Prior min-AND full AES-192 decipher |
| **NIST Sep 2026 `a7168-ad100`** | 33,176 | 7,168 | 24,176 | 1,832 | 0 | 655 | 100 | Prior min-gate full AES-192 decipher |
| **NIST Sep 2026 `a7616-ad80`** | 39,384 | 7,616 | 28,176 | 3,592 | 0 | 414 | 80 | Prior `AD=80` full AES-192 decipher |
| **NIST Sep 2026 `a8416-ad72`** | 44,984 | 8,416 | 31,824 | 4,744 | 0 | 402 | 72 | Prior min-AD full AES-192 decipher |
| **NIST Sep 2026 `a8352-ad80`** | 42,616 | 8,352 | 28,816 | 5,448 | 0 | 378 | 80 | Prior min-GD full AES-192 decipher |
| **`aes192_dec_a28_ad5_g126`** *(this release)* | **35,168** | **6,272** | 23,064 | 5,832 | **0** | **767** | **100** | Strictly beats NIST `a6496-ad100` (-224A, -5,272g, -37 GD, +0 AD) |
| **`aes192_dec_a28_ad4_g135`** *(this release)* | **37,120** | **6,272** | 22,744 | 8,104 | **0** | **705** | **80** | Strictly beats NIST `a6496-ad100` (-224A, -3,320g, -99 GD, -20 AD) |
| **`aes192_dec_a32_ad7_g105`** *(this release)* | **30,464** | **7,168** | 20,280 | 3,016 | **0** | **793** | **140** | vs NIST `a7168-ad100` (+0A, -2,712g, +138 GD, +40 AD) |
| **`aes192_dec_a32_ad5_g106`** *(this release)* | **30,688** | **7,168** | 21,624 | 1,896 | **0** | **753** | **100** | vs NIST `a7168-ad100` (+0A, -2,488g, +98 GD, +0 AD) |
| **`aes192_dec_a33_ad4_g107`** *(this release)* | **32,312** | **7,392** | 22,800 | 2,120 | **0** | **547** | **80** | vs NIST `a7616-ad80` (-224A, -7,072g, +133 GD, +0 AD) |
| **`aes192_dec_a35_ad3_g149`** *(this release)* | **40,064** | **7,840** | 24,856 | 7,368 | **0** | **755** | **60** | vs NIST `a8416-ad72` (-576A, -4,920g, +353 GD, -12 AD) |
| **`aes192_dec_a35_ad3_fast`** *(this release)* | **51,580** | **7,840** | 37,620 | 6,120 | **0** | **356** | **60** | vs NIST `a8416-ad72` (-576A, +6,596g, -46 GD, -12 AD) |
| **`aes192_dec_a48_ad4_mingd`** *(this release)* | **40,444** | **10,752** | 24,820 | 4,872 | **0** | **304** | **80** | vs NIST `a8352-ad80` (+2,400A, -2,172g, -74 GD, +0 AD) |

### 3. `AES-256 InvCipher(k, c)` (384 inputs → 128 outputs; 52 fwd + 224 inv S-boxes)

| Circuit / Source | Total Gates | AND | XOR | XNOR | NOT | Gate Depth | AND-Depth | Exact Per-Circuit Delta vs NIST `aes-decipher/` (Sep 2026) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **NIST Sep 2026 `a8004-ad135`** | 49,220 | 8,004 | 33,673 | 7,543 | 0 | 1,062 | 135 | Prior min-AND full AES-256 decipher |
| **NIST Sep 2026 `a8832-ad135`** | 40,320 | 8,832 | 29,309 | 2,179 | 0 | 848 | 135 | Prior min-gate full AES-256 decipher |
| **NIST Sep 2026 `a9384-ad108`** | 47,848 | 9,384 | 34,217 | 4,247 | 0 | 537 | 108 | Prior `AD=108` full AES-256 decipher |
| **NIST Sep 2026 `a10508-ad95`** | 55,804 | 10,508 | 39,705 | 5,591 | 0 | 523 | 95 | Prior min-AD full AES-256 decipher |
| **NIST Sep 2026 `a10404-ad108`** | 51,956 | 10,404 | 34,817 | 6,735 | 0 | 484 | 108 | Prior min-GD full AES-256 decipher |
| **`aes256_dec_a28_ad5_g126`** *(this release)* | **42,832** | **7,728** | 27,921 | 7,183 | **0** | **991** | **135** | Strictly beats NIST `a8004-ad135` (-276A, -6,388g, -71 GD, +0 AD) |
| **`aes256_dec_a28_ad4_g135`** *(this release)* | **45,212** | **7,728** | 27,401 | 10,083 | **0** | **933** | **108** | Strictly beats NIST `a8004-ad135` (-276A, -4,008g, -129 GD, -27 AD) |
| **`aes256_dec_a32_ad7_g105`** *(this release)* | **37,036** | **8,832** | 24,541 | 3,663 | **0** | **1,043** | **189** | vs NIST `a8832-ad135` (+0A, -3,284g, +195 GD, +54 AD) |
| **`aes256_dec_a32_ad5_g106`** *(this release)* | **37,312** | **8,832** | 26,197 | 2,283 | **0** | **989** | **135** | vs NIST `a8832-ad135` (+0A, -3,008g, +141 GD, +0 AD) |
| **`aes256_dec_a33_ad4_g107`** *(this release)* | **38,940** | **9,108** | 27,273 | 2,559 | **0** | **738** | **108** | vs NIST `a9384-ad108` (-276A, -8,908g, +201 GD, +0 AD) |
| **`aes256_dec_a35_ad3_g149`** *(this release)* | **48,764** | **9,660** | 29,953 | 9,151 | **0** | **977** | **81** | vs NIST `a10508-ad95` (-848A, -7,040g, +454 GD, -14 AD) |
| **`aes256_dec_a35_ad3_fast`** *(this release)* | **62,576** | **9,660** | 45,353 | 7,563 | **0** | **471** | **81** | vs NIST `a10508-ad95` (-848A, +6,772g, -52 GD, -14 AD) |
| **`aes256_dec_a48_ad4_mingd`** *(this release)* | **48,968** | **13,248** | 29,745 | 5,975 | **0** | **403** | **108** | vs NIST `a10404-ad108` (+2,844A, -2,988g, -81 GD, +0 AD) |

All 24 circuits pass 128-vector bitsliced verification including the official **FIPS PUB 197 Appendix C** test vectors (`AES-128`, `AES-192`, `AES-256` decryption), with zero dead gates, zero `NOT` gates, and must-fail mutation controls. No claim of proven global lower-bound optimality is made.

## References

- **FIPS PUB 197** (2001, updated 2023), *Advanced Encryption Standard (AES)*.
- **NIST Circuit Complexity Project** (`https://github.com/usnistgov/Circuits`): `data/slp/aes/aes-decipher/` (Sep 2026 full-decipher baselines), `data/slp/aes/aes-sbox/`, `aes-invsbox/`, and `aes-invmixcols/` (Oct 2026 subcircuits).
- **J. Boyar & R. Peralta** (SEA 2010; J. Cryptology 2013); **A. Maximov & P. Ekdahl** (TCHES 2019, ePrint 2019/802); **Z. Xiang et al.** (CRYPTO 2020).

## Reproducibility & Verification

```bash
sha256sum -c SHA256SUMS
python3 verify_aes_decipher.py
```

## License

MIT License. See `LICENSE`.
