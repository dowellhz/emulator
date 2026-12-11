# FC Emulator 可携带游戏清单 v2

`manifest.json` 的 v2 格式在 v1 展示元数据之外，加入一份完整、可审计的 `hardware` 声明。
它用于 Mega Drive、IGS PGM、SNES、Game Boy、Nintendo 64 等独立新核心，也可用于现有系统。`gameBoy`、
`gameBoyColor` 曾于 2026-09-10 作为墓碑保留，2026-10-02 随自研核心按原含义恢复。

v1 清单保持可读，但不得带 `hardware`。v2 清单必须带 `hardware`，其中所有数组即使为空也
必须明确写出。ROM、固件和参考轨迹只以安全相对路径、字节数和小写 SHA-256 引用；不得在
清单里放 ROM/BIOS 字节、存档内容、绝对路径、凭据或私有 key 表。

## 完整示例

```json
{
  "schemaVersion": 2,
  "id": "md-fixture",
  "title": "Mega Drive Fixture",
  "system": "megaDrive",
  "category": "其他",
  "rom": {
    "path": "rom/fixture.md",
    "bytes": 524288,
    "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "hardware": {
    "schemaVersion": 1,
    "model": "sega-mega-drive",
    "region": "usa",
    "cartridge": {
      "board": "mega-drive-linear",
      "features": ["battery"]
    },
    "firmware": [],
    "inputs": [
      { "port": 0, "kind": "mega-drive-6-button" }
    ],
    "persistence": [
      { "kind": "mega-drive-sram", "slot": 0, "bytes": 65536 }
    ],
    "referenceTraces": [
      {
        "id": "boot-1800",
        "file": {
          "path": "traces/boot-1800.json",
          "bytes": 4096,
          "sha256": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
        },
        "hardResetSeed": 4660,
        "rtcEpoch": 946684800,
        "checkpoints": [600, 1200, 1800],
        "references": [
          {
            "name": "mame",
            "revision": "cccccccccccccccccccccccccccccccccccccccc",
            "binarySHA256": "dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd"
          }
        ]
      }
    ]
  }
}
```

## 稳定标识

| `system` | 允许的 `model` | ROM 扩展名 | 卡带/板卡前缀 |
| --- | --- | --- | --- |
| `nes` | `nes`、`famicom`、`famicom-disk-system` | `.nes/.fds/.qd` | `nes-`、`fds-` |
| `neoGeo` | `arcade-neogeo-mvs` | `.zip/.7z` | `neogeo-` |
| `arcade` | `arcade-cps1`、`arcade-cps2`、`arcade-sega-outrun`、`arcade-sega-system16` | `.zip/.7z` | `cps1-`、`cps2-`、`sega-arcade-` |
| `megaDrive` | `sega-mega-drive` | `.bin/.md/.gen` | `mega-drive-` |
| `masterSystem` | `sega-master-system`、`sega-master-system-2`、`sega-mark-iii` | `.sms` | `sms-` |
| `gameGear` | `sega-game-gear` | `.gg` | `gg-` |
| `gameBoy` | `game-boy-dmg`、`game-boy-pocket` | `.gb/.gbc` | `game-boy-` |
| `gameBoyColor` | `game-boy-color` | `.gb/.gbc` | `game-boy-` |
| `gameBoyAdvance` | `game-boy-advance` | `.gba` | `gba-` |
| `playStation` | `playstation` | `.fcps1` | `ps1-` |
| `megaCD` | `sega-mega-cd` | `.fcmcd` | `mega-cd-` |
| `pcEngine` | `pc-engine`、`turbografx-16` | `.pce` | `pce-` |
| `pcEngineCD` | `pc-engine-cd` | `.fcpcecd` | `pce-cd-` |
| `saturn` | `sega-saturn` | `.fcsat` | `saturn-` |
| `psp` | `psp` | `.iso/.cso` | `psp-` |
| `nintendo64` | `nintendo-64` | `.z64` | `n64-` |
| `pgm` | `arcade-igs-pgm1` | `.zip/.7z` | `pgm-` |
| `snes` | `super-nintendo`、`super-famicom` | `.smc/.sfc` | `snes-` |

