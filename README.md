


# ye:oc koDex (v2.5.2)

**Case-Sensitive Position-First T9 & Dual-Braille Cipher**

🔗 **[Launch ye:oc koDex](https://clumpze0wl.github.io/yeioc-koDex/)**

## Overview

**ye:oc koDex** is a deterministic, zero-dependency web app that encodes and decodes text using a classic 12-key telephone keypad (T9) layout combined with Dual-Braille dot patterns and superscript key indicators.

### Key Features

- **Interactive T9 Keypad (`⌨ T9 Pad`):** Type directly using an on-screen 12-key keypad complete with shift toggle (`⇧`), space/zero key (`␣ / 0`), backspace (`⌫`), and live character/glyph counters.
- **Audio Feedback (`🔊 Tone`):** Toggle classic telephone keypad DTMF audio tones while typing.
- **Bilingual Interface (`🌐 EN / BM`):** Switch seamlessly between English and Bahasa Melayu.
- **Instant Two-Way Translation:** Flip between **Encode** and **Decode** modes with a one-click **Swap (`⇅`)** toggle.
- **Dual Output Formats:** Output your cipher in **Official (Braille)** symbols or switch to **ASCII Fallback** mode for universal text compatibility.
- **Share, Export & Branded QR Cards:** Copy results to your clipboard, export directly as a **`.txt`** file, generate shareable links, or download a **branded QR Code card** to mirror messages across devices.
- **Offline-Ready PWA (`📲 Install`):** Installable as a Progressive Web App for full offline access, complete with **Light / Dark** theme switching.

## How It Works (Quick Example)

Each character is represented by two parts:
1. **Braille Dot Pattern:** Indicates the character's press position (1st–5th) and whether it is **UPPERCASE** (left column dots) or **lowercase** (both columns).
2. **Superscript Number:** Indicates the corresponding T9 keypad button (`0`–`9`).

*Example:* **`Hi`** $\rightarrow$ **`⠆⁴⠖⁴`**  
- `H` = 2nd uppercase letter on key `4` (`⠆⁴`)  
- `i` = 3rd lowercase letter on key `4` (`⠖⁴`)

## Master Reference Key (v2.3)

| T9 Key | 1st | 2nd | 3rd | 4th | 5th |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2** | A `⠁²` \| a `⠂²` | B `⠆²` \| b `⠒²` | C `⠇²` \| c `⠖²` | — | — |
| **3** | D `⠁³` \| d `⠂³` | E `⠆³` \| e `⠒³` | F `⠇³` \| f `⠖³` | — | — |
| **4** | G `⠁⁴` \| g `⠂⁴` | H `⠆⁴` \| h `⠒⁴` | I `⠇⁴` \| i `⠖⁴` | — | — |
| **5** | J `⠁⁵` \| j `⠂⁵` | K `⠆⁵` \| k `⠒⁵` | L `⠇⁵` \| l `⠖⁵` | — | — |
| **6** | M `⠁⁶` \| m `⠂⁶` | N `⠆⁶` \| n `⠒⁶` | O `⠇⁶` \| o `⠖⁶` | — | — |
| **7** | P `⠁⁷` \| p `⠂⁷` | Q `⠆⁷` \| q `⠒⁷` | R `⠇⁷` \| r `⠖⁷` | S `⡇⁷` \| s `⠶⁷` | — |
| **8** | T `⠁⁸` \| t `⠂⁸` | U `⠆⁸` \| u `⠒⁸` | V `⠇⁸` \| v `⠖⁸` | — | — |
| **9** | W `⠁⁹` \| w `⠂⁹` | X `⠆⁹` \| x `⠒⁹` | Y `⠇⁹` \| y `⠖⁹` | Z `⡇⁹` \| z `⠶⁹` | — |
| **1** *(1–5)* | 1 `⠂¹` | 2 `⠒¹` | 3 `⠖¹` | 4 `⠶¹` | 5 `⠷¹` |
| **0** *(6–0)* | 6 `⠂⁰` | 7 `⠒⁰` | 8 `⠖⁰` | 9 `⠶⁰` | 0 `⠷⁰` |

## License

This project is open-source and available under the [MIT License](LICENSE).

---

*Created by **cLumpZe0wl** • Assisted by **Google AI** • Est. Dec 11, 2026*




















