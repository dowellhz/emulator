# 开源 NES 测试资料库文件格式

本页描述现有 NES `manifest.json` v1。需要声明明确机型、硬件板、固件、输入、持久化区域与
可复现参考轨迹时，使用[可携带游戏清单 v2](./PORTABLE_MANIFEST_V2.md)。

资料库导入地址：

`https://dowellhz.github.io/emulator/open-source-roms/`

## 1. 目录结构

```text
open-source-roms/
├── library.json
├── FORMAT.md
├── LICENSE-*.txt
└── Games/
    └── 游戏目录/
        ├── manifest.json
        ├── 游戏名称.nes
        └── 游戏名称.png
```

新入库的游戏按系统分组保存，例如 `Games/nes/<游戏ID>/manifest.json`、
`Games/snes/<游戏ID>/manifest.json`、`Games/arcade/<游戏ID>/manifest.json`。
已有资料库的 `Games/<游戏目录>/manifest.json`、小写 `games/` 和其他合法相对路径继续有效；
同一资料库允许新旧结构混用。读取、编辑和删除必须使用索引里的 `manifest` 路径，
不得从游戏 ID 或系统推算已有游戏的位置，也不得在启动、扫描或更新时自动搬迁用户目录。
游戏 ID 与目录层级无关，包内 ROM、封面路径仍相对于 manifest 所在目录。
macOS 内置 HTTP 发布使用虚拟路径，地址可以继续为 `Games/<游戏ID>/`。

BIOS 和系统固件的新文件按 `bios/<系统>/<文件名>` 保存，例如
`bios/neoGeo/neogeo.zip`、`bios/playStation/ps1-bios-usa.bin`、`bios/snes/dsp1b.rom`。
`library.json` 中 `bios` / `firmware` 的 `path` 仍相对于资料库根目录。
已有根目录或自定义路径保持兼容，更新文件不搬迁原位置。
SNES 游戏包自身 `firmware/` 下的文件属于该游戏包，整理共享 BIOS 时不移动它们。

每个游戏使用独立目录。ROM 和封面必须使用相同的文件名主体，例如：

```text
Falling.nes
Falling.png
```

文件名区分大小写。建议使用 505×337 横版 PNG 封面，画面会居中裁切，不能拉伸。

## 2. 根索引 `library.json`

```json
{
  "schemaVersion": 1,
  "title": "Open-source NES Test Library",
  "updatedAt": "2026-09-03T04:51:53Z",
  "manufacturerCounts": { "capcom": 297, "sega": 140, "konami": 88 },
  "games": [
    {
      "id": "falling",
      "manifest": "Games/Falling/manifest.json",
      "updatedAt": "2026-09-03T04:51:53Z"
    }
  ]
}
```

- `schemaVersion` 当前固定为 `1`。**客户端必须忽略本文未列出的多余字段**，使服务端可以附加向后兼容的新字段而不改版本号。
- `id` 必须唯一且保持稳定，只能包含英文字母、数字、`.`、`_` 和 `-`，最长 180 个字符。
- `manifest` 是相对于资料库根目录的路径。
- `updatedAt` 使用 UTC RFC 3339 时间；修改游戏文件或清单后应同时更新。
- `manufacturerCounts` 可选：街机厂家 id → 该厂家的游戏数，供客户端按游戏数量排序街机厂家货架、把长尾收进一个“其他”货架，免得每个客户端各自统计。id 为 `capcom`、`sega`、`konami`、`taito`、`namco`、`psikyo`、`irem`、`seibu`、`cave`、`technos`、`dataeast`（无连字符）、`toaplan`、`midway`。缺省时客户端本地统计；老客户端忽略该字段。

## 3. 游戏清单 `manifest.json`

```json
{
  "schemaVersion": 1,
  "id": "falling",
  "title": "Falling",
  "chineseTitle": "Falling",
  "description": "游戏说明",
  "system": "nes",
  "category": "动作",
  "classic": false,
  "mapper": 0,
  "region": "Homebrew",
  "players": 1,
  "rom": {
    "path": "Falling.nes",
    "bytes": 40976,
    "sha256": "64 位小写 SHA-256"
  },
  "artwork": {
    "cover": {
      "path": "Falling.png",
      "bytes": 187727,
      "sha256": "64 位小写 SHA-256"
    }
  }
}
```

