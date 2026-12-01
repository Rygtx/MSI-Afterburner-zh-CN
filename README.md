# MSI Afterburner 与 RTSS 简体中文本地化包

## 项目简介

本项目通过 RTMUI 为 MSI Afterburner 和 RivaTuner Statistics Server（RTSS）提供简体中文界面、菜单、提示和帮助。两款软件均附带独立的中文版皮肤。

## 适配软件版本

| 软件 | 已核对的正式版 | 已核对的测试版 | 本地化文件 |
|---|---|---|---|
| MSI Afterburner | 4.6.6（16757） | 4.6.7 Beta 2（16935）、Beta 3（17352）、Beta 4（17439）、Beta 5（19412） | `Localization/CHN`、`Skins/MSIWin11Dark-zh-CN.usf` |
| RTSS | 7.3.7（28314） | 7.3.8 Beta 1（28315、28316） | `RTSS/Localization/CHN`、`RTSS/Skins/Default4Chinese.usf` |

本地化包标识为 `CHN`，代码页为 936（GBK）。版本核对以安装包里的语言资源、可本地化界面和皮肤文件为准。

- MSI Afterburner [MSI 下载页](https://www.msi.com/Landing/afterburner) · [Beta 4（17439）](https://forums.guru3d.com/threads/msi-afterburner-v4-6-7-beta-1-is-approaching.458132/post-6453140) · [Beta 5（19412）](https://ftp.nluug.nl/pub/games/PC/guru3d/afterburner/beta/%5BGuru3D%5D-MSIAfterburnerSetup467Beta5Build19412.rar)
- RTSS [Guru3D 正式版](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) · [Beta 1（28315）](https://forums.guru3d.com/threads/msi-afterburner-v4-6-7-beta-1-is-approaching.458132/post-6452793) · [Beta 1（28316）](https://ftp.nluug.nl/pub/games/PC/guru3d/afterburner/beta/%5BGuru3D%5D-RTSSSetup738Beta1Build28316.rar)

## 项目结构

```
Localization\CHN\
├── Description                      本地化包描述文件(语言名/图标/创建者)
├── zhcn.ico                         语言图标
├── Help\                            上下文帮助文件
│   ├── BUTTON_*                     主界面按钮提示
│   ├── SLIDER_* / TEXT_*           滑块与文本提示
│   ├── VOLTAGE_FREQUENCY_EDITOR    电压／频率曲线编辑器帮助
│   ├── PLACEHOLDER_MON_WND          监控窗口占位说明
│   ├── Info\                        信息窗口帮助(5 个)
│   ├── Plugins\Monitoring\          监控插件帮助
│   └── Properties\                  高级属性帮助
│       ├── Benchmark\               基准测试(6 个)
│       ├── Fan\                     风扇控制(8 个)
│       ├── General\                 通用设置(24 个)
│       ├── Monitoring\              监控设置(含 LayoutEditor、PluginsSettings、AlarmSettings 子目录)
│       ├── On-Screen Display\       屏幕显示(10 个)
│       ├── Profiles\                配置文件(10 个)
│       ├── Screen capture\          屏幕捕获(6 个)
│       ├── User interface\          用户界面(11 个)
│       └── Video capture\           视频捕获(28 个)
└── Translation\                     翻译数据库(35 个)
    ├── Localization\                语言下拉框中各语言名称的翻译(16 个)
    │   └── <LANG>\Description       每种语言对应一个 Description 文件
    ├── MSIAfterburner.exe\          主程序翻译
    │   ├── Dialogs                  对话框文本
    │   ├── Internal                 内部字符串
    │   ├── Menus                    菜单文本
    │   └── StringTable              字符串表
    ├── MSIAfterburner.cfg\          配置文件中的本地化文本
    ├── MSIAfterburner.dat\          数据文件中的本地化文本
    ├── MSIAfterburner.oem\          OEM 预设中的本地化文本
    ├── Plugins\Monitoring\          监控插件本地化文本
    │   ├── AIDA64.dll\
    │   ├── GPU.dll\
    │   ├── HwInfo.dll\
    │   ├── PerfCounter.dll\
    │   ├── Ping.dll\
    │   ├── PSU.dll\
    │   └── SMART.dll\
    └── Graphics\LCD\Fonts           LCD 字体配置
```

## 技术规范

### 编码与行结束符

- 所有文本文件统一使用 **GBK(代码页 936)** 编码
- RTSS 本地化文件使用 **CRLF**（`\r\n`）
- 无 BOM(字节顺序标记)
- 温度单位 `°C` 中的 `°` 符号使用 GBK 编码字节 `0xA1E3`

### 翻译数据库格式

翻译数据库文件使用以下令牌:

| 令牌 | 说明 |
|---|---|
| `#src <文本>` | 源文本(英文原文) |
| `#dst <文本>` | 译文(简体中文) |
| `#end` | 结束当前条目 |
| `#dlu <宽> [<高>]` | 可选,调整控件尺寸(对话框单位) |
| `#hst <类> [<ID>]` | 可选,限定翻译仅作用于指定控件类或控件 ID |

### 翻译原则

- 逐字逐句人工翻译,不使用机器翻译
- 保留 `%s`、`%d`、`%I64u` 等格式说明符及其顺序
- 保留 `%PRODUCTNAME%`、`%SERVERPRODUCTNAME%` 等变量占位符
- 保留单位与缩写(如 `FPS`、`OSD`、`LCD`、`BIOS`、`GUID` 等)
- 游戏与硬件术语对照官方中文资料翻译

## 安装与使用

### 一键安装

1. 从系统托盘退出 MSI Afterburner 和 RTSS 中准备汉化的软件。
2. 双击 `Afterburner-RTSS-zh-CN-Setup.exe`。确认自动识别出的目录，也可以通过「浏览」指定便携版目录。
3. 勾选要安装的软件并点击「安装汉化」。再次启动软件即可使用简体中文和中文皮肤。

安装器内置两套语言包和皮肤，可以离线运行。它通过 `Profiles\MSIAfterburner.cfg` 和 `Profiles\Config` 设置语言和皮肤，原有同名文件保存在各安装目录的 `ZH-CN-Backup` 中。已装好的相同版本会自动跳过。写入受保护的目录时，Windows 会请求管理员授权。

自动切换语言和皮肤需要 Windows 的非 Unicode 程序代码页为 936。使用其他代码页时，安装器会安装语言包和皮肤并保留原有选项。要自动启用，可在 Windows 的「区域」→「管理」中将系统区域设置改为「中文（简体，中国）」，关闭「使用 Unicode UTF-8 提供全球语言支持」，重启后再运行安装器。

配置项的行尾备注会保留在单独一行。带 BOM 的 UTF-8 和 UTF-16 BE 配置会转换为 Windows 可读取的 UTF-16 LE。备份保留原配置的字节。

在 Windows 上可以构建安装器。在仓库根目录运行以下命令，生成的 EXE 位于 `Installer\dist`。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Installer\Build.ps1
```

发布构建可用 `-Version 1.0.6` 指定与发布标签一致的版本号。该值也用于 Windows 文件属性。

### 安装

退出 MSI Afterburner，将仓库里的 `Localization\CHN` 复制到 MSI Afterburner 安装目录下的 `Localization`。如果已有 `CHN`，可先将旧文件夹备份到安装目录之外。

### 选择简体中文

1. 启动 MSI Afterburner
2. 点击齿轮图标打开设置
3. 切换到 `<User interface>`(用户界面)选项卡
4. 在 `Language`(语言)下拉框中选择 `Simplified Chinese`
5. 点击 `Apply`(应用)并重启程序

### 安装 Afterburner 中文皮肤

1. 退出 MSI Afterburner，把仓库里的 `Skins\MSIWin11Dark-zh-CN.usf` 复制到 MSI Afterburner 安装目录的 `Skins`。
2. 启动 MSI Afterburner，打开「设置」→「用户界面」，在皮肤列表中选择「MSI Win11 深色（简体中文）」并应用。

中文版基于 Drerex Design 制作的默认 Win11 深色皮肤，翻译了主界面、按钮状态、显卡选择面板和多路电压面板。属性和工具提示的翻译由 `Localization\CHN` 提供。

### 安装 RTSS 语言包和皮肤

1. 从系统托盘退出 RTSS，打开 RTSS 安装目录。常见位置是 `C:\Program Files (x86)\RivaTuner Statistics Server`。
2. 把仓库中 `RTSS\Localization\CHN` 复制到安装目录的 `Localization`，把 `RTSS\Skins\Default4Chinese.usf` 复制到安装目录的 `Skins`。如果以前装过 RTSS 中文包，先将旧的 `Localization\CH` 或 `Localization\CHN` 备份到安装目录之外。
3. 启动 RTSS，打开 `Setup`（设置）→「用户界面」，选择 `Simplified Chinese`（简体中文），再选择「RivaTunerStatisticsServer 中文版默认皮肤」。应用后重启 RTSS。

RTSS 语言包覆盖属性、工具提示、叠加层编辑器、快捷键和编码器插件，其中保留了旧版 zzz 汉化的部分译文。新版皮肤加入 OSD 的上中、下中、左中、右中四个定位按钮，并将开关状态改为「开／关」。Metro 皮肤由 00pontiac 制作，中文皮肤由 OoOmn 制作。

## 验证方法

### 比较模式验证

按 `SDK\Doc\Localization reference.md` 第 6 节,使用比较模式验证本地化包完整性:

1. 在 `Profiles\MSIAfterburner.cfg` 的 `[Settings]` 节中设置 `Language = CHN`
2. 在程序根目录执行:
   ```
   MSIAfterburner.exe /CL RUS
   ```
3. 程序将生成 `Localization\LocalizationDifferences.log` 差异报告
4. 分析报告中的差异项并处理
5. 验证完成后恢复验证前的配置文件。

### 编码验证

使用以下 PowerShell 脚本验证所有文件编码:

```powershell
$gbk = [System.Text.Encoding]::GetEncoding(936)
$chnRoot = "d:\Portable\MSI Afterburner\Localization\CHN"
$files = Get-ChildItem -Path $chnRoot -Recurse -File
# 检查 BOM、非 GBK 字节、LF-only 行结束符、乱码(??? / 锟斤拷)
# 期望结果:全部为 0
```

### 已知差异说明

与 RUS 参考包比较时,以下差异属正常现象:

- 图标文件不同(`zhcn.ico` 与 `RUS.ico`)
- `°C` 编码差异(GBK `°`=0xA1E3,Windows-1251 `°`=0xB0)导致比较工具假阳性
- RUS 包含的创建者信息条目

## 已知编码陷阱:°C 的双源问题

### 问题根因

软件原文中包含 `°C` 的字符串分布在两个文件中,且编码方式不同:

| 来源文件 | 编码 | `°C` 字节序列 | RTMUI 解码后字符 |
|---|---|---|---|
| `MSIAfterburner.exe` | UTF-16 LE | `B0 00 43 00` | `°C`(`°`=U+00B0) |
| `RTHAL.dll` | ANSI(cp1252) | `B0 43` | `癈`(`癈`=U+7648) |

系统 ACP=936(GBK),RTMUI 用 GBK 解码软件原文。`RTHAL.dll` 中 ANSI 字符串 `°C` 的字节 `B0 43` 在 GBK 中被合并为单个汉字"癈"(U+7648),原本的"C"(0x43)被吃掉。

因此 RTMUI 实际请求的 `#src` 字符串与肉眼看到的软件界面文本不同:

| 软件原文(肉眼) | RTMUI 请求(#src 应写) | 来源 |
|---|---|---|
| `°C` | `癈` | RTHAL.dll ANSI |
| `%d°C` | `%d癈` | RTHAL.dll ANSI |
| `Temperature, °C` | `Temperature, 癈` | RTHAL.dll ANSI |
| `Reference temperature : %d °C` | `Reference temperature : %d 癈` | RTHAL.dll ANSI |
| `°C` | `°C` | exe UTF-16 |
| `%d°C` | `%d°C` | exe UTF-16 |
| `Temperature hysteresis (in °C)` | `Temperature hysteresis (in °C)` | exe UTF-16 |

### 处理规则

- **来自 `RTHAL.dll` ANSI 的 `°C`**:`#src` 写 `癈`(GBK 字节 `B0 43`),`#dst` 写 `°C`(GBK 字节 `A1 E3 43`)
- **来自 `MSIAfterburner.exe` UTF-16 的 `°C`**:`#src` 写 `°C`(GBK 字节 `A1 E3 43`),`#dst` 写 `°C`
- 同时兼容两种来源的文本时，分别保留 `°C` 和 `癈` 两个 `#src`，共用相同的译文。

### 判断 °C 来源的方法

用 PowerShell 脚本搜索两个字节流:

```powershell
$utf16 = [System.Text.Encoding]::Unicode
$cp1252 = [System.Text.Encoding]::GetEncoding(1252)
$exeBytes = [System.IO.File]::ReadAllBytes('MSIAfterburner.exe')
$dllBytes = [System.IO.File]::ReadAllBytes('RTHAL.dll')

$deg = [char]0xB0   # U+00B0
$target = ('Temperature, ' + $deg + 'C')

# exe 搜索 UTF-16 LE(° = B0 00)
$u16 = $utf16.GetBytes($target)
# RTHAL.dll 搜索 ANSI(° = B0,后跟 43 = 'C')
$a1 = $cp1252.GetBytes($target)
```

谁命中就改谁的 `#src`;两边都不命中说明是 RTMUI 内部拼装的单位字符串(如 Internal 中独立的 `°C` / `癈`)。

### CHN 翻译包中所有 °C 条目清单

> 下表列出主要来源。`Temperature, °C` 和 `Temperature hysteresis (in °C)` 在 `Dialogs` 中同时保留两种源文本。

**已改为 `癈`(匹配 RTHAL.dll ANSI):**

| 文件 | 行号 | `#src` 内容 | RTHAL.dll 偏移 |
|---|---|---|---|
| `Translation\MSIAfterburner.exe\Dialogs` | 90 | `Temperature, 癈` | 640464 |
| `Translation\MSIAfterburner.exe\Internal` | 62 | `癈` | (独立单位) |
| `Translation\MSIAfterburner.exe\Internal` | 66 | `%d癈` | (独立单位) |
| `Translation\MSIAfterburner.exe\Internal` | 470 | `Reference temperature : %d 癈` | 661108 |

**保持 `°C`(匹配 exe UTF-16):**

| 文件 | 行号 | `#src` 内容 | exe 偏移 |
|---|---|---|---|
| `Translation\MSIAfterburner.exe\Dialogs` | 108 | `Temperature hysteresis (in °C)` | 752368 |
| `Translation\MSIAfterburner.exe\Internal` | 58 | `°C` | (独立单位) |
| `Translation\MSIAfterburner.exe\StringTable` | 622 | `%d°C` | 816652 |

### 工具陷阱

- **Grep 工具无法搜索 GBK 文件中的 `°`(`A1 E3`)**:会报 `stream did not contain valid UTF-8`
- 必须用 PowerShell + `[System.Text.Encoding]::GetEncoding(936)` 读取,再用 `[char]0xB0`(`°`) / `[char]0x7648`(`癈`)匹配
- PowerShell 5.1 脚本中不可直接写 `°` 或 `癈` 字符(无 BOM 的 UTF-8 脚本会被按 GBK 读取导致乱码),必须用 `[char]0xXXXX` 转义

## 本地化调试

在 `MSIAfterburner.cfg` 中设置 `LocalizationDebugFlags` 可启用调试日志:

| 位 | 说明 |
|---|---|
| `0x00000001` | 启用日志系统,写入 `Localization\Localization.log` |
| `0x00000002` | 不记录正确条目 |
| `0x00000004` | 不记录跳过条目 |
| `0x00000008` | 不记录成功请求 |
| `0x00000010` | 不记录成功请求的源文件信息 |
| `0x00000020` | 不记录失败请求 |
| `0x00000040` | 高亮被 `#dlu` 调整尺寸的控件 |
| `0x00000080` | 在悬浮提示中显示控件信息(类、ID、尺寸) |

## 参考文档

- `SDK\Doc\Localization reference.md` - RTMUI 本地化参考指南 v1.2