`region` 只能是 `japan/usa/europe/world/asia/korea/taiwan/hong-kong`。地区和机型必须明确，
不得依靠标题、文件名或 ROM 哈希在运行时猜测。

输入设备按系统限制为 `nes-standard`、`arcade-digital`、`mega-drive-3-button`、
`mega-drive-6-button`、`snes-standard`、`snes-super-scope`、`sms-control-pad`、
`game-gear-built-in`、`game-boy-built-in`、`gba-built-in`、`ps1-digital-pad`、`ps1-dualshock-analog`、`pce-pad`、`saturn-pad` 或 `psp-controls`（Mega CD 用 `mega-drive-3-button`）。端口号在 0–7 内且不可重复。

持久化 `kind` 与 `FCEngineC` ABI v2 一一对应：`nes-battery`、`fds-side`、
`neogeo-backup-ram`、`neogeo-memory-card`、`cps1-eeprom`、`mega-drive-sram`、
`mega-drive-eeprom`、`pgm-nvram`、`snes-sram`、`snes-rtc`、`sega8-cartridge-ram`、
`game-boy-ram`、`game-boy-rtc`、`gba-backup`、`gba-rtc`、`ps1-memory-card`、`mega-cd-backup-ram`、
`n64-eeprom-4k`、`n64-eeprom-16k`、`n64-sram`、`n64-flashram`、`n64-controller-pak`。
同一 `(kind, slot)` 不可重复，`bytes` 是核心可见区域的精确大小。这里只描述区域，不保存用户
运行后产生的存档数据。

`port` 与 `slot` 使用无符号 32 位整数。轨迹的 seed、RTC epoch 和检查点为保证 Swift、Java、
JavaScript 精确解析，绝对值不得超过 JSON 安全整数 `9007199254740991`；seed 与检查点不得为负。
`.fds/.qd` 必须同时使用 `famicom-disk-system` 与 `fds-` 板卡，且只可声明 `fds-side`；`.nes`
不得声明 FDS 型号、板卡或 `fds-side`。

Nintendo 64 的 canonical system id 是 `nintendo64`；`n64` 只能作为上传参数的输入别名，绝不能写入
清单、索引或存档路由。原始导入可读取 `.z64/.v64/.n64`，但必须先规范成大端字节序，游戏包内只保存
`.z64`，`rom.bytes` 与 `rom.sha256` 都针对规范字节。型号固定 `nintendo-64`，板卡固定
`n64-cartridge`，`features` 为空或恰为 `["rtc"]`（见下文卡带 RTC），不随包发布 PIF ROM，`firmware`
必须为空。`region` 只接受 `japan/usa/europe`，并在读取 ROM 后再次核对：日/美为 NTSC，欧为 PAL。
ROM 头 0x3E 地区码只接受 ares `625df945` `mia/medium/nintendo-64.cpp` 与 Mupen64Plus-Next
`12edd2c7` `main/rom.c::rom_country_code_to_system_type` 制式一致的码：`E`→`usa`、`J`→`japan`、
`A`（北美+日本多地区，两者均 NTSC，Mupen 标作 USA/Japan）→`usa`；`D/F/I/P/S/X` 与 `U/Y`
（澳洲/欧洲，两者均 PAL）→`europe`。两者制式不一致（`H/W/Z`：ares PAL、Mupen 回退 NTSC）
或只有 ares 列出的码继续拒绝导入。

通用 hardware 块另有一个必填的 N64 专属对象：

```json
"nintendo64": {
  "cic": "nus-6102",
  "rdramBytes": 8388608,
  "accessories": [
    { "port": 0, "kind": "rumble-pak" },
    { "port": 1, "kind": "controller-pak" }
  ]
}
```

`cic` 只接受首发零售范围的 `nus-6101-7102`、`nus-6102`、`nus-6103-7103`、
`nus-6105-7105`、`nus-6106-7106`，且必须与 IPL3 探针完全一致；未知 CIC、Aleck 64、iQue 不得用
6102 兜底发布。`rdramBytes` 只能是 4194304 或 8388608。输入只能是 1–4 个从 port 0 连续声明的
`n64-controller`；每端口最多一个 `controller-pak` 或 `rumble-pak`。Controller Pak 必须同时有同 port
的 `n64-controller-pak`，固定 32768 字节；两边必须逐端口一一对应，Rumble Pak 不产生持久化区域。

