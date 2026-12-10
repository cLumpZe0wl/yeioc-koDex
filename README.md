
# ye:oc koDex — Official Specification (v2.0)

**Creator:** cLumpZe0wl  
**Note:** Assisted by Google AI  
**Date Established:** December 11, 2026  
**Format Type:** Case-Sensitive Position-First T9 Multi-Tap & Dual-Braille Cipher  

---

## 1. Overview
The **ye:oc koDex** is a deterministic, **case-sensitive** text-encoding system based on the classic 12-key telephone keypad (T9 layout). Every letter and every digit is represented as a uniform **two-character pair** consisting of a **Unicode Braille position cell** followed immediately by a **superscript keypad digit (`⁰–⁹`)**.

To preserve exact capitalization without adding extra prefix characters, **ye:oc koDex** assigns two distinct Braille visual profiles:
* **Uppercase (`A–Z`):** Tall vertical-column Braille cells (`⠁`, `⠆`, `⠇`, `⡇`)
* **Lowercase (`a–z`):** Compact side-by-side Braille cells (`⠂`, `⠒`, `⠖`, `⠶`)
* **Numbers (`0–9`):** Compact side-by-side Braille cells (`⠂`, `⠒`, `⠖`, `⠶`, `⠷`) paired with unused keypad keys `¹` and `⁰`

---

## 2. Core Encoding Rules

### Rule 1: Case-Sensitive Letter Pair Structure (`[BrailleCell][²–⁹]`)
* **Uppercase Letters (`A–Z`) — Tall Vertical Column:**
  * `⠁` (1 top dot — `U+2801`) = 1st uppercase letter
  * `⠆` (2 vertical dots — `U+2806`) = 2nd uppercase letter
  * `⠇` (3 vertical dots — `U+2807`) = 3rd uppercase letter
  * `⡇` (4 vertical dots — `U+280F`) = 4th uppercase letter (keys `⁷` and `⁹` only)
* **Lowercase Letters (`a–z`) — Compact Side-by-Side:**
  * `⠂` (1 centered dot — `U+2802`) = 1st lowercase letter
  * `⠒` (2 horizontal dots — `U+2812`) = 2nd lowercase letter
  * `⠖` (3 triangle dots — `U+2816`) = 3rd lowercase letter
  * `⠶` (4 square dots — `U+2836`) = 4th lowercase letter (keys `⁷` and `⁹` only)
* **Second Character (Keypad Number):** Indicates the standard T9 telephone key (`²` through `⁹`) containing that letter, written as a superscript on the upper right.

### Rule 2: Number Pair Structure (`[BrailleCell][¹/⁰]`)
* Numerical digits (`0–9`) are encoded onto the unused **`¹` and `⁰` keys** using compact 1-to-5 dot Braille cells (`⠂`, `⠒`, `⠖`, `⠶`, `⠷`):
  * **Key `¹` (`1` through `5`):** `1` = `⠂¹`, `2` = `⠒¹`, `3` = `⠖¹`, `4` = `⠶¹`, `5` = `⠷¹`
  * **Key `⁰` (`6` through `0`):** `6` = `⠂⁰`, `7` = `⠒⁰`, `8` = `⠖⁰`, `9` = `⠶⁰`, `0` = `⠷⁰`

### Rule 3: Official Display vs. Plain-Text Fallback
* **Official Display Format (Dual-Braille + Superscripts):** Uses Unicode Braille cells paired with superscript digits (`⁰–⁹`) for full case-sensitive encoding (e.g., `Ye:oc koDex` → `⠇⁹⠒³:⠖⁶⠖² ⠒⁵⠖⁶⠁³⠒³⠒⁹`).
* **Plain-Text Fallback Format (ASCII):** When typing manually on a standard keyboard without a converter tool, **uppercase letters (`A–D`)** represent uppercase T9 taps, **lowercase letters (`a–d`)** represent lowercase T9 taps, and **lowercase (`a–e`) with `1`/`0`** represent digits (e.g., `C9b3:c6c2 b5c6A3b3b9`).

### Rule 4: Word Grouping, Spaces & Punctuation
* Character pairs within a single word or multi-digit number are joined together continuously without spaces or delimiters.
* Standard spaces and punctuation marks (`.`, `,`, `!`, `?`, `'`, `-`, `:`, `/`, `%`) remain unencoded in their original positions.
* **Example:** `cLumpZe0wl` → **`⠖²⠇⁵⠆⁸⠂⁶⠂⁷⡇⁹⠒³⠷⁰⠂⁹⠖⁵`** *(Fallback: `c2C5b8a6a7D9b3e0a9c5`)*
* **Example:** `EST. 2026` → **`⠆³⡇⁷⠁⁸. ⠒¹⠷⁰⠒¹⠂⁰`** *(Fallback: `B3D7A8. b1e0b1a0`)*

---

## 3. Master Encoding Reference Tables

### Table A: Uppercase Letters (`A–Z` — Tall Vertical)

