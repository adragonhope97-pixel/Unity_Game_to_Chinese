[简体中文](README.md) | [English](README.en.md) | **繁體中文（中國台灣省）**

> 語言版本 / Languages / 语言版本：简体中文 · English · **繁體中文（中國台灣省，臺式用語）**
> 儲存庫：https://github.com/adragonhope97-pixel/Unity_Game_Localization_Workflow

---

# Unity 遊戲漢化工作流程（通用手冊）

> 一套可重複使用的方法論 + 工具鏈 + 可貼上的程式碼，用於把 **Unity 引擎**遊戲的英文文字做成簡體中文修補檔。
> 本儲存庫**不包含任何遊戲本體、遊戲資源、反編譯產物或譯文**，僅包含方法與腳本骨架。
>
> 適用範圍：Unity（Mono 或 IL2CPP 均可，方法略有差異）
> 不適用：Unreal / Godot / 原生 C++ 引擎（文字載體與工具鏈完全不同，請另建流程）

---

## 目錄

1. [合規前提](#1-合規前提)
2. [能力邊界矩陣](#2-能力邊界矩陣)
3. [工具鏈](#3-工具鏈)
4. [階段一 · 偵察：判定引擎與文字載體](#4-階段一--偵察判定引擎與文字載體)
5. [階段二 · 定位文字來源](#5-階段二--定位文字來源)
6. [階段三 · 語言注入](#6-階段三--語言注入)
7. [階段四 · 字型與字形覆蓋](#7-階段四--字型與字形覆蓋)
8. [階段五 · 寫回與檔案重建](#8-階段五--寫回與檔案重建)
9. [階段六 · 翻譯工程](#9-階段六--翻譯工程)
10. [階段七 · 封裝與一鍵交付](#10-階段七--封裝與一鍵交付)
11. [階段八 · 測試矩陣與驗收](#11-階段八--測試矩陣與驗收)
12. [常見問題速查](#12-常見問題速查)
13. [目錄結構範本](#13-目錄結構範本)
14. [合規聲明](#14-合規聲明)

> 說明：所有程式碼區塊與命令在簡體中文、English、繁體中文（中國台灣省）三個版本中保持一致，僅內文、表格、標題與程式碼註解做在地化，方便直接複製重現。

---

## 1. 合規前提

在動手之前先確認三件事，順序不能顛倒：

| 檢查項 | 說明 | 不滿足時 |
|---|---|---|
| 遊戲是否允許模組／漢化 | 查 Steam 工作坊政策、EULA、官方 Mod 文件 | 明確禁止逆向的，只用官方 SDK／公開 API |
| 是否只做「自己的拷貝」 | 漢化修補檔應作用於使用者本機已購買的遊戲，**不隨套件散布遊戲檔案** | 不要封裝 `.assets`、`.resS`、貼圖、音訊 |
| 是否含反編譯程式碼 | 參考程式碼僅開發期內部查閱，交付物裡不得含 IL 反編譯結果 | 只交付「修補腳本 + 你自己的譯文」 |

> 本文所有腳本只寫入一個資源檔案，並強制產生備份；所有交付套件只含腳本與譯文表，不含任何遊戲資產。

---

## 2. 能力邊界矩陣

先判斷遊戲屬於哪一類，再決定能做到什麼程度：

| 維度 | 情況 | 處理難度 | 做法 |
|---|---|---|---|
| 腳本後端 | Mono（`*_Data/Managed/*.dll`） | 低 | 可直接反編譯讀邏輯 |
| | IL2CPP（`GameAssembly.dll` + `global-metadata.dat`） | 中 | 反編譯用 Il2CppDumper + ILSpy，方法同理 |
| 文字載體 | TextAsset（CSV/JSON/SRT 等） | 低 | 直接改文字 |
| | I2 Localization / Unity Localization 資產 | 中 | 需解析序列化結構 |
| | 硬編碼在腳本字串裡 | 高 | 需執行階段 Hook（BepInEx + Harmony）或改 dll |
| | 貼圖裡的文字（海報／便條紙／招牌） | 高 | 需重繪貼圖或使用官方多語言貼圖 |
| 字型 | TMP 動態字型 + 字型資料內嵌 | 低 | 執行階段自動補字形 |
| | TMP 靜態圖集 / 無中文字型 | 高 | 需注入字型（執行階段 `TMP_FontAsset.CreateFontAsset`）或換圖集 |

**經驗法則**：能在靜態資源裡解決，就不要上執行階段注入。靜態方案可離線驗證、可一鍵還原、不依賴 BepInEx 版本。

---

## 3. 工具鏈

| 用途 | 工具 | 備註 |
|---|---|---|
| 反編譯 .NET | `ilspycmd`（ILSpy CLI） | 需 .NET SDK；無管理員權限時用 SDK zip 解壓縮到使用者目錄 |
| 資源解析／寫回 | `UnityPy`（Python） | 讀寫 `resources.assets` 等序列化檔案 |
| MonoBehaviour 結構推斷 | `TypeTreeGeneratorAPI` | 從 `Managed/*.dll` 產生 typetree；也可手寫序列化 |
| 封裝 exe | `PyInstaller` | 單一檔案、可帶 UAC 資訊清單 |
| 截圖蒐證 | `mss` + `pygetwindow` | 自動化記錄 UI 狀態 |

```bash
# 無管理員權限安裝 .NET SDK（Windows）
curl -L -o dotnet-sdk.zip https://aka.ms/dotnet/8.0/dotnet-sdk-win-x64.zip
python -c "import zipfile;zipfile.ZipFile('dotnet-sdk.zip').extractall('dotnet-sdk')"

# ilspycmd 注意版本：新版可能要求更高 SDK
dotnet-sdk/dotnet.exe tool install ilspycmd --tool-path ./tools --version 8.2.0.7535

# Python 端
pip install UnityPy TypeTreeGeneratorAPI dnfile
```

---

## 4. 階段一 · 偵察：判定引擎與文字載體

### 4.1 目錄指紋

| 目錄／檔案 | 引擎 |
|---|---|
| `*_Data/Managed/Assembly-CSharp.dll` | Unity + Mono |
| `*_Data/il2cpp_data/` + `GameAssembly.dll` | Unity + IL2CPP |
| `*.pak` / `Content/` | Unreal（不適用本手冊） |
| `*.pck` | Godot（不適用） |

### 4.2 讀取版本與組件

```python
import UnityPy, collections
env = UnityPy.load(r"...\globalgamemanagers")          # Unity 版本在檔案標頭
f = list(env.files.values())[0]
print("unity:", f.version)                               # 例如 2021.3

env = UnityPy.load(r"...\resources.assets")
print(collections.Counter(o.type.name for o in env.objects).most_common(12))
```

### 4.3 反編譯參考程式碼

```bash
tools/ilspycmd.exe -p -o refsrc "...\Managed\Assembly-CSharp.dll"
tools/ilspycmd.exe -p -o refsrc_tmp "...\Managed\Unity.TextMeshPro.dll"
```

優先搜尋這些關鍵字，能快速鎖定文字管線：

```
Localization  Language  Translate  Term  Subtitle  SRT
TextMeshPro   TMP_Text   font      LanguageChanged
```

### 4.4 建立「文字來源」結論

必須回答三個問題，寫進專案筆記：

1. 文字存在哪？（I2 資產 / TextAsset / 硬編碼 / 貼圖）
2. 執行階段誰去取？（哪個類別、哪個方法、key 怎麼拼）
3. 語言切換靠什麼？（語言名 / 語言索引 / CultureInfo）

> 例：某遊戲中 SRT 檔案**只提供時間軸與序號**，顯示文字由 `GetTranslation(category, 檔名 + "_" + index)` 從本地化詞條庫取。結論：**176 個 SRT 不需要翻譯**，只需譯詞條庫。這個判斷讓工作量減少一半以上。

---

## 5. 階段二 · 定位文字來源

### 5.1 常見載體與識別方法

| 載體 | 識別 | 擷取 |
|---|---|---|
| TextAsset | `o.type.name == "TextAsset"` | `o.read().m_Script`（UTF-8 文字或位元組） |
| I2 Localization | MonoBehaviour 名 `I2Languages`；組件裡有 `I2.Loc.*` | 手寫序列化解析（見 5.2） |
| TMP 文字 | MonoBehaviour 的 `m_Script` 指向 `TMPro.TextMeshProUGUI` | typetree 讀 `m_text` |
| 貼圖文字 | `Texture2D` 命名含語言前綴（`T_ENG_`/`T_ZH_`） | PNG 匯出後重繪 |
| 硬編碼 | 組件裡 UTF-16 字串 | 需 Hook（本文不展開） |

### 5.2 I2 Localization 結構（高頻命中）

I2 的語言庫是一個 `LanguageSourceAsset` ScriptableObject，欄位順序如下（Unity 序列化按宣告順序，`[NonSerialized]` 跳過）：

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

Unity 序列化基本規則：

| 型別 | 編碼 |
|---|---|
| bool | 1 位元組 + 對齊 4 |
| int / enum / float | 4 位元組 |
| string | int32 長度 + UTF-8 位元組 + 對齊 4 |
| 陣列／List | int32 元素數 + 元素 |
| PPtr | int32 fileID + int64 pathID（共 12 位元組）+ 對齊 |
| byte[] | int32 長度 + 位元組 + 對齊 4 |

**核心驗證手段**：解析後必須滿足 `consumed == len(raw)`；再把解析結果重新編碼，要求與原位元組**逐位元組相同**。做不到這兩點就不要寫回。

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

> 寫入端按同一順序拼位元組，`string()` 反向實作即可。round-trip 通過後再做業務改動。

---

## 6. 階段三 · 語言注入

兩種策略，按體驗需求選：

| 策略 | 優點 | 缺點 |
|---|---|---|
| **A. 新增語言項目**（推薦） | 官方語言可選、可切回英文、亞洲語言特判生效 | 要處理語言索引；選單多一項 |
| B. 覆蓋英文欄 | 改動最小、預設即中文 | 語言選單仍顯示 English；亞洲特判不生效 |

### 6.1 索引陷阱（最容易出錯的地方）

很多遊戲用「語言在清單中的序號」去取**本地化貼圖或字型**：

```csharp
int idx = GameLocalization.GetCurrentLanguageIndex();      // 遊戲選單裡的序號
Texture tex = new Texture[13][idx];                        // 0 英 1 法 … 8 韓 9 中 …
```

- `GetAllLanguages(SkipDisabled = true)` 會**過濾被停用的語言**（如 I2 的 `Comments` 偽語言），所以「資產內部索引」≠「遊戲選單索引」。
- 新增語言時先算清兩個索引，再把貼圖／字型槽位對齊；必要時把目標語言塞進期望的槽位（例如把中文貼圖寫進第 9 槽，或暫時佔用被過濾的槽位）。

```python
langs = [l["Name"] for l in src["Languages"]]
internal_idx = langs.index("Chinese")                       # 詞條陣列的索引
runtime_idx  = [x for x in langs if x != "Comments"].index("Chinese")  # 選單索引
```

### 6.2 新增語言（改結構）

```python
src["Languages"].append({"Name": "Chinese", "Code": "zh-CN", "Flags": 0})
n = len(src["Languages"])
for t in src["Terms"]:
    t["Languages"] += [""] * (n - len(t["Languages"]))
    t["Flags"]     += [0] * (n - len(t["Flags"]))
```

### 6.3 只替換文字（不改結構）

適合「覆蓋英文欄」策略：只改 `Languages[0]` 的字串內容，陣列長度不變，風險最低。

---

## 7. 階段四 · 字型與字形覆蓋

TMP 的中文顯示有三條路，按可行性排序：

| 方案 | 條件 | 做法 |
|---|---|---|
| 重用遊戲內建中文字型 | 資產裡有 `*SC*` / `*CN*` 的 `TMP_FontAsset` | 設為全域 fallback |
| 動態字型補字形 | 字型資產 `m_AtlasPopulationMode == 1`、來源字型資料內嵌、圖集 `m_IsReadable` | 直接可用 |
| 執行階段注入字型 | 以上都不滿足 | BepInEx + `TMP_FontAsset.CreateFontAsset(font)` 並加入 fallback |

### 7.1 全域 fallback（最省事的接法）

TMP 的查找鏈：`TMP_Text.font.fallbackFontAssetTable` → `TMP_Settings.fallbackFontAssets`。
改後者一處即對全部文字生效。

```python
# 該欄位是 List<PPtr>，長度 0 時只需在陣列頭插入 12 位元組 + 計數
# 解析到 m_fallbackFontAssets 的偏移後：
head = raw[: off]                       # 之前的欄位原樣保留
tail = raw[off + 4 + 12*old_count:]     # 陣列之後的欄位原樣保留
new  = head + struct.pack("<i", 1) + struct.pack("<i", file_id) + struct.pack("<q", path_id) + tail
obj.set_raw_data(new)
```

寫完必須做三條斷言：`count == 1`、`entry == (file_id, path_id)`、`head/tail` 與原位元組一致。

### 7.2 字形覆蓋檢查（決定要不要改詞）

```python
charset = {c["m_Unicode"] for c in font_asset["m_CharacterTable"]}   # 已烘焙字形
used    = {ord(ch) for s in translations.values() for ch in s if ch > 32}
missing = sorted(used - charset)
print(len(missing), "".join(map(chr, missing)))
```

- `missing` 為空 → 靜態圖集足夠，穩。
- 非空但字型是**動態模式** → 執行階段按需補字形（注意圖集容量，1024² @90pt 約容 100+ 字）。
- 非空且字型是**靜態** → 要嘛改詞規避缺字，要嘛注入字型。

---

## 8. 階段五 · 寫回與檔案重建

### 8.1 必踩的坑：UnityPy 重建會掉資料

只要檔案被標記為「已修改」，UnityPy 會重建整個序列化檔案；**凡是之前沒讀過、`data is None` 的物件，會被寫成空資料**——典型症狀是檔案從 3.9 MB 縮到 85 KB，遊戲直接崩潰。

```python
for o in serialized_file.objects.values():
    if o.data is None:
        o.data = o.get_raw_data()      # 強制快取原始位元組
env.save(out_path=str(data_dir))        # 注意 out_path，預設會寫到 ./output
```

修復後再校驗：
- 物件數量與修改前一致；
- 最大的幾個物件位元組數不變；
- 自己改的那個物件能重新解析（`consumed == total`）。

### 8.2 固定長度修補優先

PPtr 是固定長度 12 位元組。若只想改「參照指向」（如換貼圖槽位），**直接原地覆蓋 12 位元組**，完全不觸發結構重建，風險最低：

```python
struct.pack_into("<iq", raw, slot_offset, file_id, path_id)
```

### 8.3 冪等性

工具要能重複執行：已存在語言就更新而不是再附加；fallback 表裡已有目標就跳過；備份只在第一次產生（避免把已漢化的檔案當原版備份）。

---

## 9. 階段六 · 翻譯工程

### 9.1 先去重，再翻譯

詞條庫裡同一句對白常出現多次（分支／多場景重用）。按「英文原文」去重再翻，能砍掉 30–50% 工作量：

```python
uniq, seen = [], set()
for t in terms:
    en = t["Languages"][0]
    if en.strip() and en not in seen:
        seen.add(en); uniq.append(en)
```

翻譯時按**陣列索引對齊**（`index → 譯文`）而不是「英文字串做 key」，可以避開彎引號 `’`、不斷行空格 `\xa0` 造成的 key 不匹配。

### 9.2 三項強制檢查（自動執行）

```python
# 1) 佔位符／富文字標籤必須保留
for tag in ("{0}", "<f>", "<h>", "</h>", "[i2nt]"):
    if tag in en and tag not in zh: report("tag", key)

# 2) 換行數量只允許多不允許少（多=安全，少可能擠成一行）
if zh.count("\n") > en.count("\n"): report("newline", key)

# 3) 說話者前綴必須保留（否則字幕看不出誰在說話）
if re.match(r"^[^:\n]{1,30}:", en) and "：" not in zh: report("speaker", key)
```

### 9.3 術語表

統一角色名與專有名詞，先建表再翻譯，否則同一角色會出現兩三種譯名：

```
角色／專有名詞 → 固定譯名
公司／地名 → 音譯優先
製作名單的人名 → 保留原文（缺譯時會自動回退英文）
擬聲／亂碼（??????????）→ 保留或音譯
```

---

## 10. 階段七 · 封裝與一鍵交付

### 10.1 互動形態

- **主控台互動**（推薦）：零 GUI 相依，任何機器都能跑，視窗裡顯示進度，結束暫停。
- GUI（tkinter/PySide）：好看但**不要假設目標機 Python 帶 tkinter**——封裝環境缺 tkinter 會直接 `ModuleNotFoundError` 崩在啟動。

### 10.2 PyInstaller 參數

```bat
python -m PyInstaller --onefile --console --uac-admin ^
  --name "XXX汉化器" ^
  --collect-all UnityPy ^
  --add-data "<abs>\app\data;data" ^
  patcher.py
```

- `--collect-all UnityPy`：不加會漏 `UnityPyBoost.pyd`，症狀是「找不到目標資產」但無例外資訊。
- `--uac-admin`：遊戲在 `Program Files` 下必須提權。
- 路徑要寫**絕對路徑**；`--specpath` 會改變相對 data 路徑的解析基準。

### 10.3 自檢三條

1. 備份存在且是**原始**檔案（記錄 md5 基線）；
2. 修補後能重新解析目標物件並通過斷言；
3. 還原後檔案 md5 與基線一致。

### 10.4 交付套件內容

```
XXX漢化補丁_v1.0/
├── XXX漢化器.exe        # 單一檔案，內建譯文表
├── 一鍵漢化.bat          # 提權 + 呼叫 exe，結束暫停
├── 一鍵還原.bat          # 以 .bak 回滾並還原語言偏好
├── README.txt           # 範圍／用法／還原／注意事項
├── 使用教學.txt          # 圖文步驟
└── 測試清單.txt          # 實機驗收項目
```

> 交付套件裡**不允許**出現 `.assets`、`.resS`、貼圖、音訊、反編譯程式碼——只交付腳本與你自己的譯文。

---

## 11. 階段八 · 測試矩陣與驗收

靜態修補沒有「執行階段就一定對」這回事，必須實機蒐證。

| 組 | 驗什麼 | 失敗意味著 |
|---|---|---|
| A 字型／介面 | 選單、選項、語言清單、有無方塊字 | 字形覆蓋不足或圖集不可寫 |
| B 對白字幕 | 說話者前綴、換行、時間軸 | 詞條 key 與時間軸對應錯位 |
| C 分支台詞 | 失敗／成功／隱藏台詞 | 漏譯（缺譯會回退英文，屬可接受） |
| D 貼圖文字 | 便條紙／海報／招牌 | 貼圖槽位索引算錯 |
| E 特殊系統 | 打字謎題、輸入框、自動換行 | 亞洲語言特判未生效（語言名不對） |
| F 還原 | 還原後能正常啟動、md5 一致 | 備份被覆蓋或還原目標錯 |

蒐證方式：視窗化啟動 + 截圖（`mss` + `pygetwindow`）；日誌看 `Player.log`。

---

## 12. 常見問題速查

| 症狀 | 根因 | 處理 |
|---|---|---|
| 檔案從 3.9 MB 變 85 KB | UnityPy 重建遺失未快取物件 | 寫回前快取全部 `o.data` |
| 遊戲能啟動但全英文 | 語言沒生效 / 索引越界回落 | 檢查語言名、`PlayerPrefs` 索引、`GetAllLanguages` 過濾 |
| 選單出現方塊／口口 | 字型圖集無該字形 | 動態字型或改詞規避 |
| 中文貼圖不生效 | 貼圖槽位按語言**索引**取，索引算錯 | 對齊 runtime index，或改寫槽位 PPtr |
| 打字謎題要求敲英文 | 語言名不是 `Chinese`，亞洲特判未命中 | 語言必須命名為程式裡判斷的那個字串 |
| 封裝 exe 報 `No module named 'tkinter'` | 封裝環境無 tkinter | 改主控台版，或換 GUI 框架 |
| 封裝 exe 提示找不到資產 | 漏 `UnityPyBoost.pyd` | 加 `--collect-all UnityPy` |
| 漢化被 Steam 覆蓋掉 | 「驗證檔案完整性」還原原檔案 | 重跑修補；README 裡註明 |
| 備份把漢化檔案當原版 | 重複執行時覆蓋了 `.bak` | 備份只在不存在時建立 |

---

## 13. 目錄結構範本

```
project/
├── app/                    # 可封裝的工具原始碼
│   ├── patcher.py          # 進入點：主控台選單 + CLI
│   ├── core.py             # 探測路徑／備份／打修補／還原
│   ├── patchlib.py         # 各接縫的讀寫實作（語言／貼圖槽／字型）
│   ├── serde_*.py          # 手寫序列化讀寫
│   └── data/translations.json
├── tools/                  # 開發期腳本（解析、統計、校驗）
├── refsrc/                 # 反編譯參考程式碼（.gitignore，禁止入庫）
├── trans/                  # 分類譯文（可入庫）
├── backup/                 # 原檔案 md5 基線
├── docs/
│   ├── 工作流程.md          # 本檔案
│   ├── 接縫清單.md          # 每次遊戲更新後逐條回歸
│   └── 測試清單.md
└── dist/                   # 交付套件（發布時上傳 Release，不入庫）
```

`.gitignore` 至少包含：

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

## 14. 合規聲明

- 本專案**不包含**任何遊戲本體、遊戲資源、音訊、貼圖、字型檔案或反編譯程式碼。
- 修補檔僅改寫使用者本機已購買遊戲的一個資源檔案，並強制產生備份；提供一鍵還原。
- 譯文為本專案原創，不複製官方本地化文字（若遊戲已內建中文，請直接使用官方語言選項）。
- 使用者需自行確認目標遊戲的服務條款允許此類修改；因使用造成的任何問題由使用者自行承擔。
- 如權利人提出異議，本專案將移除相關內容。

---

## 附：最小可重現清單

- [ ] 確認遊戲引擎為 Unity，且條款允許修改
- [ ] 反編譯主組件，確認文字管線（誰取文字、key 怎麼拼、語言怎麼切）
- [ ] 用 UnityPy 盤點資源，定位文字載體
- [ ] 手寫序列化解析，`consumed == total` 且 round-trip 位元組一致
- [ ] 決定注入策略（新增語言／覆蓋英文），算清內部索引與執行階段索引
- [ ] 處理字型（fallback／動態字形／覆蓋檢查）
- [ ] 寫回前快取全部物件資料，儲存後重新解析斷言
- [ ] 去重 → 翻譯 → 三項自動校驗
- [ ] 封裝 exe（`--collect-all UnityPy` + `--uac-admin`）
- [ ] 實機跑 A–F 六組測試，留截圖與日誌
- [ ] 還原驗證：md5 與基線一致