卡带存档最多一种，固定在 slot 0：`n64-eeprom-4k` 512 字节、`n64-eeprom-16k` 2048 字节、
`n64-sram` 32768 字节或 `n64-flashram` 131072 字节。不得按标题或文件名猜存档、也不得失败后轮换介质。
卡带 RTC（Joybus channel 4，如《动物森林》NAF）以 `cartridge.features: ["rtc"]` 声明，事实来自
服务端卡带表（ares 表的 `rtc` 标记），不按标题或文件名猜测。RTC 不是持久化区域，不产生
`persistence` 条目：与 Mupen64Plus-Next `device/cart/af_rtc.c`（时钟跟随宿主时间）一致，客户端
在冷启动、机器运行前把宿主本地时间作为 RTC 显式载入核心（`fc_n64_machine_load_rtc`），核心之后
只随模拟时钟推进；游戏内写入的时间不跨会话保存。从即时存档恢复时沿用存档内的 RTC 状态。
这次扩展不改 `schemaVersion`：此前的客户端要求 `features` 为空，会安全拒绝带 `rtc` 的清单（无法
运行 RTC 卡带的客户端不会静默缺 RTC 启动），因此它不是“旧客户端可继续接受”的向后兼容扩展，
三端必须同步升级。

Mega Drive 首发产品边界更窄：`region` 只接受 `japan/usa/europe/world`，输入只接受端口 0/1
且必须包含端口 0，每张卡带最多一种 slot 0 持久介质。并行 SRAM 使用普通 `mega-drive-*`
板卡；串行 EEPROM 必须使用
`mega-drive-eeprom-<PCB>-<chip>`，其中 PCB 只能是 `sega-171`、`ea-p1000x`、
`acclaim-16m`、`acclaim-32m`、`codemasters-jcart`，chip 只能是 `x24c01/x24c02`
或 `24c01` 至 `24c512` 的已登记型号。`bytes` 必须与芯片容量精确相等；客户端和服务端都
在 ROM 进入核心前拒绝未知接线或容量不一致，不能用游戏名、文件名或 ROM 哈希推断 EEPROM。

Master System 与 Game Gear 共用一套 8 位边界：板卡是 `sms-`/`gg-` 加
`cartridge`（由核心按 MEKA 规则自检 mapper）、`sega`、`codemasters` 或 `korean` 之一，前缀必须
与 `system` 一致。Master System 接受 `japan/usa/europe/world` 和最多两个 `sms-control-pad`
端口（0 必须有）；Game Gear 没有 PAL 型号，只接受 `japan/usa/world` 和端口 0 的
`game-gear-built-in`。每张卡带都有 RAM，清单只在游戏会写它时声明一条 slot 0
`sega8-cartridge-ram`：`sega`/`korean`/`cartridge` 板 32768 字节，`codemasters` 板 65536 字节。
两台主机都不需要固件。`.sms` 卡带以 `.gg` 身份进库时按 Game Gear 的 Master System 兼容
模式运行，两者的存档 identity 不同。

Game Boy 与 Game Boy Color 由卡带头 `$0143` 的 CGB 标志决定（`$80`/`$c0` 为 Color），扩展名
`.gb`/`.gbc` 只是文件名，两者都可用于两台主机；`$c0` 专用卡带不得进 `gameBoy`，不支持彩色的卡带
不得进 `gameBoyColor`。板卡是 `game-boy-` 加卡带控制芯片 `rom`、`mbc1`、`mbc2`、`mbc3` 或 `mbc5`，
必须与卡带头一致；输入只有端口 0 的 `game-boy-built-in`；地区接受 `japan/usa/europe/world`，不影响
运行。电池卡带声明 slot 0 `game-boy-ram`（MBC2 为 512 字节，其余为卡带头的 RAM 大小），MBC3 时钟
卡带另声明 slot 1、48 字节的 `game-boy-rtc`；两者合起来就是通用 `.sav` 文件。启动 ROM 不随清单发布，
不得声明固件。存档信封见 `GAME_BOY_SAVE_V1.md`。

