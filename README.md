简体中文 | [English](README.en.md) | [繁體中文（中國台灣省）](README.zh-TW.md)

> 语言版本 / Languages / 語言版本：简体中文（本页） · English · 繁體中文（中國台灣省，臺式用語）
> 仓库地址：https://github.com/adragonhope97-pixel/Unity_Game_Localization_Workflow

---

# Unity 游戏汉化工作流（通用手册）

> 一套可复用的方法论 + 工具链 + 可粘贴代码，用于把 **Unity 引擎** 游戏的英文文本做成简体中文补丁。
> 本仓库**不包含任何游戏本体、游戏资源、反编译产物或译文文本**，仅包含方法与脚本骨架。
>
> 适用范围：Unity（Mono 或 IL2CPP 均可，方法略有差异）
> 不适用：Unreal / Godot / 原生 C++ 引擎（文本载体与工具链完全不同，请另建流程）

---

## 目录

1. [合规前提](#1-合规前提)
2. [能力边界矩阵](#2-能力边界矩阵)
3. [工具链](#3-工具链)
4. [阶段一 · 侦察：判定引擎与文本载体](#4-阶段一--侦察判定引擎与文本载体)
5. [阶段二 · 定位文本源](#5-阶段二--定位文本源)
6. [阶段三 · 语言注入](#6-阶段三--语言注入)
7. [阶段四 · 字体与字形覆盖](#7-阶段四--字体与字形覆盖)
8. [阶段五 · 写回与文件重建](#8-阶段五--写回与文件重建)
9. [阶段六 · 翻译工程](#9-阶段六--翻译工程)
10. [阶段七 · 打包与一键交付](#10-阶段七--打包与一键交付)
11. [阶段八 · 测试矩阵与验收](#11-阶段八--测试矩阵与验收)
12. [常见坑速查](#12-常见坑速查)
13. [目录结构模板](#13-目录结构模板)
14. [合规声明](#14-合规声明)

---

## 1. 合规前提

在动手之前先确认三件事，顺序不能颠倒：

| 检查项 | 说明 | 不满足时 |
|---|---|---|
| 游戏是否允许模组/汉化 | 查 Steam 创意工坊政策、EULA、官方 Mod 文档 | 明确禁止逆向的，只用官方 SDK / 公开 API |
| 是否只做「自己的拷贝」 | 汉化补丁应作用于用户本地已购买的游戏，**不随包分发游戏文件** | 不要打包 `.assets`、`.resS`、贴图、音频 |
| 是否含反编译代码 | 参考代码仅开发期内部查阅，交付物里不得含 IL 反编译结果 | 只交付「补丁脚本 + 你自己的译文」 |

> 本文所有脚本只写入一个资源文件，并强制生成备份；所有交付包只含脚本与译文表，不含任何游戏资产。

---

## 2. 能力边界矩阵

先判断游戏属于哪一类，再决定能做到什么程度：

| 维度 | 情况 | 处理难度 | 做法 |
|---|---|---|---|
| 脚本后端 | Mono（`*_Data/Managed/*.dll`） | 低 | 可直接反编译读逻辑 |
| | IL2CPP（`GameAssembly.dll` + `global-metadata.dat`） | 中 | 反编译用 Il2CppDumper + ILSpy，方法同理 |
| 文本载体 | TextAsset（CSV/JSON/SRT 等） | 低 | 直接改文本 |
| | I2 Localization / Unity Localization 资产 | 中 | 需解析序列化结构 |
| | 硬编码在脚本字符串里 | 高 | 需运行时 Hook（BepInEx + Harmony）或改 dll |
| | 贴图里的文字（海报/便签/招牌） | 高 | 需重绘贴图或使用官方多语言贴图 |
| 字体 | TMP 动态字体 + 字体数据内嵌 | 低 | 运行时自动补字形 |
| | TMP 静态图集 / 无中文字体 | 高 | 需注入字体（运行时 `TMP_FontAsset.CreateFontAsset`）或换图集 |

**经验法则**：能在静态资源里解决，就不要上运行时注入。静态方案可离线验证、可一键还原、不依赖 BepInEx 版本。

---

## 3. 工具链

| 用途 | 工具 | 备注 |
|---|---|---|
| 反编译 .NET | `ilspycmd`（ILSpy CLI） | 需 .NET SDK；无管理员权限时用 SDK zip 解压到用户目录 |
| 资源解析/写回 | `UnityPy`（Python） | 读写 `resources.assets` 等序列化文件 |
| MonoBehaviour 结构推断 | `TypeTreeGeneratorAPI` | 从 `Managed/*.dll` 生成 typetree；也可手写序列化 |
| 打包 exe | `PyInstaller` | 单文件、可带 UAC 清单 |
| 截图取证 | `mss` + `pygetwindow` | 自动化记录 UI 状态 |

```bash
# 无管理员权限安装 .NET SDK（Windows）
curl -L -o dotnet-sdk.zip https://aka.ms/dotnet/8.0/dotnet-sdk-win-x64.zip
python -c "import zipfile;zipfile.ZipFile('dotnet-sdk.zip').extractall('dotnet-sdk')"

# ilspycmd 注意版本：新版可能要求更高 SDK
dotnet-sdk/dotnet.exe tool install ilspycmd --tool-path ./tools --version 8.2.0.7535

# Python 侧
pip install UnityPy TypeTreeGeneratorAPI dnfile
```

---

## 4. 阶段一 · 侦察：判定引擎与文本载体

### 4.1 目录指纹

| 目录/文件 | 引擎 |
|---|---|
| `*_Data/Managed/Assembly-CSharp.dll` | Unity + Mono |
| `*_Data/il2cpp_data/` + `GameAssembly.dll` | Unity + IL2CPP |
| `*.pak` / `Content/` | Unreal（不适用本手册） |
| `*.pck` | Godot（不适用） |

### 4.2 读版本与程序集

```python
import UnityPy, collections
env = UnityPy.load(r"...\globalgamemanagers")          # Unity 版本在文件头
f = list(env.files.values())[0]
print("unity:", f.version)                               # 例如 2021.3

env = UnityPy.load(r"...\resources.assets")
print(collections.Counter(o.type.name for o in env.objects).most_common(12))
```

### 4.3 反编译参考代码

```bash
tools/ilspycmd.exe -p -o refsrc "...\Managed\Assembly-CSharp.dll"
tools/ilspycmd.exe -p -o refsrc_tmp "...\Managed\Unity.TextMeshPro.dll"
```

优先搜索这些关键词，能快速锁定文本管线：

```
Localization  Language  Translate  Term  Subtitle  SRT
TextMeshPro   TMP_Text   font      LanguageChanged
```

### 4.4 建立「文本来源」结论

必须回答三个问题，写进项目笔记：

1. 文本存在哪？（I2 资产 / TextAsset / 硬编码 / 贴图）
2. 运行时谁去取？（哪个类、哪个方法、key 怎么拼）
3. 语言切换靠什么？（语言名 / 语言索引 / CultureInfo）

> 例：某游戏中 SRT 文件**只提供时间轴与序号**，显示文本由 `GetTranslation(category, 文件名 + "_" + index)` 从本地化词条库取。结论：**176 个 SRT 不需要翻译**，只需译词条库。这个判断让工作量减少一半以上。

---

## 5. 阶段二 · 定位文本源

### 5.1 常见载体与识别方法

| 载体 | 识别 | 提取 |
|---|---|---|
| TextAsset | `o.type.name == "TextAsset"` | `o.read().m_Script`（UTF-8 文本或字节） |
| I2 Localization | MonoBehaviour 名 `I2Languages`；程序集里有 `I2.Loc.*` | 手写序列化解析（见 5.2） |
| TMP 文本 | MonoBehaviour 的 `m_Script` 指向 `TMPro.TextMeshProUGUI` | typetree 读 `m_text` |
| 贴图文字 | `Texture2D` 命名含语言前缀（`T_ENG_`/`T_ZH_`） | PNG 导出后重绘 |
| 硬编码 | 程序集里 UTF-16 字符串 | 需 Hook（本文不展开） |

### 5.2 I2 Localization 结构（高频命中）

I2 的语言库是一个 `LanguageSourceAsset` ScriptableObject，字段顺序如下（Unity 序列化按声明顺序，`[NonSerialized]` 跳过）：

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

TermData   : Term(string), TermType(int), Languages(string[]), Flags(byte[]), Languages_Touch(string[])
LanguageData: Name(string), Code(string), Flags(byte)
```

Unity 序列化基本规则：

| 类型 | 编码 |
|---|---|
| bool | 1 字节 + 对齐 4 |
| int / enum / float | 4 字节 |
| string | int32 长度 + UTF-8 字节 + 对齐 4 |
| 数组/List | int32 元素数 + 元素 |
| PPtr | int32 fileID + int64 pathID（共 12 字节）+ 对齐 |
| byte[] | int32 长度 + 字节 + 对齐 4 |

**核心验证手段**：解析后必须满足 `consumed == len(raw)`；再把解析结果重新编码，要求与原字节**逐字节相同**。做不到这两点就不要写回。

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

> 写入端按同一顺序拼字节，`string()` 反向实现即可。round-trip 通过后再做业务改动。

---

## 6. 阶段三 · 语言注入

两种策略，按体验需求选：

| 策略 | 优点 | 缺点 |
|---|---|---|
| **A. 新增语言项**（推荐） | 官方语言可选、可切回英文、亚洲语言特判生效 | 要处理语言索引；菜单多一项 |
| B. 覆盖英文列 | 改动最小、默认即中文 | 语言菜单仍显示 English；亚洲特判不生效 |

### 6.1 索引陷阱（最容易翻车的点）

很多游戏用「语言在列表中的序号」去取**本地化贴图或字体**：

```csharp
int idx = GameLocalization.GetCurrentLanguageIndex();      // 游戏菜单里的序号
Texture tex = new Texture[13][idx];                        // 0 英 1 法 … 8 韩 9 中 …
```

- `GetAllLanguages(SkipDisabled = true)` 会**过滤被禁用的语言**（如 I2 的 `Comments` 伪语言），
  所以「资产内部索引」≠「游戏菜单索引」。
- 新增语言时先算清两个索引，再把贴图/字体槽位对齐；必要时把目标语言塞进期望的槽位
  （例如把中文贴图写进第 9 槽，或临时占用被过滤的槽位）。

```python
langs = [l["Name"] for l in src["Languages"]]
internal_idx = langs.index("Chinese")                       # 词条数组的索引
runtime_idx  = [x for x in langs if x != "Comments"].index("Chinese")  # 菜单索引
```

### 6.2 追加语言（改结构）

```python
src["Languages"].append({"Name": "Chinese", "Code": "zh-CN", "Flags": 0})
n = len(src["Languages"])
for t in src["Terms"]:
    t["Languages"] += [""] * (n - len(t["Languages"]))
    t["Flags"]     += [0] * (n - len(t["Flags"]))
```

### 6.3 只替换文本（不改结构）

适合「覆盖英文列」策略：只改 `Languages[0]` 的字符串内容，数组长度不变，风险最低。

---

## 7. 阶段四 · 字体与字形覆盖

TMP 的中文显示有三条路，按可行性排序：

| 方案 | 条件 | 做法 |
|---|---|---|
| 复用游戏自带中文字体 | 资产里有 `*SC*` / `*CN*` 的 `TMP_FontAsset` | 设为全局 fallback |
| 动态字体补字形 | 字体资产 `m_AtlasPopulationMode == 1`、源字体数据内嵌、图集 `m_IsReadable` | 直接可用 |
| 运行时注入字体 | 以上都不满足 | BepInEx + `TMP_FontAsset.CreateFontAsset(font)` 并加入 fallback |

### 7.1 全局 fallback（最省事的接法）

TMP 的查找链：`TMP_Text.font.fallbackFontAssetTable` → `TMP_Settings.fallbackFontAssets`。
改后者一处即对全部文本生效。

```python
# 该字段是 List<PPtr>，长度 0 时只需在数组头插入 12 字节 + 计数
# 解析到 m_fallbackFontAssets 的偏移后：
head = raw[: off]                       # 之前的字段原样保留
tail = raw[off + 4 + 12*old_count:]     # 数组之后的字段原样保留
new  = head + struct.pack("<i", 1) + struct.pack("<i", file_id) + struct.pack("<q", path_id) + tail
obj.set_raw_data(new)
```

写完必须做三条断言：`count == 1`、`entry == (file_id, path_id)`、`head/tail` 与原字节一致。

### 7.2 字形覆盖检查（决定要不要改词）

```python
charset = {c["m_Unicode"] for c in font_asset["m_CharacterTable"]}   # 已烘焙字形
used    = {ord(ch) for s in translations.values() for ch in s if ch > 32}
missing = sorted(used - charset)
print(len(missing), "".join(map(chr, missing)))
```

- `missing` 为空 → 静态图集足够，稳。
- 非空但字体是**动态模式** → 运行时按需补字形（注意图集容量，1024² @90pt 约容 100+ 字）。
- 非空且字体**静态** → 要么改词规避缺字，要么注入字体。

---

## 8. 阶段五 · 写回与文件重建

### 8.1 必踩的坑：UnityPy 重建会丢数据

只要文件被标记为「已修改」，UnityPy 会重建整个序列化文件；**凡是之前没读过、`data is None` 的对象，会被写成空数据**——典型症状是文件从 3.9 MB 缩到 85 KB，游戏直接崩。

```python
for o in serialized_file.objects.values():
    if o.data is None:
        o.data = o.get_raw_data()      # 强制缓存原始字节
env.save(out_path=str(data_dir))        # 注意 out_path，默认会写到 ./output
```

修复后再校验：
- 对象数量与修改前一致；
- 最大的几个对象字节数不变；
- 自己改的那个对象能重新解析（`consumed == total`）。

### 8.2 定长补丁优先

PPtr 是定长 12 字节。若只想改「引用指向」（如换贴图槽位），**直接原地覆盖 12 字节**，完全不触发结构重建，风险最低：

```python
struct.pack_into("<iq", raw, slot_offset, file_id, path_id)
```

### 8.3 幂等性

工具要能重复跑：已存在语言就更新而不是再追加；fallback 表里已有目标就跳过；备份只在第一次生成（避免把已汉化的文件当原版备份）。

---

## 9. 阶段六 · 翻译工程

### 9.1 先去重，再翻译

词条库里同一句对白常出现多次（分支/多场景复用）。按「英文原文」去重再翻，能砍掉 30–50% 工作量：

```python
uniq, seen = [], set()
for t in terms:
    en = t["Languages"][0]
    if en.strip() and en not in seen:
        seen.add(en); uniq.append(en)
```

翻译时按**数组下标对齐**（`index → 译文`）而不是「英文字符串做 key」，可以避开弯引号 `’`、不间断空格 `\xa0` 造成的 key 不匹配。

### 9.2 三条硬性校验（自动跑）

```python
# 1) 占位符/富文本标签必须保留
for tag in ("{0}", "<f>", "<h>", "</h>", "[i2nt]"):
    if tag in en and tag not in zh: report("tag", key)

# 2) 换行数量只允许多不允少（多=安全，少可能挤成一行）
if zh.count("\n") > en.count("\n"): report("newline", key)

# 3) 说话人前缀必须保留（否则字幕看不出谁在说）
if re.match(r"^[^:\n]{1,30}:", en) and "：" not in zh: report("speaker", key)
```

### 9.3 术语表

统一人名/专名，先建表再翻译，否则同一角色会出现两三种译名：

```
角色/专名 → 固定译名
公司/地名 → 音译优先
制作名单的人名 → 保留原文（缺译时会自动回退英文）
拟声/乱码（??????????）→ 保留或音译
```

---

## 10. 阶段七 · 打包与一键交付

### 10.1 交互形态

- **控制台交互**（推荐）：零 GUI 依赖，任何机器都能跑，窗口里显示进度，结束暂停。
- GUI（tkinter/PySide）：好看但**不要假设目标机 Python 带 tkinter**——打包环境缺 tkinter 会直接 `ModuleNotFoundError` 崩在启动。

### 10.2 PyInstaller 参数

```bat
python -m PyInstaller --onefile --console --uac-admin ^
  --name "XXX汉化器" ^
  --collect-all UnityPy ^
  --add-data "<abs>\app\data;data" ^
  patcher.py
```

- `--collect-all UnityPy`：不加会漏 `UnityPyBoost.pyd`，症状是「找不到目标资产」但无异常信息。
- `--uac-admin`：游戏在 `Program Files` 下必须提权。
- 路径要写**绝对路径**；`--specpath` 会改变相对 data 路径的解析基准。

### 10.3 自检三条

1. 备份存在且是**原始**文件（记录 md5 基线）；
2. 补丁后能重新解析目标对象并通过断言；
3. 还原后文件 md5 与基线一致。

### 10.4 交付包内容

```
XXX汉化补丁_v1.0/
├── XXX汉化器.exe        # 单文件，内置译文表
├── 一键汉化.bat          # 提权 + 调 exe，结束暂停
├── 一键还原.bat          # 用 .bak 回滚并恢复语言偏好
├── README.txt           # 范围 / 用法 / 还原 / 注意事项
├── 使用教程.txt          # 图文步骤
└── 测试清单.txt          # 实机验收项
```

> 交付物里**不允许**出现 `.assets`、`.resS`、贴图、音频、反编译代码——只交付脚本与你自己的译文。

---

## 11. 阶段八 · 测试矩阵与验收

静态补丁没有「运行时就一定对」这回事，必须实机取证。

| 组 | 验什么 | 失败意味着 |
|---|---|---|
| A 字体/界面 | 菜单、选项、语言列表、有无方块字 | 字形覆盖不足或图集不可写 |
| B 对白字幕 | 说话人前缀、换行、时间轴 | 词条 key 与时间轴映射错位 |
| C 分支台词 | 失败/成功/隐藏台词 | 漏译（缺译会回退英文，属可接受） |
| D 贴图文字 | 便签/海报/招牌 | 贴图槽位索引算错 |
| E 特殊系统 | 打字谜题、输入框、自动换行 | 亚洲语言特判未生效（语言名不对） |
| F 还原 | 还原后能正常启动、md5 一致 | 备份被覆盖或还原目标错 |

取证方式：窗口化启动 + 截图（`mss` + `pygetwindow`）；日志看 `Player.log`。

---

## 12. 常见坑速查

| 症状 | 根因 | 处理 |
|---|---|---|
| 文件从 3.9 MB 变 85 KB | UnityPy 重建丢未缓存对象 | 写回前缓存全部 `o.data` |
| 游戏能启动但全英文 | 语言没生效 / 索引越界回落 | 检查语言名、`PlayerPrefs` 索引、`GetAllLanguages` 过滤 |
| 菜单出现方块/口口 | 字体图集无该字形 | 动态字体或改词规避 |
| 中文贴图不生效 | 贴图槽位按语言**索引**取，索引算错 | 对齐 runtime index，或改写槽位 PPtr |
| 打字谜题要求敲英文 | 语言名不是 `Chinese`，亚洲特判未命中 | 语言必须命名为程序里判断的那个字符串 |
| 打包 exe 报 `No module named 'tkinter'` | 打包环境无 tkinter | 改控制台版，或换 GUI 框架 |
| 打包 exe 提示找不到资产 | 漏 `UnityPyBoost.pyd` | 加 `--collect-all UnityPy` |
| 汉化被 Steam 冲掉 | 「验证文件完整性」恢复原文件 | 重跑补丁；README 里写明 |
| 备份把汉化文件当原版 | 重复运行时覆盖了 `.bak` | 备份仅在不存在时创建 |

---

## 13. 目录结构模板

```
project/
├── app/                    # 可打包的工具源码
│   ├── patcher.py          # 入口：控制台菜单 + CLI
│   ├── core.py            # 探测路径 / 备份 / 打补丁 / 还原
│   ├── patchlib.py        # 各接缝的读写实现（语言 / 贴图槽 / 字体）
│   ├── serde_*.py         # 手写序列化读写
│   └── data/translations.json
├── tools/                  # 开发期脚本（解析、统计、校验）
├── refsrc/                 # 反编译参考代码（.gitignore，禁止入库）
├── trans/                  # 分门别类的译文（可入库）
├── backup/                 # 原文件 md5 基线
├── docs/
│   ├── 工作流.md            # 本文件
│   ├── 接缝清单.md          # 每次游戏更新后逐条回归
│   └── 测试清单.md
└── dist/                   # 交付包（发布时上传 Release，不入库）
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

## 14. 合规声明

- 本项目**不包含**任何游戏本体、游戏资源、音频、贴图、字体文件或反编译代码。
- 补丁仅改写用户本地已购买游戏的一个资源文件，并强制生成备份；提供一键还原。
- 译文为本项目原创，不复制官方本地化文本（若游戏已内置中文，请直接使用官方语言选项）。
- 使用者需自行确认目标游戏的服务条款允许此类修改；因使用造成的任何问题由使用者自行承担。
- 如权利人提出异议，本项目将移除相关内容。

---

## 附：最小可复现清单

- [ ] 确认游戏引擎为 Unity，且条款允许修改
- [ ] 反编译主程序集，确认文本管线（谁取文本、key 怎么拼、语言怎么切）
- [ ] 用 UnityPy 盘点资源，定位文本载体
- [ ] 手写序列化解析，`consumed == total` 且 round-trip 字节一致
- [ ] 决定注入策略（新增语言 / 覆盖英文），算清内部索引与运行时索引
- [ ] 处理字体（fallback / 动态字形 / 覆盖检查）
- [ ] 写回前缓存全部对象数据，保存后重新解析断言
- [ ] 去重 → 翻译 → 三项自动校验
- [ ] 打包 exe（`--collect-all UnityPy` + `--uac-admin`）
- [ ] 实机跑 A–F 六组测试，留截图与日志
- [ ] 还原验证：md5 与基线一致