| T9 Key | 1st (`⠁` / `A`) | 2nd (`⠆` / `B`) | 3rd (`⠇` / `C`) | 4th (`⡇` / `D`) |
| :--- | :--- | :--- | :--- | :--- |
| **2** | **A** = `⠁²` (`A2`) | **B** = `⠆²` (`B2`) | **C** = `⠇²` (`C2`) | — |
| **3** | **D** = `⠁³` (`A3`) | **E** = `⠆³` (`B3`) | **F** = `⠇³` (`C3`) | — |
| **4** | **G** = `⠁⁴` (`A4`) | **H** = `⠆⁴` (`B4`) | **I** = `⠇⁴` (`C4`) | — |
| **5** | **J** = `⠁⁵` (`A5`) | **K** = `⠆⁵` (`B5`) | **L** = `⠇⁵` (`C5`) | — |
| **6** | **M** = `⠁⁶` (`A6`) | **N** = `⠆⁶` (`B6`) | **O** = `⠇⁶` (`C6`) | — |
| **7** | **P** = `⠁⁷` (`A7`) | **Q** = `⠆⁷` (`B7`) | **R** = `⠇⁷` (`C7`) | **S** = `⡇⁷` (`D7`) |
| **8** | **T** = `⠁⁸` (`A8`) | **U** = `⠆⁸` (`B8`) | **V** = `⠇⁸` (`C8`) | — |
| **9** | **W** = `⠁⁹` (`A9`) | **X** = `⠆⁹` (`B9`) | **Y** = `⠇⁹` (`C9`) | **Z** = `⡇⁹` (`D9`) |

### Table B: Lowercase Letters (`a–z` — Compact Side-by-Side)

| T9 Key | 1st (`⠂` / `a`) | 2nd (`⠒` / `b`) | 3rd (`⠖` / `c`) | 4th (`⠶` / `d`) |
| :--- | :--- | :--- | :--- | :--- |
| **2** | **a** = `⠂²` (`a2`) | **b** = `⠒²` (`b2`) | **c** = `⠖²` (`c2`) | — |
| **3** | **d** = `⠂³` (`a3`) | **e** = `⠒³` (`b3`) | **f** = `⠖³` (`c3`) | — |
| **4** | **g** = `⠂⁴` (`a4`) | **h** = `⠒⁴` (`b4`) | **i** = `⠖⁴` (`c4`) | — |
| **5** | **j** = `⠂⁵` (`a5`) | **k** = `⠒⁵` (`b5`) | **l** = `⠖⁵` (`c5`) | — |
| **6** | **m** = `⠂⁶` (`a6`) | **n** = `⠒⁶` (`b6`) | **o** = `⠖⁶` (`c6`) | — |
| **7** | **p** = `⠂⁷` (`a7`) | **q** = `⠒⁷` (`b7`) | **r** = `⠖⁷` (`c7`) | **s** = `⠶⁷` (`d7`) |
| **8** | **t** = `⠂⁸` (`a8`) | **u** = `⠒⁸` (`b8`) | **v** = `⠖⁸` (`c8`) | — |
| **9** | **w** = `⠂⁹` (`a9`) | **x** = `⠒⁹` (`b9`) | **y** = `⠖⁹` (`c9`) | **z** = `⠶⁹` (`d9`) |

### Table C: Numerical Digits (`0–9` — Compact Side-by-Side)

| Key | 1st (`⠂` / `a`) | 2nd (`⠒` / `b`) | 3rd (`⠖` / `c`) | 4th (`⠶` / `d`) | 5th (`⠷` / `e`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **1** = `⠂¹` (`a1`) | **2** = `⠒¹` (`b1`) | **3** = `⠖¹` (`c1`) | **4** = `⠶¹` (`d1`) | **5** = `⠷¹` (`e1`) |
| **0** | **6** = `⠂⁰` (`a0`) | **7** = `⠒⁰` (`b0`) | **8** = `⠖⁰` (`c0`) | **9** = `⠶⁰` (`d0`) | **0** = `⠷⁰` (`e0`) |

---

## 4. Decoding Algorithm
1. Split the encoded text by spaces and punctuation.
2. Divide each continuous koDex string into consecutive **2-character chunks** (e.g., `⠇⁹⠒³:⠖⁶⠖²` → `⠇⁹`, `⠒³`, `:`, `⠖⁶`, `⠖²`).
3. For each chunk, inspect the **second character** (`⁰–⁹` or `0–9`):
   * **If `²–⁹` (`2–9`) with a Tall Vertical Braille cell (`⠁`, `⠆`, `⠇`, `⡇`) or uppercase ASCII (`A–D`):** Decode as an **UPPERCASE letter** from **Table A**.
   * **If `²–⁹` (`2–9`) with a Compact Side-by-Side Braille cell (`⠂`, `⠒`, `⠖`, `⠶`) or lowercase ASCII (`a–d`):** Decode as a **lowercase letter** from **Table B**.
   * **If `¹` or `⁰` (`1` or `0`):** Decode as a **numerical digit (`0–9`)** from **Table C**.
4. Leave punctuation marks and spaces unchanged.

---

## 5. Authorship & License
Original specification (v2.0) authored by **cLumpZe0wl** (Assisted by **Google AI**) on **December 11, 2026**. Free to use for personal, educational, and puzzle-making purposes with attribution to the creator.