Game Boy Advance（2026-10-02 加入）：板卡是 `gba-` 加卡带存档芯片，由 ROM 里 SDK 链入的 ID 字符串（只认 4 字节对齐处）决定，
必须与 ROM 一致——`EEPROM_V` 为 `eeprom`，`SRAM_V`/`SRAM_F_V` 为 `sram`，`FLASH1M_V` 为 `flash128`，
`FLASH_V`/`FLASH512_V` 为 `flash64`，都没有为 `none`（按此顺序取第一个命中）。输入只有端口 0 的
`gba-built-in`；地区接受 `japan/usa/europe/world`，不影响运行。有存档芯片的卡带声明一条 slot 0
`gba-backup`：`sram` 32768、`flash64` 65536、`flash128` 131072 字节；`eeprom` 声明 8192，但实际
存档可能是 512 字节（4 Kbit 芯片），游戏第一次访问前无法从 ROM 得知，客户端两种都要接受。带
S-3511A 时钟的卡带（游戏编号 `$00ac` 前三个字符为 `AXV`、`AXP`、`BPE`、`U3I`、`U32`、`U33`、`BKA`
或 `BR4`）另声明 slot 1、16 字节的 `gba-rtc`。BIOS 不随清单发布，也不得声明固件：它由资料库根索引
的 `bios.gba` 统一提供（见下）。存档信封见 `GBA_SAVE_V1.md`。

资料库根索引 `library.json` 的 `bios.gba` 形如 `{ "path": "gba_bios.bin", "bytes": 16384, "sha256": … }`，
与 `bios.fds` 相同。服务端与客户端只接受 MAME `nintendo/gba.cpp` 登记的那一份 16 KiB BIOS
（CRC32 `81977335`、SHA-1 `300c20df6731a33952ded8c436f7f186d25d3492`、SHA-256
`fd2547724b505f487e6dcb29ec2ecff3af35a841a77ab2e85fd87350abd36570`）。客户端按 SHA-256 保存到 App
私有容器，不从 ROM 公共目录搜索。`bios.gba` 可以没有：客户端这时用本项目自研的 16 KiB 系统 ROM
（`FCEmulatorMac/Tools/GBABIOS`），与原版逐调用对照一致，游戏照常启动。即时存档记下运行时的系统 ROM，
换了另一份 ROM 不能继续（可能停在 BIOS 调用中途），客户端从头启动、卡带存档不受影响。
公开 SPK/Docker 包不得含 `gba_bios.bin`。

