# ABT-LXX-SC v1.1 — Lexical & Tag-Alignment Audit Report

**Languages:** English ([this file](LEXICAL_AUDIT_v1.1.md)) · [简体中文 (LEXICAL_AUDIT_v1.1-SC.md)](LEXICAL_AUDIT_v1.1-SC.md)

**Release:** `v1.1` (`2026-12-26`)  
**Scope:** Full-corpus lexical and word-tag audit of **ABT-LXX-SC** (`ABT-LXX-SC.bible`, `ABT-LXX-SC-a.bible`) and its underlying Greek morphology table (`morphologyLXX.sqlite`, 623,693 word rows across 54 Septuagint books + 6 alternate texts), cross-checked directly against **BDAG** and **LSJ** lexicons and adapted from [ABT-LXX-TC](https://github.com/accordbible/ABT-LXX-TC) via OpenCC (`t2s`) and harmonized with the sibling English edition ([ABT-LXX](https://github.com/accordbible/ABT-LXX) v1.1).

---

## 1. Executive Summary

An independent automated lexicon audit scanned all **623,693** Greek-to-Simplified-Chinese word mappings in `morphologyLXX.sqlite` (`TranslationChinese` / `InterlinearChinese`) against **BDAG** (Bauer–Danker–Arndt–Gingrich) and **LSJ** (Liddell–Scott–Jones). Out of the entire 623,693-word Septuagint corpus, only **7** rows (**0.001%**) were flagged — and **all 7 proved to be genuine improvements**:

| Group | Cases | Type of Fix | Plain Text Changed? | Action Taken in v1.1 |
|---|---:|---|---|---|
| **Group SC-1** | 3 | Pure `<en id="wl…">` word-tag boundary alignment (`Exod 2:16`, `Exod 3:6`, `Exod 22:15`) | No (`0` character diffs) | **3/3 applied** in `ABT-LXX-SC.bible` & `morphologyLXX.sqlite` |
| **Group SC-2** | 4 | Genuine LXX Greek lexical fixes (`Gen 8:11`, `Job 20:26`, `Prov 21:18`, `3 Macc 5:17`) | Yes (`4` verses) | **4/4 applied** & synchronized with `ABT-LXX v1.1` |
| **Total** | **7** | **7 verses** updated in `ABT-LXX-SC.bible`; **0** changes needed in `ABT-LXX-SC-a.bible` | `4` plain-text, `3` tag-only | **100% applied & verified** (`19,162` notes preserved) |

---

## 2. Audit Methodology & Verification Gates

1. **Direct Lexicon Verification:** Every flagged word was checked directly against BDAG and LSJ entries, verifying exact Septuagint citations (`BDAG4041` / `LSJ65013` on Gen 8:11; `LSJ4052` on LXX Job 20:26; `BDAG5964` / `LSJ99617` on Prov 21:18; `BDAG1666` / `LSJ26994` on 3 Macc 5:17).
2. **Septuagint-First Fidelity:** Two cases (`Gen 8:11`, `Job 20:26`) eliminated subtle Hebrew Masoretic Text (MT) bleed so the translation reflects Rahlfs' Greek directly; one case (`Prov 21:18`) corrected a later-NT lexical sense (`渣滓`, 1 Cor 4:13) back to the LXX sense (`赎价`, Heb. `כֹּפֶר`); and one case (`3 Macc 5:17`) corrected active-for-passive participial voice.
3. **Cross-Language Harmonization:** All 4 Group SC-2 lexical updates were applied simultaneously in both **ABT-LXX-SC v1.1** and **ABT-LXX v1.1**.
4. **Database & Study-Note Preservation:** All 7 updates were patched across `Verses`, `VersesPlain`, and `Bible` (chapter HTML) tables in `ABT-LXX-SC.bible` while preserving all **19,162** study notes and every inline `<sup><ref onclick='bn(...)'>` anchor. Verified with `PRAGMA integrity_check = ok`.

---

## 3. Case-by-Case Review & Final Changes

### Group SC-1 — Pure Word-Tag Alignment Fixes (3 Cases · 0 Plain-Text Changes)

#### 1. Exodus 2:16 (`WordID 33318` · `δεξαμενὰς` / `δεξαμενή`, `N.APF`)
- **Lexicon Evidence:** **LSJ29820** *receptacle for water, tank, cistern* (`水槽`). The Chinese disposal marker `把` belongs to the governing verb `ἔπλησαν` (`wl33316`, `把…装满`), not the noun `δεξαμενὰς`.
- **Plain Text (unchanged):** `…她们前来打水，直到把水槽装满，好给她们父亲叶特罗的羊群喝水。`
- **v1.0 tags:** `<en id="wl33318">把水槽</en><en id="wl33316">装满</en>`
- **v1.1 tags:** `<en id="wl33316">把</en><en id="wl33318">水槽</en><en id="wl33316">装满</en>` *(inline `G1` note anchor preserved on `wl33318`)*

#### 2. Exodus 3:6 (`WordID 33635` · `κατεμβλέψαι` / `κατεμβλέπω`, `V.AAN`)
- **Lexicon Evidence:** **LSJ67476** explicitly cites `LXX Ex 3:6` *look intently at* (`直视`) — a positive aorist infinitive. The negation `不敢` belongs to the governing verb `εὐλαβεῖτο` (`wl33633`, *was afraid/reverent to*).
- **Plain Text (unchanged):** `…摩西把脸转开，因为他心存敬畏，不敢直视神面前。`
- **v1.0 tags:** `<en id="wl33633">他心存敬畏</en>，<en id="wl33635">不敢直视</en>`
- **v1.1 tags:** `<en id="wl33633">他心存敬畏，不敢</en><en id="wl33635">直视</en>` *(inline `G1` note anchor preserved on `wl33635`)*

#### 3. Exodus 22:15 (`WordID 45876` · `φερνιεῖ` / `φερνίζω`, `V.FAI3S`)
- **Lexicon Evidence:** **LSJ133947** explicitly cites `LXX Ex 22:16` *portion, endow with a bride-price*. Reconciles the cognate pair `φερνῇ φερνιεῖ` (`wl45875` noun `聘金` + `wl45876` verb `他必须付出`) so `付出` is owned by the verb rather than the noun, and `娶` is no longer misaligned onto `φερνιεῖ`.
- **Plain Text (unchanged):** `如果有人诱骗尚未许配人的处女，并与她同寝，他必须付出聘金娶她作自己的妻子。`
- **v1.0 tags:** `<en id="wl45876">他必须</en><en id="wl45875">付出聘金</en><en id="wl45876">娶</en>`
- **v1.1 tags:** `<en id="wl45876">他必须付出</en><en id="wl45875">聘金</en>娶` *(inline `C1` note anchor preserved on `wl45876`)*

---

### Group SC-2 — Genuine LXX Greek Lexical Translation Fixes (4 Cases)

#### 4. Genesis 8:11 (`WordID 4126` · `κάρφος`, `N.ASN`)
- **Lexicon Evidence:** **BDAG4041** (explicitly cites Gen 8:11) & **LSJ65013** *dry stalk, twig, sprig, chip*. `κάρφος` is a noun (*sprig/twig*), not a participle/adjective (`折下来的`, which reflected Hebrew MT `טָרָף`).
- **v1.0:** `到了傍晚，鸽子回到他那里，它嘴里叼著折下来的橄榄叶。挪亚就知道水从地上消退了。`
- **v1.1:** `到了傍晚，鸽子回到他那里，它嘴里叼著橄榄叶小枝。挪亚就知道水从地上消退了。`
- **Cross-Edition (`ABT-LXX v1.1`):** `a torn olive leaf` → `an olive leaf sprig`.

#### 5. Job 20:26 (`WordID 445816` · `ἄκαυστον` / `ἄκαυστος`, `A.NSN`)
- **Lexicon Evidence:** **LSJ4052** explicitly cites `πῦρ ἄκαυστον` in `LXX Job 20:26` as *unquenchable* (variant for `ἄσβεστος`). Removes Hebrew MT bleed (`לֹא־נֻפָּח`, *"unblown / unlit"*).
- **v1.0:** `愿一切黑暗都等候他；无人点燃的火必吞噬他，愿闯入者摧残他的家室。`
- **v1.1:** `愿一切黑暗都等候他；无法扑灭的火必吞噬他，愿闯入者摧残他的家室。`
- **Cross-Edition (`ABT-LXX v1.1`):** `An unlit fire` → `An unquenchable fire`.

#### 6. Proverbs 21:18 (`WordID 428835` · `περικάθαρμα`, `N.NSN`)
- **Lexicon Evidence:** **BDAG5964** and **LSJ99617** both explicitly cite `Prov 21:18` as *propitiatory offering, expiation, ransom* (rendering Heb. `כֹּפֶר`), distinct from the later NT sense in 1 Cor 4:13 (*offscouring, refuse*, `渣滓`).
- **v1.0:** `而不法者是义人的渣滓。`
- **v1.1:** `而不法者是义人的赎价。`
- **Cross-Edition (`ABT-LXX v1.1`):** `is a castoff` → `is a ransom`.

#### 7. 3 Maccabees 5:17 (`WordID 372529` · `γεραιρομένους` / `γεραίρω`, `V.PMPAPM`)
- **Lexicon Evidence:** **BDAG1666** (explicitly cites `3 Macc 5:17`) & **LSJ26994** *offer material exhibition of esteem, honor, reward with a gift*. As a present passive participle modifying the guests (`δόντας`), the guests are *being honored* at the banquet rather than actively *honoring* the banquet.
- **v1.0:** `这事照办之后，他劝勉众人将自己投入宴席，长久地尊崇眼前的宴饮，把它当作献给欢庆的一份时光。`
- **v1.1:** `这事照办之后，他劝勉众人将自己投入宴席，在眼前的宴饮中长久地受到礼遇，把它当作献给欢庆的一份时光。`
- **Cross-Edition (`ABT-LXX v1.1`):** `enjoying the present banquet to the full` → `being honored at the present banquet`.

---

## 4. Verification Summary

| File | Verses Updated | Plain-Text Diffs | Tag-Only Diffs | Notes Preserved | SQLite Integrity |
|---|---:|---:|---:|---:|---|
| `ABT-LXX-SC.bible` | 7 | 4 | 3 (`Exod 2:16, 3:6, 22:15`) | 19,162 | `ok` |
| `ABT-LXX-SC-a.bible` | 0 *(unchanged)* | 0 | 0 | 328 | `ok` |