- 清单中的 `id` 必须与 `library.json` 对应条目的 `id` 完全相同。
- `rom.path` 和 `artwork.cover.path` 相对于该游戏的 `manifest.json` 所在目录。
- 路径必须是安全的相对路径，不能以 `/` 开头，也不能包含 `.` 或 `..` 路径段。
- `bytes` 必须等于文件的实际字节数。
- `sha256` 必须等于文件内容的 SHA-256，并使用 64 位小写十六进制字符。
- NES ROM 使用 `.nes`；封面推荐 `.png`，也支持 `.jpg`、`.jpeg` 和 `.webp`。
- 单个 ROM 最大 512 MiB（PlayStation 光盘包 `.fcps1`、Mega CD 光盘包 `.fcmcd`、PC Engine CD 光盘包 `.fcpcecd`、Sega Saturn 光盘包 `.fcsat` 每张盘最大 1 GiB、整包最大 4 GiB；PSP UMD 镜像 `.iso`/`.cso` 和 Nintendo 3DS 镜像最大 4 GiB），单张封面最大 32 MiB，资料库最多 5000 个游戏。

Nintendo DS 使用 v2 清单，`system` 为 `nintendods`。单个 ROM 保留为原始 `.nds`，大小为 512 字节到 512 MiB，包含可直接启动的两段 NTR 程序。可上传原始 .nds 或仅含一个 .nds 镜像的 ZIP，入库后保留原始镜像字节，并把 ZIP 作为源文件保存。硬件声明使用 `nintendo-ds` 模型、`nds-cartridge` 板型和端口 0 的 `nds-built-in`，固件和持久化数组为空。卡带电池数据和即时存档留在客户端各自的私有目录。

Nintendo 3DS 使用 v2 清单，`system` 为 `nintendo3ds`。ROM 保留原始 `.3ds`、`.cci`、`.cxi`、`.3dsx` 或 `.cia` 镜像。硬件声明使用 `nintendo-3ds` 模型、`3ds-` 开头的板型和端口 0 的 `3ds-built-in`，固件和持久化数组为空。

Nintendo 3DS 的 v2 清单可以在顶层添加 `threeDSUpdate`，使用与 `rom` 相同的 `{path, bytes, sha256}` 文件描述。路径相对于同一个游戏包，须与基础 ROM 不同。更新包使用 `.cia` 或 `.cxi`，大小在 1 字节至 4 GiB，基础游戏须为零售应用镜像。`.3dsx` 不使用这个字段。服务端核对公开标题 ID，客户端在装载时验证完整配对。更换更新包会切换即时存档，标题 SaveData 继续使用基础游戏的身份。

网页管理器可在基础游戏的编辑器里上传、替换或卸下更新。发布按内容摘要命名更新文件，切换清单引用并更新索引的游戏时间。之前发布的文件保留，仍可供已读到旧清单的客户端完成下载。

同一份 v2 清单也可在顶层添加 `threeDSDLC`。它是 1–256 项 `{titleID, path, bytes, sha256}` 的数组。每项使用独立的 `.cia` 文件，大小在 1 字节至 4 GiB，标题 ID 为 `0004008c` 加 8 位小写十六进制。标题 ID 和路径在数组内唯一。路径相对于同一游戏包，不能与基础 ROM 或更新路径相同。基础游戏须为零售应用镜像。没有 DLC 时省略字段。

网页管理器按 CIA 的 TMD 标题 ID 添加或替换一项，也可卸下指定 DLC。服务端核对清单和基础游戏的公开标题 ID。客户端启动时再核对实际打开的 CIA。即时存档绑定整个 DLC 集合，清单项顺序无关，普通游戏存档仍使用基础游戏身份。

macOS 可使用以下命令生成完整性字段：

```sh
stat -f '%z' 'Falling.nes'
shasum -a 256 'Falling.nes'
```

### 街机补充集与完整运行包

街机补充集只包含某个版本新增或不同的芯片。服务器可以从用户资料库中找到经过大小与 CRC32 校验的其余芯片，生成独立的完整 ZIP；客户端仍只下载 `rom` 指定的一个文件，不需要自行寻找母集。

生成运行包时，`rom.path` 指向 `runtime/v1/<运行包 SHA-256>/<driver>.zip`，`rom.bytes` 和 `rom.sha256` 必须对应运行包的真实内容，`rom.driver` 保留准确的子版本。原始上传保存在独立路径，通过可选字段记录：

