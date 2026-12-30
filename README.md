<div align="center">

# BYPASS CTF 2026 — Challenge Writeups

### **Team Achievers** · `PR474P.exe` · `Omk4r`

![Challenges](https://img.shields.io/badge/Challenges-56_Unique-006b61?style=for-the-badge)
![PDF Pages](https://img.shields.io/badge/PDF_Pages-150-142d33?style=for-the-badge)
![Internal Links](https://img.shields.io/badge/Internal_Links-547-a14327?style=for-the-badge)
![Appendix](https://img.shields.io/badge/Last_Light_Dispatch-66_Records-496466?style=for-the-badge)

<br/>

<img src="./assets/cover.png" alt="BYPASS CTF Writeups Cover — Team Achievers" width="420" />

<br/>

**[Read the Full PDF](./BYPASS-CTF-Writeups-Team-Achievers.pdf)** · **[Master Flag Index](./FLAGS.md)** · **[Raw TXT Writeups](./writeups/Bypass-CTF-Flags-Writeups.txt)**

</div>

---

## Overview

Complete, typeset writeup compilation for **BYPASS CTF 2026** by **Team Achievers** (`PR474P.exe`, `Omk4r`).

The flagship deliverable — [`BYPASS-CTF-Writeups-Team-Achievers.pdf`](./BYPASS-CTF-Writeups-Team-Achievers.pdf) — brings together **56 unique solved challenges**, **66 Last Light Dispatch appendix entries**, detailed **stage notes**, a **reading guide & glossary**, **hierarchical PDF bookmarks**, and **547 verified clickable internal links** across **150 A4 pages**.

### Team

| Team | Members |
|---|---|
| **Team Achievers** | `PR474P.exe`, `Omk4r` |

---

## Repository Structure

```text
Bypass_CTF_2026_Writeups_Team-Achievers-/
├── BYPASS-CTF-Writeups-Team-Achievers.pdf   # Final 150-page compiled & hyperlinked writeup PDF
├── FLAGS.md                                 # Complete 56-flag quick-reference index
├── README.md                                # Repository overview and section breakdown
├── LICENSE                                  # MIT License
├── assets/
│   ├── cover.png                            # Cover preview (page 1)
│   └── contents-preview.png                 # Contents page preview (page 4 — Sections G–I)
└── writeups/
    └── Bypass-CTF-Flags-Writeups.txt        # Raw text writeup archive
```

---

## Collection Breakdown

| Section | Topic | Challenges | Count |
|:---:|---|:---:|---:|
| **A** | Images and sound | `01–10` | 10 |
| **B** | Archives and evidence | `11–17` | 7 |
| **C** | Logic and machines | `18–25` | 8 |
| **D** | Registers and puzzle chains | `26–32` | 7 |
| **E** | Cipher case studies | `33–36` | 4 |
| **F** | Web and binary security | `37–42` | 6 |
| **G** | Additional forensics, audio and archives *(new)* | `43–48` | 6 |
| **H** | Additional logic and puzzle chains *(new)* | `49–52` | 4 |
| **I** | Additional cryptography *(new)* | `53–56` | 4 |
| **App.** | Last Light Dispatch appendix | `66 records` | — |

<p align="center">
  <img src="./assets/contents-preview.png" alt="Contents 03/03 — Sections G, H and I" width="460" />
</p>

### Edition Reconciliation Notes

- **Deduplication:** 11 challenges present in the raw text archive matched existing entries in Sections **A–F** identically and were not duplicated (`#03`, `#13`, `#15`, `#17`, `#19`, `#21`, `#22`, `#25`, `#26`, `#28`, `#32`).
- **#20 The Last Witness:** Retains the original 31-sample flag (372 bytes) as primary, with an editorial callout box on **p. 58** documenting the alternate 32-sample (`gen = 0x00`, 384 bytes) calculation from the raw TXT writeup.
- **#47 Cordyceps Census:** Included as an accepted result (`Cordyceps_Census_2.csv`) alongside companion challenge `#15 Cordyceps Transmission`.
- **#56 VANTAGE vs #39 Vantage Markets:** Distinct challenges — `#56` covers GF(2)-linear S-box cryptanalysis of a custom 128-bit block cipher, while `#39` covers web account-lifecycle security.
- **Flag prefixes:** `#35`, `#38`, `#39`, and `#55` intentionally preserve their original `BYPASS{...}` / `bypass{...}` prefixes verbatim.

---

## Key Techniques Covered

| Domain | Techniques & Tools |
|---|---|
| **Steganography & Audio** | Multi-image seam alignment, cross-seam LSB extraction, L−R side-channel demodulation, DTMF / Goertzel, DSSS spread spectrum, clock-drift DFT |
| **Forensics & Archives** | Custom sector images (`PALM2`, `ASHN2`, `SNTRAIL1`, `BMF3`, `PLX4`), CRC filtering, RIFF chunk walking (`nIDX`/`nARC`), DNS TXID covert channels, 8051/VCD logic captures |
| **Cryptography & Math** | AES-GCM nonce reuse (`GF(2^128)`), RSA partial-prime Coppersmith / LLL, CRT orthogonal lattices, GF(2)-linear block cipher break, Berlekamp–Welch, finite-field arithmetic (`GF(2)`, `GF(2^8)`, `GF(257)`, `GF(65537)`, `GF(65539)`), discrete logs, HMAC-SHA256 / SHAKE256 key chains |
| **Reversing & Logic** | ARM Cortex-M0 Thumb emulation (Unicorn), 8051 EPROM pin descrambling, custom reversible register VMs (`CVM3`/`CVM4`), Mealy FSM inference, degree-≤2 ANF inversion |
| **Algorithms & Optimisation** | OR-Tools CP-SAT, Z3, Held–Karp bitmask DP, CKY weighted grammar parsing, Viterbi decoding, exact rational homography & arithmetic coding (`Fraction`), RANSAC & iterative inlier peeling, meet-in-the-middle |

---

## Complete Challenge Index (56 Challenges)

See [`FLAGS.md`](./FLAGS.md) for a flat reference table, or expand any section below:

<details>
<summary><strong>Section A — Images and sound</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 01 | A Photograph for Sarah | p. 6 | `BYPASS_CTF{4_m3m0ry_7h3_w0rld_c4nn07_3r453}` |
| 02 | The Drawer Ledger | p. 10 | `BYPASS_CTF{l457_5p00n_54v3d_c1v1l1z4710n}` |
| 03 | The Breath We Lost | p. 11 | `BYPASS_CTF{endure_and_survive}` |
| 04 | The Last Exposure | p. 12 | `BYPASS_CTF{th3_c4m3r4_n3v3r_bl1nk3d}` |
| 05 | Overlook Milepost | p. 14 | `BYPASS_CTF{7h3_r04d_83nd5_70w4rd_h0m3}` |
| 06 | Dead Air Hymn | p. 17 | `BYPASS_CTF{dead_air_hymn_1d946854842a069aa56e4dec90da72fb}` |
| 07 | Firefly Radio Silence | p. 18 | `BYPASS_CTF{7h3_57471c_l34rn3d_70_51n9}` |
| 08 | Joel’s Tuning Fork | p. 20 | `BYPASS_CTF{qu137_57r1n95_571ll_51n9}` |
| 09 | Mercy’s Last Resonance | p. 24 | `BYPASS_CTF{7h3_r3pl4y_4w4k35_wh47_7h3_w0rld_f0r907}` |
| 10 | Seattle Subway Echo | p. 28 | `BYPASS_CTF{7h3_w4ll5_wh15p3r_84ck}` |

</details>

<details>
<summary><strong>Section B — Archives and evidence</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 11 | Boston Ash Archive | p. 29 | `BYPASS_CTF{c1nd3r5_c4nn07_8ury_7ru7h}` |
| 12 | FEDRA Blackout Logs | p. 30 | `BYPASS_CTF{7h3_c17y_n3v3r_w0k3}` |
| 13 | Greyhaven: The Last Evacuation | p. 37 | `BYPASS_CTF{RUN-19B7067568_ACK-59B72360AA_AK-6D62D1450D_CL-0B39B69950}` |
| 14 | Midnight Dispatch (WLF2) | p. 38 | `BYPASS_CTF{4_fr3qu3ncy_c4rr13d_h0p3}` |
| 15 | Cordyceps Transmission | p. 44 | `BYPASS_CTF{4_wh15p3r_5urv1v3d_7h3_5p0r35}` |
| 16 | WLF Roll Call | p. 45 | `BYPASS_CTF{3v3ry_m1551n9_f4c3_m4773r3d}` |
| 17 | Ashen Testament | p. 47 | `BYPASS_CTF{ashen_testament_f2bb92ca22d2d6683f745cf3da6b7e86}` |

</details>

<details>
<summary><strong>Section C — Logic and machines</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 18 | Dead Air II | p. 55 | `BYPASS_CTF{l00k_f0r_th3_l1ght_d269cb811397fbf9c74566ba071e364e16feb5fbba629229}` |
| 19 | Firefly Pager | p. 56 | `BYPASS_CTF{F0LLOW_THE_C4LL_GR4PH}` |
| 20 | The Last Witness | p. 57 | `BYPASS_CTF{4ef248bf6f42474673796941a1da774e8cbb724e7ba3a63bb943207760fda763}` |
| 21 | The Machine That Never Ran | p. 59 | `BYPASS_CTF{the_machine_that_never_ran_remembers_who_moved_first}` |
| 22 | Saint Mary’s Circuit | p. 61 | `BYPASS_CTF{7h3_pul53_r3fu53d_70_d13}` |
| 23 | Hollow Automaton | p. 63 | `BYPASS_CTF{hollow_automaton_02be89f94ee7acaa85671ca7c3b50e9f}` |
| 24 | Firefly Infected Trials | p. 70 | `BYPASS_CTF{7h3_1mp05518l3_m4ch1n3_dr34m3d}` |
| 25 | Seraphite Headcount | p. 73 | `BYPASS_CTF{n0_0n3_15_ju57_4_num83r}` |

</details>

<details>
<summary><strong>Section D — Registers and puzzle chains</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 26 | Marlene’s Ledger | p. 76 | `BYPASS_CTF{m3rcy_w45_n3v3r_4_num83r}` |
| 27 | The Reservoir Crossing | p. 78 | `BYPASS_CTF{c4rry_7h3_w319h7_70937h3r}` |
| 28 | Silver Lake Supply Run | p. 86 | `BYPASS_CTF{0n3_m0r3_m1l3_83f0r3_d4wn}` |
| 29 | The Vaccine Courier | p. 91 | `BYPASS_CTF{50m3wh3r3_83y0nd_7h3_w4ll}` |
| 30 | Salt Lake Cipher | p. 94 | `BYPASS_CTF{7h3_7ru7h_5urv1v35_7h3_f1r3}` |
| 31 | Obsidian Lattice | p. 97 | `BYPASS_CTF{obsidian_lattice_585116ffe1087faf5185db9c00b2f23a}` |
| 32 | Winter Protocol | p. 101 | `BYPASS_CTF{winter_protocol_ab5a310c75cfd31b3c68c296e79018fb}` |

</details>

<details>
<summary><strong>Section E — Cipher case studies</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 33 | The Broken Compass | p. 109 | `BYPASS_CTF{IT_WAS_TURNING_GRILLE_CIPHER_007}` |
| 34 | Untitled plate recovery | p. 110 | `BYPASS_CTF{ashes_remember_every_footstep_through_the_snow}` |
| 35 | The Last Ration | p. 111 | `BYPASS{the_last_ration_off_western_avenue_8d168f7023313690cb5ae2066e48d87c}` |
| 36 | Palimpsest: The Jet Switch | p. 112 | `BYPASS_CTF{second_order_descent_7497eb5d25611640406119fd7a02f154}` |

</details>

<details>
<summary><strong>Section F — Web and binary security</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 37 | Build Games | p. 113 | `BYPASS_CTF{1d0r_pl4y3r_l0ck3r_1d_sw4p}` |
| 38 | Northfall Ops | p. 114 | `bypass{f1c7d2bb1aa2a930fc7bf031}` |
| 39 | Vantage Markets | p. 115 | `bypass{f5b39799929fb13f268d5c13}` |
| 40 | The Last Retry | p. 116 | `BYPASS_CTF{e2621e83763cad62ce2ae36f6c51}` |
| 41 | Obelisk | p. 117 | `BYPASS_CTF{0b3l1sk_c00k13_typ3_c0nfus10n_4bf63c49}` |
| 42 | Reliquary | p. 118 | `BYPASS_CTF{sl4b_uaf_d3r1v3d_l34ks_orw_345b817a}` |

</details>

<details>
<summary><strong>Section G — Additional forensics, audio and archives — Added</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 43 | Firefly Darkroom | p. 119 | `BYPASS_CTF{wh47_7h3_l19h7_l3f7_83h1nd}` |
| 44 | Butter+Flyyy | p. 122 | `BYPASS_CTF{YOu_GOt_FlaG}` |
| 45 | Nocturne Relay | p. 123 | `BYPASS_CTF{nocturne_relay_155faf4e66694bf62f8d6094d2c275e6}` |
| 46 | Palimpsest Index | p. 127 | `BYPASS_CTF{palimpsest_index_3728eedc6adafdd0ff6359cb547e105e}` |
| 47 | Cordyceps Census | p. 129 | `BYPASS_CTF{cordyceps_census_d2cb6be32e9057854b43abc5ade69799}` |
| 48 | Crosstalk | p. 130 | `BYPASS_CTF{dns_txid_br34dcrumb_n0_s1gn4tur3_cr0ss_4rt1f4ct}` |

</details>

<details>
<summary><strong>Section H — Additional logic and puzzle chains — Added</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 49 | Emergency Interlock | p. 131 | `BYPASS_CTF{0n3_m0r3_h34r78347}` |
| 50 | Clockwork Requiem | p. 134 | `BYPASS_CTF{clockwork_requiem_f38c7f1ac5e4b2e2c79f95b27d2120c6}` |
| 51 | Jackson's Lost Patrol | p. 137 | `BYPASS_CTF{7h3_5n0w_k3p7_0ur_53cr37}` |
| 52 | Ferrite Cathedral | p. 139 | `BYPASS_CTF{ferrite_cathedral_37dce52831380bc71f42511bdab8c12c}` |

</details>

<details>
<summary><strong>Section I — Additional cryptography — Added</strong></summary>

| # | Challenge | PDF Page | Flag |
|---:|---|---:|---|
| 53 | Forbidden Signal | p. 141 | `BYPASS_CTF{053407e2800721e405e47803e978b8a6}` |
| 54 | Half a key | p. 142 | `BYPASS_CTF{c0ppersm1th_sees_th3_h4lf_y0u_h1d}` |
| 55 | When the Network Went Dark | p. 143 | `BYPASS{the_infection_outlived_the_network_bb44fd920c4bb893a5893dbd70065310}` |
| 56 | VANTAGE | p. 144 | `BYPASS_CTF{4ff1n3_c1ph3r_f4k3_sb0x_l1n34r_br34k_129_qu3r13s}` |

</details>

---

## PDF Highlights

- **Consistent editorial design** — dark teal cover with vector radio-tower artwork, paper-cream inner pages, zebra-tinted summary tables, dark code blocks, and high-contrast flag boxes.
- **Full navigation** — 3-page Contents (`pp. 2–4`), Reading Guide & Glossary (`p. 5`), `STAGE NOTES +` / `BACK TO WRITEUP` cross-links, 3-page Flag Index (`pp. 148–150`), and collapsible PDF sidebar bookmarks.
- **Typography** — `Barlow Condensed`, `Space Grotesk`, `IBM Plex Sans`, and `DM Mono`.

---

## License

Licensed under the [MIT License](./LICENSE) — © 2026 **Team Achievers** (`PR474P.exe`, `Omk4r`).  
All writeups are shared for educational and defensive security learning purposes.
