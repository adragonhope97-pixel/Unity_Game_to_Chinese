[简体中文](README.md) | **English** | [繁體中文（中國台灣省）](README.zh-TW.md)

> Language versions / 语言版本 / 語言版本: Simplified Chinese · **English (this page)** · Traditional Chinese (Taiwan Province of China, with local usage conventions)
> Repository: https://github.com/adragonhope97-pixel/Unity_Game_Localization_Workflow

---

# Unity Game Localization Workflow (General Manual)

> A reusable methodology + toolchain + copy-paste code for turning the **English** text of **Unity engine** games into **Simplified Chinese** patches.
> This repository **contains no game itself, no game assets, no decompiled output and no translated text** — only methods and script skeletons.
>
> Scope: Unity (Mono or IL2CPP; the methods differ slightly)
> Not applicable: Unreal / Godot / native C++ engines (completely different text carriers and toolchains — build a separate pipeline)

---

## Table of Contents

1. [Compliance Prerequisites](#1-compliance-prerequisites)
2. [Capability Boundary Matrix](#2-capability-boundary-matrix)
3. [Toolchain](#3-toolchain)
4. [Stage 1 · Recon: Determine the Engine and Text Carrier](#4-stage-1--recon-determine-the-engine-and-text-carrier)
5. [Stage 2 · Locate the Text Source](#5-stage-2--locate-the-text-source)
6. [Stage 3 · Language Injection](#6-stage-3--language-injection)
7. [Stage 4 · Fonts and Glyph Coverage](#7-stage-4--fonts-and-glyph-coverage)
8. [Stage 5 · Write-back and File Rebuild](#8-stage-5--write-back-and-file-rebuild)
9. [Stage 6 · Translation Engineering](#9-stage-6--translation-engineering)
10. [Stage 7 · Packaging and One-click Delivery](#10-stage-7--packaging-and-one-click-delivery)
11. [Stage 8 · Test Matrix and Acceptance](#11-stage-8--test-matrix-and-acceptance)
12. [Common Pitfalls Quick Reference](#12-common-pitfalls-quick-reference)
13. [Directory Structure Template](#13-directory-structure-template)
14. [Compliance Statement](#14-compliance-statement)

> Note: All code blocks and commands are kept **identical** across the Simplified Chinese, English and Traditional Chinese (Taiwan Province of China) versions so that they can be copied and reproduced exactly. Only prose, tables, headings and code comments are localized.

---

## 1. Compliance Prerequisites

Before starting, confirm three things — **in this order**:

| Check | Description | If not satisfied |
|---|---|---|
| Does the game allow mods/localization? | Check the Steam Workshop policy, EULA and official mod docs | If reverse engineering is explicitly forbidden, use only official SDKs / public APIs |
| Work only on "your own copy" | A localization patch must target a game the user has already purchased locally; **never redistribute game files** | Do not package `.assets`, `.resS`, textures or audio |
| Does it involve decompiled code? | Reference code is for internal review during development only; deliverables must not contain IL decompilation output | Deliver only "patch scripts + your own translations" |

> All scripts in this document write to a single asset file and force a backup; all delivery packages contain only scripts and translation tables, no game assets.

---

## 2. Capability Boundary Matrix

First determine which category the game belongs to, then decide how far you can go:

| Dimension | Case | Difficulty | Approach |
|---|---|---|---|
| Script backend | Mono (`*_Data/Managed/*.dll`) | Low | Decompile directly to read the logic |
| | IL2CPP (`GameAssembly.dll` + `global-metadata.dat`) | Medium | Decompile with Il2CppDumper + ILSpy; same method |
| Text carrier | TextAsset (CSV/JSON/SRT etc.) | Low | Edit the text directly |
| | I2 Localization / Unity Localization assets | Medium | Must parse the serialized structure |
| | Hard-coded in script strings | High | Needs runtime hook (BepInEx + Harmony) or DLL patching |
| | Text inside textures (posters/notes/signs) | High | Redraw textures or use official multilingual textures |
| Fonts | TMP dynamic font + embedded font data | Low | Glyphs are supplied automatically at runtime |
| | TMP static atlas / no Chinese font | High | Inject a font at runtime (`TMP_FontAsset.CreateFontAsset`) or swap the atlas |

**Rule of thumb**: If it can be solved in static assets, do not go for runtime injection. A static solution can be verified offline, restored with one click, and does not depend on a BepInEx version.

---

## 3. Toolchain

| Purpose | Tool | Notes |
|---|---|---|
| Decompile .NET | `ilspycmd` (ILSpy CLI) | Requires .NET SDK; without admin rights, unzip the SDK into your user directory |
| Asset parse/write-back | `UnityPy` (Python) | Read/write serialized files such as `resources.assets` |
| MonoBehaviour structure inference | `TypeTreeGeneratorAPI` | Generate typetree from `Managed/*.dll`; serialization can also be hand-written |
| Package exe | `PyInstaller` | Single file, can embed a UAC manifest |
| Screenshot evidence | `mss` + `pygetwindow` | Automate recording of UI states |

```bash
# Install .NET SDK without admin rights (Windows)
curl -L -o dotnet-sdk.zip https://aka.ms/dotnet/8.0/dotnet-sdk-win-x64.zip
python -c "import zipfile;zipfile.ZipFile('dotnet-sdk.zip').extractall('dotnet-sdk')"

# ilspycmd version note: newer versions may require a higher SDK
dotnet-sdk/dotnet.exe tool install ilspycmd --tool-path ./tools --version 8.2.0.7535

# Python side
pip install UnityPy TypeTreeGeneratorAPI dnfile
```

---

## 4. Stage 1 · Recon: Determine the Engine and Text Carrier

### 4.1 Directory Fingerprints

| Directory/file | Engine |
|---|---|
| `*_Data/Managed/Assembly-CSharp.dll` | Unity + Mono |
| `*_Data/il2cpp_data/` + `GameAssembly.dll` | Unity + IL2CPP |
| `*.pak` / `Content/` | Unreal (not covered by this manual) |
| `*.pck` | Godot (not covered) |

### 4.2 Read Version and Assemblies

```python
import UnityPy, collections
env = UnityPy.load(r"...\globalgamemanagers")          # Unity version is in the file header
f = list(env.files.values())[0]
print("unity:", f.version)                               # e.g. 2021.3

env = UnityPy.load(r"...\resources.assets")
print(collections.Counter(o.type.name for o in env.objects).most_common(12))
```

### 4.3 Decompile Reference Code

```bash
tools/ilspycmd.exe -p -o refsrc "...\Managed\Assembly-CSharp.dll"
tools/ilspycmd.exe -p -o refsrc_tmp "...\Managed\Unity.TextMeshPro.dll"
```

Search for these keywords first — they quickly lock onto the text pipeline:

```
Localization  Language  Translate  Term  Subtitle  SRT
TextMeshPro   TMP_Text   font      LanguageChanged
```

### 4.4 Form the "Text Source" Conclusion

You must answer three questions and write them into the project notes:

1. Where is the text stored? (I2 asset / TextAsset / hard-coded / texture)
2. Who fetches it at runtime? (Which class, which method, how is the key assembled?)
3. How does language switching work? (Language name / language index / CultureInfo)

> Example: In one game, SRT files **only supply timing and sequence numbers**; the displayed text is fetched via `GetTranslation(category, filename + "_" + index)` from the localization term library. Conclusion: **the 176 SRT files do not need translation**; only the term library must be translated. That judgment cuts the workload by more than half.

---

## 5. Stage 2 · Locate the Text Source

### 5.1 Common Carriers and Identification Methods

| Carrier | Identification | Extraction |
|---|---|---|
| TextAsset | `o.type.name == "TextAsset"` | `o.read().m_Script` (UTF-8 text or bytes) |
| I2 Localization | MonoBehaviour named `I2Languages`; assembly contains `I2.Loc.*` | Hand-written serialization parser (see 5.2) |
| TMP text | MonoBehaviour's `m_Script` points to `TMPro.TextMeshProUGUI` | Read `m_text` via typetree |
| Text in textures | `Texture2D` names contain language prefixes (`T_ENG_`/`T_ZH_`) | Export PNG and redraw |
| Hard-coded | UTF-16 strings in the assembly | Needs hooking (not covered here) |

### 5.2 I2 Localization Structure (frequent hit)

The I2 language library is a `LanguageSourceAsset` ScriptableObject; field order is as follows (Unity serializes in declaration order, skipping `[NonSerialized]`):

```
LanguageSourceAsset
└ mSource : LanguageSourceData
   ├ UserAgreesToHaveItOnTheScene      bool
   ├ UserAgreesToHaveItInsideThePluginsFolder bool
   ├ GoogleLiveSyncIsUptoDate          bool
   ├ mTerms                            List<TermData>
   ├ CaseInsensitiveTerms              bool
   ├ OnMissingTranslation              enum(int)
   ├ mTerm_AppName                     string
   ├ mLanguages                        List<LanguageData>
   ├ IgnoreDeviceLanguage              bool
   ├ _AllowUnloadingLanguages          enum(int)
   ├ Google_*                          string ×4 / enum ×3 / float
   └ Assets                            List<PPtr>
```

TermData   : Term(string), TermType(int), Languages(string[]), Flags(byte[]), Languages_Touch(string[])
LanguageData: Name(string), Code(string), Flags(byte)

Unity serialization basics:

| Type | Encoding |
|---|---|
| bool | 1 byte + align to 4 |
| int / enum / float | 4 bytes |
| string | int32 length + UTF-8 bytes + align to 4 |
| array/List | int32 element count + elements |
| PPtr | int32 fileID + int64 pathID (12 bytes total) + align |
| byte[] | int32 length + bytes + align to 4 |

**Core verification**: after parsing you must satisfy `consumed == len(raw)`; then re-encode the parsed result and require it to be **byte-for-byte identical** to the original. If these two conditions fail, do not write back.

```python
class R:
    def __init__(self, b, p=0): self.b, self.p = b, p
    def i32(self):
        import struct
        v = struct.unpack_from("<i", self.b, self.p)[0]; self.p += 4; return v
    def u8(self):
        v = self.b[self.p]; self.p += 1; return v
    def string(self):
        n = self.i32(); s = self.b[self.p:self.p+n].decode("utf-8"); self.p += n
        self.p += (-self.p) % 4
        return s
    def pptr(self):
        import struct
        f = self.i32(); pid = struct.unpack_from("<q", self.b, self.p)[0]; self.p += 8
        self.p += (-self.p) % 4
        return (f, pid)
    def align(self):
        self.p += (-self.p) % 4
```

> On the writer side, assemble bytes in the same order; implement `string()` in reverse. Do business changes only after the round-trip passes.

---

## 6. Stage 3 · Language Injection

Two strategies — choose by desired experience:

| Strategy | Pros | Cons |
|---|---|---|
| **A. Add a new language entry** (recommended) | Selectable in the official language menu; can switch back to English; Asian-language special-casing takes effect | Must handle the language index; one more menu item |
| B. Overwrite the English column | Smallest change; Chinese by default | The menu still says "English"; Asian special-casing does not apply |

### 6.1 Index Traps (the easiest place to trip)

Many games use "the language's position in the list" to pick **localized textures or fonts**:

```csharp
int idx = GameLocalization.GetCurrentLanguageIndex();      // index in the game menu
Texture tex = new Texture[13][idx];                        // 0 EN, 1 FR, ... 8 KO, 9 ZH, ...
```

- `GetAllLanguages(SkipDisabled = true)` **filters out disabled languages** (such as I2's `Comments` pseudo-language), so the "asset-internal index" ≠ the "game-menu index".
- When adding a language, work out both indices first, then align the texture/font slots; if necessary put the target language into the expected slot (e.g. put the Chinese texture in slot 9, or temporarily occupy a filtered slot).

```python
langs = [l["Name"] for l in src["Languages"]]
internal_idx = langs.index("Chinese")                       # index in the term arrays
runtime_idx  = [x for x in langs if x != "Comments"].index("Chinese")  # menu index
```

### 6.2 Append a Language (structure change)

```python
src["Languages"].append({"Name": "Chinese", "Code": "zh-CN", "Flags": 0})
n = len(src["Languages"])
for t in src["Terms"]:
    t["Languages"] += [""] * (n - len(t["Languages"]))
    t["Flags"]     += [0] * (n - len(t["Flags"]))
```

### 6.3 Replace Text Only (no structure change)

Suitable for the "overwrite the English column" strategy: only change the string content of `Languages[0]`; array lengths stay the same, so risk is lowest.

---

## 7. Stage 4 · Fonts and Glyph Coverage

There are three routes for displaying Chinese with TMP, ordered by feasibility:

| Option | Condition | Approach |
|---|---|---|
| Reuse the game's built-in Chinese font | Assets contain a `TMP_FontAsset` named like `*SC*` / `*CN*` | Set it as the global fallback |
| Dynamic font supplies glyphs | Font asset `m_AtlasPopulationMode == 1`, source font data embedded, atlas `m_IsReadable` | Ready to use directly |
| Inject a font at runtime | None of the above | BepInEx + `TMP_FontAsset.CreateFontAsset(font)`, then add to fallback |

### 7.1 Global Fallback (the easiest hookup)

TMP's lookup chain: `TMP_Text.font.fallbackFontAssetTable` → `TMP_Settings.fallbackFontAssets`.
Change the latter in one place and it applies to all text.

```python
# This field is a List<PPtr>; when its length is 0, just insert 12 bytes + count at the array head
# After locating the offset of m_fallbackFontAssets:
head = raw[: off]                       # fields before this stay untouched
tail = raw[off + 4 + 12*old_count:]     # fields after the array stay untouched
new  = head + struct.pack("<i", 1) + struct.pack("<i", file_id) + struct.pack("<q", path_id) + tail
obj.set_raw_data(new)
```

After writing, verify three assertions: `count == 1`, `entry == (file_id, path_id)`, and `head/tail` match the original bytes.

### 7.2 Glyph Coverage Check (decides whether words must be changed)

```python
charset = {c["m_Unicode"] for c in font_asset["m_CharacterTable"]}   # already baked glyphs
used    = {ord(ch) for s in translations.values() for ch in s if ch > 32}
missing = sorted(used - charset)
print(len(missing), "".join(map(chr, missing)))
```

- `missing` is empty → the static atlas is sufficient; safe.
- Non-empty but the font is in **dynamic mode** → glyphs are supplied on demand at runtime (watch atlas capacity: 1024² @90pt holds about 100+ characters).
- Non-empty and the font is **static** → either reword to avoid missing glyphs, or inject a font.

---

## 8. Stage 5 · Write-back and File Rebuild

### 8.1 The Inevitable Pitfall: UnityPy Rebuilds Drop Data

As soon as a file is marked "modified", UnityPy rebuilds the entire serialized file; **any object not previously read, whose `data is None`, is written with empty data** — the typical symptom is the file shrinking from 3.9 MB to 85 KB and the game crashing immediately.

```python
for o in serialized_file.objects.values():
    if o.data is None:
        o.data = o.get_raw_data()      # force-cache the raw bytes
env.save(out_path=str(data_dir))        # note out_path; by default it writes to ./output
```

After the fix, verify again:
- Object count is unchanged from before the edit;
- The byte sizes of the largest objects are unchanged;
- The object you edited parses again (`consumed == total`).

### 8.2 Prefer Fixed-Length Patching

PPtr is fixed at 12 bytes. If you only want to change a "reference target" (e.g. swap a texture slot), **overwrite the 12 bytes in place**; this triggers no structural rebuild and has the lowest risk:

```python
struct.pack_into("<iq", raw, slot_offset, file_id, path_id)
```

### 8.3 Idempotency

Tools must be re-runnable: if the language already exists, update it instead of appending again; if the target is already in the fallback table, skip it; create the backup only the first time (so a localized file is never mistaken for the original backup).

---

## 9. Stage 6 · Translation Engineering

### 9.1 Deduplicate First, Then Translate

The same dialogue line often appears many times in the term library (reused by branches/scenes). Deduplicating by "English source text" before translating can cut 30–50% of the workload:

```python
uniq, seen = [], set()
for t in terms:
    en = t["Languages"][0]
    if en.strip() and en not in seen:
        seen.add(en); uniq.append(en)
```

When translating, align by **array index** (`index → translation`) rather than using the English string as a key; this avoids key mismatches caused by curly quotes `’` or non-breaking spaces `\xa0`.

### 9.2 Three Mandatory Checks (run automatically)

```python
# 1) Placeholders/rich-text tags must be preserved
for tag in ("{0}", "<f>", "<h>", "</h>", "[i2nt]"):
    if tag in en and tag not in zh: report("tag", key)

# 2) Newline count may only increase, never decrease (more = safe; fewer may squeeze lines together)
if zh.count("\n") > en.count("\n"): report("newline", key)

# 3) Speaker prefix must be preserved (otherwise subtitles do not show who is speaking)
if re.match(r"^[^:\n]{1,30}:", en) and "：" not in zh: report("speaker", key)
```

### 9.3 Glossary

Unify character names and proper nouns; build the table before translating, otherwise the same character ends up with two or three spellings:

```
Character / proper noun → fixed translation
Company / place name → transliteration first
Crew credits names → keep original (falls back to English when missing)
Onomatopoeia / garbled text (??????????) → keep or transliterate
```

---

## 10. Stage 7 · Packaging and One-click Delivery

### 10.1 Interaction Form

- **Console interactive** (recommended): zero GUI dependency, runs on any machine, shows progress in the window, pauses at the end.
- GUI (tkinter/PySide): prettier, but **do not assume the target machine's Python includes tkinter** — a build environment without tkinter crashes at startup with `ModuleNotFoundError`.

### 10.2 PyInstaller Arguments

```bat
python -m PyInstaller --onefile --console --uac-admin ^
  --name "XXX汉化器" ^
  --collect-all UnityPy ^
  --add-data "<abs>\app\data;data" ^
  patcher.py
```

- `--collect-all UnityPy`: without it, `UnityPyBoost.pyd` is missing; the symptom is "target asset not found" with no exception details.
- `--uac-admin`: required when the game is under `Program Files`.
- Use **absolute paths**; `--specpath` changes the base for resolving relative data paths.

### 10.3 Three Self-checks

1. The backup exists and is the **original** file (record an md5 baseline);
2. After patching, the target object can be re-parsed and passes assertions;
3. After restore, the file md5 matches the baseline.

### 10.4 Delivery Package Contents

```
XXX汉化补丁_v1.0/
├── XXX汉化器.exe        # single file with embedded translation table
├── 一键汉化.bat          # elevate + run exe, pause at the end
├── 一键还原.bat          # roll back from .bak and restore the language preference
├── README.txt           # scope / usage / restore / notes
├── 使用教程.txt          # step-by-step tutorial
└── 测试清单.txt          # on-device acceptance checklist
```

> Delivery packages **must not** contain `.assets`, `.resS`, textures, audio or decompiled code — only scripts and your own translations.

---

## 11. Stage 8 · Test Matrix and Acceptance

A static patch never "just works at runtime" — you must capture evidence on a real run.

| Group | What to verify | What failure means |
|---|---|---|
| A Fonts/UI | Menus, options, language list, any tofu boxes | Insufficient glyph coverage or atlas not writable |
| B Dialogue subtitles | Speaker prefix, line breaks, timing | Term key and timeline mapping misaligned |
| C Branch lines | Fail/success/hidden lines | Missing translations (untranslated falls back to English, acceptable) |
| D Texture text | Notes/posters/signs | Texture slot index calculated wrongly |
| E Special systems | Typing puzzles, input boxes, auto-wrap | Asian-language special-case not triggered (wrong language name) |
| F Restore | Restored game launches normally, md5 matches | Backup overwritten or wrong restore target |

Evidence capture: launch windowed + screenshot (`mss` + `pygetwindow`); check `Player.log` for logs.

---

## 12. Common Pitfalls Quick Reference

| Symptom | Root cause | Fix |
|---|---|---|
| File shrinks from 3.9 MB to 85 KB | UnityPy rebuild drops uncached objects | Cache all `o.data` before writing back |
| Game launches but is all English | Language not in effect / index out of range fallback | Check language name, `PlayerPrefs` index, `GetAllLanguages` filtering |
| Tofu boxes in menus | Font atlas lacks those glyphs | Dynamic font or reword to avoid |
| Chinese textures not applied | Texture slots are indexed by language **index**; index wrong | Align runtime index, or rewrite the slot PPtr |
| Typing puzzle still asks for English | Language name is not `Chinese`; Asian special-case missed | The language must be named with the exact string the code checks |
| Packaged exe reports `No module named 'tkinter'` | Build environment lacks tkinter | Switch to console build, or use another GUI framework |
| Packaged exe cannot find assets | `UnityPyBoost.pyd` missing | Add `--collect-all UnityPy` |
| Localization reverted by Steam | "Verify integrity of game files" restores original files | Re-run the patch; note it in README |
| Backup captures a localized file as original | `.bak` overwritten on a repeated run | Create backup only if it does not exist |

---

## 13. Directory Structure Template

```
project/
├── app/                    # packagable tool source
│   ├── patcher.py          # entry: console menu + CLI
│   ├── core.py             # path detection / backup / patching / restore
│   ├── patchlib.py         # read/write implementations per seam (language / texture slot / font)
│   ├── serde_*.py          # hand-written serialization readers/writers
│   └── data/translations.json
├── tools/                  # development-time scripts (parse, stats, verify)
├── refsrc/                 # decompiled reference code (.gitignore; never commit)
├── trans/                  # categorized translations (may be committed)
├── backup/                 # original file md5 baseline
├── docs/
│   ├── 工作流.md            # this document
│   ├── 接缝清单.md          # regress item by item after each game update
│   └── 测试清单.md
└── dist/                   # delivery packages (upload to Releases on release; do not commit)
```

`.gitignore` should contain at least:

```
refsrc/
backup/
dist/
*.assets
*.resS
*.resource
build/
__pycache__/
```

---

## 14. Compliance Statement

- This project **contains no** game binaries, game assets, audio, textures, font files or decompiled code.
- The patch rewrites only one resource file of the user's locally purchased game, always creates a backup, and provides one-click restore.
- Translations are original to this project and do not copy official localized text (if the game already ships Chinese, use the official language option).
- Users must confirm that the target game's terms of service permit such modifications; any consequences of use are borne by the user.
- If a rights holder raises an objection, the relevant content will be removed.

---

## Appendix: Minimal Reproducible Checklist

- [ ] Confirm the game is Unity-based and its terms allow modification
- [ ] Decompile the main assembly and confirm the text pipeline (who fetches text, how keys are built, how language switches)
- [ ] Inventory assets with UnityPy and locate the text carrier
- [ ] Hand-write the serialization parser: `consumed == total` and byte-identical round-trip
- [ ] Decide the injection strategy (add language / overwrite English) and work out both internal and runtime indices
- [ ] Handle fonts (fallback / dynamic glyphs / coverage check)
- [ ] Cache all object data before write-back; re-parse and assert after saving
- [ ] Deduplicate → translate → run the three automatic checks
- [ ] Build the exe (`--collect-all UnityPy` + `--uac-admin`)
- [ ] Run groups A–F on a real machine; keep screenshots and logs
- [ ] Restore verification: md5 matches the baseline