```json
"sourceROM": {
  "path": "rom/original-clone.7z",
  "originalName": "original-clone.7z",
  "bytes": 123456,
  "sha256": "原始上传文件的 64 位小写 SHA-256"
}
```

`sourceROM.path` 同样相对于本游戏清单。它是用户原始 ROM 内容的来源说明，不是 App 私有索引。游戏 ID 保持不变，原包和供芯片的资料库文件均不被覆盖。完整的 ZIP/7z 不因这个功能重新打包；已有客户端可忽略 `sourceROM`，继续按 `rom` 加载。

存档仍校验运行 ROM 的 SHA-256。旧的不完整包变成完整运行包后，旧存档不会通过修改哈希强行迁移。BIOS、设备固件和 CPS2/CPS3 key 继续遵循各自的校验与存储规则，不能用其他版本的文件代替。

### 同时使用 NAND 和光盘的街机游戏

对下表的街机驱动，`rom` 描述含该版完整三片 NAND 的 ZIP 或 7z。清单顶层的 `arcadeDisc` 描述第二个运行资源，包含 `path`、`bytes`、`sha256` 和 `chdSHA1`。

- `arcadeDisc.path` 是相对于清单的安全 `.chd` 路径，例如 `media/nm-002.chd`。便携的 `.fcgame.zip` 包含清单和两个文件。托管资料库从两个路径分别提供原文件。
- `bytes` 和 `sha256` 对应实际 CHD 文件。`chdSHA1` 是通过解码内容及轨道元数据验证的 CHD 整体 SHA-1，使用 40 位小写十六进制。
- 游戏需要两份均通过校验的资源。存档绑定光盘内容身份，其 32 字节值为 UTF‑8 字符串 `FC-ARCADE-CD-1` 与 CHD 整体 SHA-1 的 20 个原始字节拼接后的 SHA-256。重压缩相同的盘片无需更换存档身份。

| 驱动 | 对应 CHD | 整体 SHA-1 |
| --- | --- | --- |
| `taiko2`（TK21 Ver.C） | `nm-002.chd` | `cede127f3d87f894ccaa1d77c8b279f209f6a8e4` |
| `taiko3`（TK31 Ver.A） | `nm-003.chd` | `9af3491c7fae51a311ff37657410145e67a3046a` |
| `taiko4`（TK41 Ver.A） | `tk-41.chd` | `6a5b960e792e4b291cdcc9e5ac4bcf84967e30e7` |
| `taiko5`（TK51 Ver.A） | `tk-5.chd` | `7e1b66d3f5d51faecdcd0f70cf3969ef6e6dca0d` |
| `taiko6`（TK61 Ver.A） | `tk-6.chd` | `ca8b8dfccc2022094c428b5e0b6391a77ec351f4` |
| `taikort`（TKN1 Ver.A） | `tk-n.chd`（重建盘） | `3987d163a47dd8616b7c15dbbbaea75f0762cce3` |

`tk-n.chd` 是使用原盘散文件重建的已知版本，MAME 标记为 `BAD_DUMP`。导入仍校验上表的整体 SHA-1。

一个 NAND 归档可包含多个版本。每个游戏的清单分别给出准确的驱动和对应光盘，各版独立存档。资料库服务、网页试玩和 Android 按 NAND 归档大小和解压总大小中较大的一项应用上限。一套的上限是 64 MiB，随后每多校验一套完整芯片，增加 48 MiB。两套至六套分别允许 112、160、208、256 和 304 MiB。共享核心与 Apple 的专用光盘入口也会在任一大小超过 256 MiB 时验证全部六套 NAND 指纹。

## 4. 简易目录与 HTTP 的区别

- SMB 简易导入可以直接扫描裸目录中的同名 `.nes` 和 `.png`。
- GitHub Pages 属于 HTTP 静态服务器，模拟器会读取根目录的 `library.json`，因此必须保留以上索引和每个游戏的 `manifest.json`。
- `index.html` 仅供人在浏览器查看文件，不参与模拟器导入。

## 5. 发布要求

只能发布作者明确允许再分发的 ROM 和素材，并保留相应许可证。不得上传商业 ROM、BIOS、私有密钥、密码或 Token。