PlayStation（2026-10-08 加入）：ROM 是游戏的 `.fcps1` 包（`PS1_DISC_PACKAGE_V1.md`；多碟游戏的全部光盘在同一个版本 2 包里），清单只能是 v2。
板卡固定为 `ps1-cd`、无 feature；端口 0 和 1 各一个手柄，`kind` 是 `ps1-digital-pad` 或 `ps1-dualshock-analog`（见下）；持久化只有 slot 0、131072 字节的
`ps1-memory-card`（1 号卡槽，2 号卡槽空）；不声明固件。`region` 是 `usa/japan/europe` 之一，由光盘内容决定，
规则与核心相同：SYSTEM.CNF 的 `BOOT = cdrom:\` 序列号（`S?U?` 美、`S?E?` 欧、`S?P?/S?K?/S?B?` 日），否则
第 4 扇区的 "Licensed by" 文字，都没有时为 `usa`。完整审计会重新读包核对。

手柄模式（2026-10-09）：客户端两个端口都插 DualShock，开机一律数字模式（ID 41h），玩家在游戏里**不能**切换模式——
Street Fighter EX2 Plus、Street Fighter Alpha 等只认数字手柄的游戏在模拟模式（ID 73h）下完全不认按键。游戏自己用
43h/44h 切到模拟模式（并可锁定）照常生效，这是硬件行为。`ps1-dualshock-analog` 表示“需要宿主替玩家按一次 ANALOG 键”：
客户端开机后对该端口按一次 ANALOG 进入模拟模式，只给需要模拟模式、但自己不发 44h 切换的游戏使用；默认不标。服务端 Web
管理里是游戏的一个开关（`PATCH /api/source-roms/<id>` 的布尔字段 `ps1AnalogPad`，只接受 PlayStation 游戏、只接受
`true/false`，联网识别永不改它），打开时两个端口都写成 `ps1-dualshock-analog`，关闭时都写回 `ps1-digital-pad`。读即时存档
后，客户端按同一规则重设每个端口的模式，只有游戏自己配置过的端口（开机后进过 43h 配置模式，44h 锁定与否）保留存档里的
模式——例如 Resident Evil 3 开机时自己切到模拟、不锁定，之后不再切；存档字节格式不变，
`ps1v1` 硬件指纹也不含这项，改开关不会让已有存档失效。

BIOS 按区放在资料库根目录：`ps1-bios-usa.bin`、`ps1-bios-japan.bin`、`ps1-bios-europe.bin`，`library.json`
的 `bios.playStation` 形如 `{ "usa": { "path": "ps1-bios-usa.bin", "bytes": 524288, "sha256": … }, … }`，
只列存在的区。服务端与客户端只接受 MAME `sony/psx.cpp`（`85388fbf4ae40dc1823ec0ef4ea353473275428d`）
`psj/psu/pse` 登记的零售机 BIOS，区由身份决定、与文件名无关（`lib/ps1.js` 的 `PS1_BIOSES`）。客户端按
清单 `region` 取对应区的 BIOS；没有该区 BIOS 时不启动并提示上传。真 BIOS 会校验光盘区码，所以不能拿别区的
BIOS 代替。公开 SPK/Docker 包不得含 PlayStation BIOS、`.fcps1` 或 `.cue`。

PS1 旧散盘的可逆显示关联（2026-10-18）：旧单盘清单可添加 `emulation.discSetParentID`，值为同一资料库内已验证合并版的游戏 ID。此字段只是显示提示，不改变 ROM、硬件、原件、SHA 或存档身份。旧条目必须继续保留在根索引，旧文件也必须保留；新客户端仅在子盘和父条目均为 PlayStation、同来源且父条目没有父关联时隐藏子盘。无效类型、缺失父条目、自引用、跨来源或循环关联不得让游戏失效或被删除。不了解此字段的旧客户端可忽略它。合并版使用自身 ROM/SHA 的独立存档，旧记忆卡和即时存档不会自动迁入。

Mega CD（2026-10-08 加入）：ROM 是游戏的 `.fcmcd` 包（`MEGA_CD_DISC_PACKAGE_V1.md`：PlayStation 包的布局、魔数
`FCMCDPK1`），清单只能是 v2。型号 `sega-mega-cd`，板卡固定为 `mega-cd-disc`、无 feature；两个端口都是
`mega-drive-3-button`；持久化只有 slot 0、8192 字节的 `mega-cd-backup-ram`（主机内置备份 RAM）；不声明固件。
`region` 是 `usa/japan/europe` 之一，由光盘系统区的安全码决定（第一数据扇区 0x20B：0x64 欧、0xA1 日、其余美，
与 Genesis Plus GX `get_region` 相同，也是 BIOS 自己核对的依据）。完整审计会重新读包核对。

BIOS 按区放在资料库根目录：`mcd-bios-usa.bin`、`mcd-bios-japan.bin`、`mcd-bios-europe.bin`（128 KiB，主机字节序），
`library.json` 的 `bios.megaCD` 与 `bios.playStation` 同形。只接受 MAME `sega/mdconsole.cpp`
（`85388fbf4ae40dc1823ec0ef4ea353473275428d`）登记的零售机 BIOS（Mega CD/Sega CD 1、2 型及 X'Eye、Wondermega、
CDX、Multi-Mega、Aiwa；不含 LaserActive），两种字节序都认，MAME 按字交换存放的那些存成主机字节序；区由身份决定
（`lib/megacd.js` 的 `MEGACD_BIOSES`，亚洲版 `megacda` 归日区）。客户端按清单 `region` 取 BIOS，没有就不启动并提示上传。
公开 SPK/Docker 包不得含 Mega CD BIOS 或 `.fcmcd`。

PC Engine CD-ROM²（2026-10-09 加入）：ROM 是光盘的 `.fcpcecd` 包（`PCE_CD_DISC_PACKAGE_V1.md`：PlayStation 包的布局、魔数
`FCPCDPK1`），清单只能是 v2。型号 `pc-engine-cd`、地区固定 `world`（光盘不带主机信息，主机由所用 System Card 决定：
日版卡即 PC Engine，美版卡即 TurboGrafx-16）；板卡固定 `pce-cd-disc`、无 feature；端口 0 一个 `pce-pad`；持久化只有
slot 0、2048 字节的 `pce-backup-ram`；不声明固件。完整审计会重新读包核对启动记录。

System Card 按区放在资料库根目录：`pce-syscard-japan.pce`、`pce-syscard-usa.pce`（256 KiB，不带机头），`library.json` 的
`bios.pcEngineCD` 与 `bios.megaCD` 同形。只接受 MAME（`85388fbf`）`hash/pce.xml` 的 cdsysb/cdsysa/cdsys/scdsys 与
`hash/tg16.xml` 的 cdsys/scdsys（`lib/pcecd.js` 的 `PCECD_SYSTEM_CARDS`，按去机头后的 SHA-1）。Super CD-ROM² 光盘只能用
3.0（Super System Card）启动。公开 SPK/Docker 包不得含 System Card 或 `.fcpcecd`。

Sega Saturn（2026-11-06 加入）：ROM 是光盘的 `.fcsat` 包（`SATURN_DISC_PACKAGE_V1.md`：PlayStation 包的布局、魔数
`FCSATPK1`），清单只能是 v2。型号 `sega-saturn`；`region` 是 `usa`/`japan`/`europe`，由共享识别库按光盘系统 ID 的地区符号决定
（U、J、E 顺序取第一个）；板卡固定 `saturn-cd-disc`、无 feature；端口 0、1 各一个 `saturn-pad`；持久化是 slot 0、32768 字节的
`saturn-backup-ram`（主机内置备份 RAM），卡带为 `backup` 时另有 slot 0、524288 字节的 `saturn-cart-backup`（备份记忆卡带），
其余情况不得有它；不声明固件。硬件块另有只用于土星的 `saturn: {areaCode, bios, cart}`（三个键都必须有）：`areaCode` 是 SMPC
区域码（日本 1、北美 4、欧洲 12，第 3 位为 PAL），`bios` 是 BIOS 槽（日本 `japan`，北美与欧洲 `overseas`），两者都由 `region`
唯一决定；`cart` 是卡带槽里插的卡带：`none`、`extram-1m`（1 MiB 扩展 RAM）、`extram-4m`（4 MiB 扩展 RAM）或 `backup`
（512 KiB 备份记忆卡带），由共享识别库按光盘产品号（系统 ID 0x20–0x29，去两端空白后整串精确比较，区分大小写）查卡带表决定
（`FCROMIdentifyDisc.c` `SATURN_CART_ROWS`，取自 Ymir `0d7f58b9` `game_db.cpp`）。需要 ROM 卡带的光盘（拳皇 95、奥特曼）不能入库。
完整审计会核对 `cart` 与光盘所需的一致。`emulation.saturnDisc` 记录系统 ID（厂商、产品号、版本、发售日、设备信息、地区符号、外设、安全码是否为零售版），
客户端可忽略。完整审计会重新读包核对地区。

BIOS 按槽放在资料库根目录：`saturn-bios-japan.bin`、`saturn-bios-overseas.bin`（512 KiB，原样 dump），`library.json` 的
`bios.saturn` 与 `bios.megaCD` 同形（键为 `japan`/`overseas`）。只接受 MAME（`85388fbf`）`sega/sat_console.cpp` 的 saturnjp
（v1.00、v1.003、v1.01）、saturn/saturneu（海外 v1.00a、v1.01a）、vsaturn、hisaturn（v1.01、v1.02）共 8 个映像（按 SHA-1；
`lib/saturn.js` 的 `SATURN_BIOSES`，即 `FCROMIdentifyBIOS.c`）；同一槽的新上传覆盖旧的。公开 SPK/Docker 包不得含土星 BIOS 或 `.fcsat`。

PSP（2026-11-15 加入）：ROM 是 UMD 镜像本身，原样发布、客户端原地读取：`.iso`（ISO 9660，2048 字节逻辑块，单卷）或
`.cso`（CISO v0/v1，每块 raw deflate，索引最高位表示未压缩块）。清单只能是 v2。型号 `psp`；板卡固定 `psp-umd-disc`、无 feature；
端口 0 一个 `psp-controls`；不声明固件（核心为 HLE）与持久化（Memory Stick 是客户端各自保留的私有目录，存档不经服务器同步）。
`region` 按 PARAM.SFO 的 DISC_ID 第 3 个字母（U 美、E 欧、J 日、A/H 亚、K 韩，其余 `world`），客户端不据此限制运行。
是否为 PSP 按内容判定（PPSSPP `1aebad2c` `Loaders.cpp::Identify_File`）：主卷描述符系统 ID 为 `PLAYSTATION` 的是 PlayStation
光盘、`PS3` 开头的是 PS3 光盘，均拒收；其余必须有 `PSP_GAME/PARAM.SFO`（PSF，TITLE/DISC_ID/DISC_VERSION/PSP_SYSTEM_VER/CATEGORY
为 UTF-8 字符串）与 `PSP_GAME/SYSDIR/EBOOT.BIN`（`lib/psp.js`，规则同客户端核心 `fc_psp_inspect_disc`）。`emulation.pspDisc`
记录 DISC_ID、TITLE、DISC_VERSION、PSP_SYSTEM_VER、CATEGORY、容器、镜像与 EBOOT 大小，客户端可忽略。ZSO/DAX/CHD 压缩的
PSP 镜像与 PBP 不收。公开 SPK/Docker 包不得含 PSP 镜像。

PSP 多碟游戏（2026-12-07 加入，`FCEmulatorMac/PSP_MULTIDISC_DESIGN_20261206.md`）：`emulation.pspDisc` 另记 PARAM.SFO 的
int32 字段 `discNumber`/`discTotal`（DISC_NUMBER/DISC_TOTAL，格式 0x0404；SFO 没有时不写）。服务端只按 PARAM.SFO 自动归组
（`lib/service/psp-disc-consolidation.js`）：`discTotal`=N（2–8）、盘号正好 1..N 各一张、CATEGORY/DISC_VERSION/PSP_SYSTEM_VER/REGION
相同、DISC_ID 前缀相同且编号随盘号连续、TITLE 去掉末尾盘号标记后相同，全部满足才合并；任何冲突整组跳过，`discTotal`=1 的合盘版
（例如汉化合盘版）从不参与。镜像不重新打包：新建一个父条目，`rom` 是第 1 张盘（硬链接到第 1 张盘条目的镜像，不占额外空间），
`emulation.pspDiscSet = { "version": 1, "discs": [...] }` 按盘号列出全部盘，每项有 `discNumber`、`discID`、`bytes`、`sha256`、
`container`（`iso`/`cso`）、`childID`（原单盘条目 ID，仅供参考），以及包内相对路径 `path`（第 2 张起放在 `discs/`，同为硬链接）。
`discs[0]` 必须与 `rom` 相同。硬链接做不到时（跨卷、文件系统不支持），第 1 张盘复制进父条目（`rom` 必须在包内），第 2 张起
改写 `libraryPath`（相对资料库根目录、指向原单盘条目自己的镜像）而不写 `path`；客户端两者都要接受，同样按 `sha256` 校验。
原单盘条目全部保留（ID、ROM、SHA、存档不变），只加 `emulation.discSetParentID` = 父条目 ID，含义与 PS1/土星相同：只是显示提示，
新客户端在父条目有效时隐藏子盘；不认识 `pspDiscSet` 的老客户端把父条目当第 1 张单盘启动。冷启动默认第 1 张盘。

PC Engine / TurboGrafx-16 HuCard（2026-10-08 加入）：ROM 是 `.pce`（可带 512 字节拷贝机头），清单只能是 v2。`region` 与 `model`
成对：日版卡 `japan` + `pc-engine`，美版卡 `usa` + `turbografx-16`。卡属于哪台主机按存储镜像（去掉拷贝机头、不做按位倒序）
的 SHA-1 判定：在 MAME 软件表 `hash/tg16.xml`（85388fbf，98 张，CC0-1.0；共享识别库 `FCROMIdentifyC` 的 `FCROMIdentifyPCEngineTG16.inc`）里的是美版卡，其余都是日版卡。
镜像是否按位倒序（$1FFF 处复位向量的页字节小于 $E0 时载入前倒回来）只是存储方式，不代表地区：No-Intro 的美版卡没有倒序，
日版的 Xserd、Cyber Dodge 反而是倒序的。美版卡插在 PC Engine（手柄口 bit 6 读出 1）上会锁死，所以地区不能猜。
1.0.0-0081 按倒序判地区，写出的清单由服务器启动时按上述规则就地改正（`reconcileCanonicalPCEHardware`）。板卡为
`pce-hucard`、`pce-sf2`（2.5 MiB 的 Street Fighter II' 换页）或 `pce-populous`（$1F26 处 `POPULOUS`，卡带 32 KiB RAM），无 feature；
端口 0 一个 `pce-pad`；持久化固定为 slot 0、2048 字节的 `pce-backup-ram`（CD 单元 / 天之声 Bank / Backup Booster 的 BRAM，
HuCard 游戏存档用它）；不声明固件。CD System Card（$3FFB6 处 `PC Engine CD-ROM SYSTEM`）是 BIOS，不按游戏收。
规则与 FCPCECoreC 的载入一致（MAME `bus/pce/pce_slot.cpp`），完整审计会重读 ROM 核对地区与板卡。

固件 `role` 只能是 `system-firmware` 或 `coprocessor-firmware`；同一 `(role, slot)` 不可
重复。CPS2 key 仍严格使用既有的单游戏 `emulation.cps2Key` 链路，不能伪装成通用固件，客户端
也不得读取服务端 `cps2-keys.json`。

Super NES 卡带必须且只能声明一个 `system-firmware` slot 0，其文件正好 64 字节，
内容是该清单明确绑定的外部 SPC700 IPL。客户端按 SHA-256 将它保存到 App 私有容器，
不得内置固件、从 ROM 公共目录搜索同名文件或把缓存写回资料库。普通板最多声明一个
slot 0 `snes-sram`，容量上限 128 KiB；SA-1 与 S-DD1 上限 256 KiB。SPC7110 RTC 型另以
slot 1、16 字节 `snes-rtc` 表示时钟状态。DSP-1/2/3/4、Cx4、ST010/011/018 必须再声明一个
`coprocessor-firmware` slot 0，大小分别为 8192、3072、53248/53248/163840 字节。

服务端已经能够生成 `snes-sdd1`、`snes-cx4`、`snes-spc7110`、`snes-spc7110-rtc`、
`snes-st010`、`snes-st011` 和 `snes-st018` 清单，以便私人资料库先完成收录。S-DD1
现已由 Apple/Android 源码产品链接受；Cx4、SPC7110/RTC 和 ST010/011/018 仍是客户端的
保留身份，对应核心与产品门完成之前，上传成功不代表能够启动。

## 参考轨迹

每条轨迹必须引用 `.json` 文件，固定 `hardResetSeed`、`rtcEpoch`、严格递增的检查帧，以及至少
一个参考实现。`revision` 必须是完整 40 或 64 位源码 commit，`binarySHA256` 必须是小写
SHA-256。`master`、版本昵称和 `unknown` 不可作为 golden。轨迹文件使用
`FCEmulatorMac/Tools/FCReferenceRunner/README.md` 定义的逐帧输入合同，运行报告不进入清单。

路径遵循 v1 的边界：相对于游戏自己的 `manifest.json`，不能是绝对路径，不能含空、`.` 或
`..` 段，也不能使用反斜线。公共资料库仍只发布有明确再分发许可的内容；商业 ROM/BIOS 与私有测试内容只可留在
用户自己的资料库。
