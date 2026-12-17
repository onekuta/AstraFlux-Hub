<div align="center">

<img src="logo/AstraFlux-Logo.png" alt="AstraFlux-HUB Logo" width="110" height="110" />

# AstraFlux-HUB (星流外设控制中心)
### 通用磁轴与电竞外设开源控制中心 · 液态玻璃 2.0 · 8000Hz 超高回报率 · 0.01mm Rapid Trigger · WebHID 纯净直连

**面向磁轴键盘与极速电竞外设打造的第三方现代化桌面控制中枢，支持热插拔即用、毫秒级调校、动态壁纸外观中心、跟随软件自动切板载与全量云端设备库。**

<p align="center">
  <a href="https://github.com/onekuta/AstraFlux-Hub"><img src="https://img.shields.io/badge/WebHID-Direct_Link-0284c7?style=flat-square&logo=google-chrome&logoColor=white" alt="WebHID" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub/releases"><img src="https://img.shields.io/badge/Release-V1.2.0-6366f1?style=flat-square" alt="Release V1.2.0" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub/releases"><img src="https://img.shields.io/badge/Beta-0.26.12.07-f43f5e?style=flat-square" alt="Beta 0.26.12.07" /></a>
  <a href="https://gitee.com/Kutaze/astra-flux-hub"><img src="https://img.shields.io/badge/Gitee-国内更新镜像-c71d23?style=flat-square&logo=gitee&logoColor=white" alt="Gitee" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub"><img src="https://img.shields.io/badge/Platform-Windows_10_%7C_11-00f0ff?style=flat-square&logo=windows&logoColor=black" alt="Platform" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub"><img src="https://img.shields.io/badge/Devices-638%2B_Supported-0ea5e9?style=flat-square" alt="638+ Devices" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub"><img src="https://img.shields.io/badge/Polling_Rate-Up_to_8000Hz-8b5cf6?style=flat-square" alt="8000Hz" /></a>
  <a href="https://github.com/onekuta/AstraFlux-Hub"><img src="https://img.shields.io/badge/Rapid_Trigger-0.01mm_Precision-f59e0b?style=flat-square" alt="0.01mm" /></a>
  <a href="https://qm.qq.com/cgi-bin/qm/qr?k=7RG3iDSoQvmEPAic1ZzNYVLRObp4GZOK&jump_from=webapi&authKey=Xlf2ahwjHImCM02F6DctGvq6spka6sqGE3qLI/msv6ZsqKgaiOh5ol1IHVI0LmBI" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/QQ群-1131310645-12b7f5?style=flat-square&logo=tencent-qq&logoColor=white" alt="QQ群: 1131310645" /></a>
</p>

<p align="center">
  <a href="https://github.com/onekuta/AstraFlux-Hub/releases" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/GitHub_Releases-获取_V1.2.0_正式版-24292e?style=for-the-badge&logo=github" alt="GitHub Releases" height="36" />
  </a>
  &nbsp;&nbsp;
  <a href="https://gitee.com/Kutaze/astra-flux-hub/releases" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Gitee_Releases-国内极速秒下-c71d23?style=for-the-badge&logo=gitee" alt="Gitee Releases" height="36" />
  </a>
  &nbsp;&nbsp;
  <a href="https://qm.qq.com/cgi-bin/qm/qr?k=7RG3iDSoQvmEPAic1ZzNYVLRObp4GZOK&jump_from=webapi&authKey=Xlf2ahwjHImCM02F6DctGvq6spka6sqGE3qLI/msv6ZsqKgaiOh5ol1IHVI0LmBI" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/QQ交流群-1131310645-12b7f5?style=for-the-badge&logo=tencent-qq&logoColor=white" alt="QQ交流群" height="36" />
  </a>
  &nbsp;&nbsp;
  <a href="#赞赏与支持-sponsorship">
    <img src="https://img.shields.io/badge/赞赏支持-一分钱也是爱-ff69b4?style=for-the-badge" alt="赞赏支持" height="36" />
  </a>
</p>

<p align="center">
  <b>简体中文</b> · 
  <a href="#多语言简介--multilingual-overview">English</a>
</p>

<p align="center">
  <a href="#软件界面展示-ui-showcase">界面预览</a> · 
  <a href="#多语言简介--multilingual-overview">多语言简介</a> · 
  <a href="#核心特性-core-features">核心特性</a> · 
  <a href="#硬件矩阵与认证清单">硬件矩阵</a> · 
  <a href="#安装与下载-download">安装与下载</a> · 
  <a href="#云端-ota-热更新架构">云端 OTA</a> · 
  <a href="#安全与硬件真实性铁律">硬件铁律</a> · 
  <a href="#更新日志-changelog">更新日志</a> · 
  <a href="#社区交流与反馈-community--support">交流反馈</a> · 
  <a href="#赞赏与支持-sponsorship">赞赏支持</a> · 
  <a href="#开发者指南">开发者指南</a>
</p>

</div>

---

## 软件界面展示 (UI Showcase)

> 全新 **V1.2.0** 全面重塑视觉与交互：默认首开即享 **浅色液态玻璃 2.0（WebGL 光学折射）+ 晨雾极光码动态画布**，深色模式自动切换 **曜石极客流**，并焕新纯双色胶囊品牌 Logo。

<div align="center">
  <img src="docs/assets/preview-trigger.png" alt="AstraFlux-HUB V1.2.0 触发与 RT 主界面" width="96%" />
  <br/>
  <sub><b>触发配置主界面（浅色液态玻璃 2.0）</b> · 0.01mm AP / Rapid Trigger 实时行程标定、轴体预览与高性能模式</sub>
</div>

<br/>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/preview-home.png" alt="设备主页与独立更新提醒" width="100%" /><br/>
      <sub><b>设备主页</b> · 浅色液态玻璃 2.0 + 晨雾极光码动态壁纸与独立更新提示</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/preview-appearance.png" alt="HUB 外观与动态壁纸中心" width="100%" /><br/>
      <sub><b>HUB 外观与壁纸中心</b> · 三大材质风格、5 套主题与 22 套动态/视频壁纸</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/preview-lighting.png" alt="RGB 全键灯效与 2D 调色盘" width="100%" /><br/>
      <sub><b>灯光配置</b> · 全键实时 RGB 预览、精修 2D HSV 调色盘与 L1~L20 预设灯效</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/preview-performance.png" alt="性能配置与 RT 稳定性" width="100%" /><br/>
      <sub><b>性能配置</b> · 8000Hz 回报率、RT 稳定性 1~15 级与自适应动态校准 2.0</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/assets/preview-dark.png" alt="深色液态玻璃 2.0 曜石极客流" width="92%" /><br/>
      <sub><b>深色模式（曜石极客流）</b> · 深浅双色独立动态壁纸无缝切换，电竞暗场沉浸调校</sub>
    </td>
  </tr>
</table>

---

## 多语言简介 / Multilingual Overview

- **简体中文**：AstraFlux-HUB 是一款面向磁轴键盘与电竞外设的第三方现代化桌面控制中枢。采用 WebHID 纯净直连、突破 8000Hz 真实回报率与 0.125ms 极低输入延迟，集成了 **液态玻璃 2.0 光学界面、22 套动态壁纸与本地视频壁纸库、Rust 原生跟随软件自动切板载引擎、无焦桌面通知与全屏防挤出 OSD**，全面赋能 0.01mm 级 Rapid Trigger 动态行程调校、SOCD 急停、DKS、混轴设置与 638+ 款外设云端热适配。
- **English**: AstraFlux-HUB is a next-generation open-source desktop control center for magnetic axis keyboards and competitive gaming peripherals. Built with pure WebHID direct link, true 8000Hz polling rate (0.125ms latency), **Liquid Glass 2.0 optics, 22 dynamic WebGL/Canvas/SVG + local MP4/WebM wallpapers, a lightweight Rust auto-profile switcher, focus-safe OSD notifications**, 0.01mm Rapid Trigger, SOCD, DKS, mixed switch profiling, and instant cloud OTA sync across 638+ devices.

---

## 核心特性 (Core Features)

| 核心特性 | 技术亮点与优势 | 用户价值 |
| :--- | :--- | :--- |
| **液态玻璃 2.0 & HUB 外观中心** | 超椭圆（Squircle）设计语言，支持 **液态玻璃 2.0 / 纯净实色 / 紧凑专业** 三大材质、5 套内置主题、多字体枚举与 `.af-theme.json` 导入导出 | 告别粗糙公版驱动界面，兼顾高质感光学通透与极致省资源模式 |
| **22 套动态壁纸 + 本地视频壁纸** | 内置 WebGL 光学折射、Canvas 代码涟漪、SVG 流体玻璃壁纸；支持导入本地图片与 MP4/WebM/MOV/OGV 视频壁纸，后台自动休眠省电 | 深浅模式独立壁纸随心搭配，高颜值零性能负担 |
| **跟随软件自动切板载（Rust 引擎）** | 内置超轻量 Rust 原生前台监测进程（`astraflux-watcher.exe`），切入指定游戏/应用秒级切换对应板载槽位并支持桌面自动回退 | 进 FPS 自动切 0.02mm 急停方案，切回桌面秒变办公打字手感 |
| **无焦液态玻璃通知 & 全屏 OSD** | 自研右下角堆叠通知卡与底部居中 Caps/Num/Scroll 锁定键 OSD，支持 DirectX 独占全屏与 4:3 拉伸游戏防挤出保护 | 游戏全屏切槽/切大小写不抢焦点、不弹窗切屏 |
| **8000Hz 回报率 & 0.01mm RT** | 硬件级真实 8KHz（0.125ms）吞吐，支持 0.01mm AP/RP 标定、RT 稳定性 1~15 级档位（关闭零介入）与 0.10mm 隐藏式防误触死区 | 瓦罗兰特 / CS2 急停拉枪快人一步，稳准兼备 |
| **全键校准聚焦引导 & 防卡死保险丝** | 轴体校准升级毛玻璃聚焦飞移引导，内置「紧急退出校准 / 恢复按键输入」保险丝与 HID 超时熔断，配置切换与物理轴体彻底解耦 | 切换配置绝不篡改轴体电气标定，误操作随时一键救回 |
| **RGB 全键矩阵 & 精修 2D 调色盘** | 全键独立 RGB 实时预览、主键盘/装饰灯分区控制、空格 5 灯独立编辑（含分裂空格适配）与 20 套板载预设灯效 | 灯光效果所见即所得，单键涂色精准顺手 |
| **专业电竞高级按键矩阵** | 深度集成 SOCD 急停（支持清空至 0 组）、DKS 四段行程、MT 双模瞬态、MPT 多段行程与 FN 层 Pass-Through 穿透键 | 硬件板载参数直写，合规电竞高级键随身携带 |
| **独立更新提醒 & 双轨云端 OTA** | 顶栏独立更新胶囊支持悬浮简写日志与浮窗内一键直更新（零后台偷跑下载）；638+ 款设备与轴体数据库分离热更新 | 买新键盘无需重装软件，轻量检查省流量 |
| **深度三语无感热切换** | 简体中文、English、日本語 1900+ 词条三语严格对齐，实时动态切换无须重启 | 完整国际化体验，附带 Fallback 容错保护 |
| **独立 PCB 适配探针 (v1.7.0)** | 独立工具 `AstraFlux-HUB键盘适配探针.exe`，只读采集矩阵/灯珠/轴体指纹并精准屏蔽鼠标与耳机外设 | 免抓包自助建库，社区快速点亮新客制化键盘 |

---

## 硬件矩阵与认证清单

本项目已内置 **638+ 款** 外设硬件档案，并对主流星闪方案磁轴键盘及客制化 PCB 展开深度真机适配与协议测试：

| 硬件型号 / PCB 方案 | 连接模式 | 回报率能力 | 轴体库生态 | 适配认证状态 |
| :--- | :--- | :--- | :--- | :--- |
| **Su66 Max / SU75 Ultra** | USB 极速有线 | **8000Hz** | 66 键分裂空格 / 75 配列全量认证轴体 | **官方深度认证** |
| **ES68** 旗舰磁轴键盘 | USB 极速有线 | **8000Hz** | 磁玉 Pro / 磁琥珀等全量认证 | **官方深度认证** |
| **AE64-MAX** 客制化配列 | USB 极速有线 | **8000Hz** | 75 款认证轴体白名单 / V3 真实电气参数 | **官方深度认证** |
| **DV63 / SF60** 客制化磁轴 | USB 极速有线 | **8000Hz** | 专属磁轴参数库（支持多配列自适应） | **官方深度认证** |
| **八宝 80 HE** (无缺工作室方案) | USB 极速有线 | **8000Hz** | 八宝专属认证轴体生态库 | **官方深度认证** |
| **AE61 Pro / AE68 Pro** | USB 极速有线 | **8000Hz** | 专属 61 / 68 配列出厂参数库 | **官方深度认证** |
| **客制化方案键盘 / 未录入方案** | USB / WebHID | **8000Hz** 封顶安全值 | 规范标注为「客制化方案」，支持通用磁轴 | **云端 OTA 持续更新** |

> 更多第三方客制化外设正通过社区探针不断扩充中，用户在设置页点击「综合检测两项更新」即可无感获取最新适配。

---

## 安装与下载 (Download)

> **版本发布管理声明**：  
> 所有正式版本发布均统一托管发布至 **Releases** 页面。每一次正式版均经由 Beta 测试版实机联调与开发者验收后转正发布，请优先下载经过完整校验的正式版安装包。

### 1. 下载通道快速跳转

| 分发通道 | 适用网络环境 | 下载链接 | 说明 |
| :--- | :--- | :--- | :--- |
| **GitHub Releases** | 国际 / 全球网络 (代码主干) | [跳转 GitHub Releases 页面](https://github.com/onekuta/AstraFlux-Hub/releases) | 完整发布包、更新说明与历史归档 |
| **国内高速 CDN 直链 (V1.2.0 正式版)** | 国内网络 (极速免代理直连) | [直接下载 V1.2.0 正式版安装包](https://ghfast.top/https://github.com/onekuta/AstraFlux-Hub/releases/download/v1.2.0/AstraFlux-HUB_Setup_v1.2.0.exe) | 基于 GitHub Release 专线 CDN 加速，推荐下载 |
| **国内高速 CDN 直链 (Beta 抢先版)** | 国内网络 (极速免代理直连) | [直接下载 Beta0.26.12.07 安装包](https://ghfast.top/https://github.com/onekuta/AstraFlux-Hub/releases/download/beta0.26.12.07/AstraFlux-HUB_Setup_beta0.26.12.07.exe) | 与 V1.2.0 同源构建码 `26.12.07` 测试通道包 |

### 2. 发布包资产清单

> **标准三文件封包规范**：发布包存放于 `installers/release/V<Version>/` 与 `installers/beta/<Version>/` 独立目录中，包含 `更新日志.md`、Inno Setup 安装向导 `.exe` 及云端清单 `manifest.json`。

| 文件名 | 分发类型 | 文件大小 | SHA-256 校验哈希 |
| :--- | :--- | :--- | :--- |
| **`AstraFlux-HUB_Setup_v1.2.0.exe`** | 推荐 Inno Setup 官方向导 (**最新 V1.2.0 正式版**) | 94.49 MB | `ece60315beca2554f6293f3a90b5b46e053900a966eabe755166f37857b2e3b8` |
| **`AstraFlux-HUB_Setup_beta0.26.12.07.exe`** | Inno Setup 体验向导 (**最新 Beta 0.26.12.07 版**) | 94.50 MB | `70927fd891455265458dd2baa05726068493abf91a21d97b495b4d5cfd8b7b0d` |
| **`AstraFlux-HUB_Setup_v1.1.7.exe`** | 历史版本向导 (V1.1.7) | 94.61 MB | `8443bdff53830f69ceda33ef993742df7b4ce0cc8e282b765c2ae2d93afd47d4` |
| **`AstraFlux-HUB_Setup_beta0.26.11.01.2.exe`** | 历史体验向导 (Beta 0.26.11.01.2) | 94.12 MB | `117bbd8842cbf38327ef6a022999398a68ed8ac1584cc95e8c4c08e33129946a` |
| **`AstraFlux-HUB_Setup_v1.1.4.exe`** | 历史版本向导 (V1.1.4) | 93.95 MB | `21a8c1af2d9591da6d1b1f0841645219f853a17073cf1e9aeafc4fd8ae8013de` |
| **`AstraFlux-HUB_Setup_v1.1.3.exe`** | 历史版本向导 (V1.1.3) | 93.50 MB | `bc371c234caa4e2fb104b3a38ff1dd3dcd6edfb185691016f2ea90d44260b5f9` |
| **`AstraFlux-HUB_Setup_v1.1.2.exe`** | 历史版本向导 (V1.1.2) | 93.49 MB | `b62fea864d81fee05d4c30fe0240735026a8d4c9f3019fbaf79af1dc08dc3cfb` |

* **便携版与绿色免安装**：安装向导内嵌完整免安装环境，亦可直接使用仓库中的 `软件本体/` 目录运行，纯绿色免安装。

---

## 云端 OTA 热更新架构

AstraFlux-HUB 采用现代化的**多轨分离 OTA 架构**，既保证了客户端的安全无特权，又赋能了客制化外设的高速迭代：

```mermaid
flowchart LR
    A["开发者 DevLab / 探针"] -->|"导出 .spkdb"| B["外设发布助手"]
    B -->|"自动化打包"| C["dist 产物"]
    C -->|"Git Push / API"| D[("GitHub 开源主干")]
    D -->|"自动双向同步"| E[("Gitee 国内更新渠道")]
    E -->|"只读 HTTP GET"| F["客户端 OTA 检查"]
    F -->|"无感热加载"| G["即时点亮新客制化键盘"]
```

- **客户端绝无写入权限**：客户端仅发起公开只读 HTTP GET，绝不存储任何写入 Token，杜绝安全隐患。
- **物理隔离体系配置直链**：
  - 外设适配库直链：`https://gitee.com/Kutaze/astra-flux-hub/raw/main/database/manifest.json`
  - 正式版软件更新直链：`https://gitee.com/Kutaze/astra-flux-hub/raw/main/software/manifest.json`
  - Beta 测试版软件更新直链：`https://gitee.com/Kutaze/astra-flux-hub/raw/main/software(beta)/manifest.json`

---

## 安全与硬件真实性铁律

> **所有二次开发者与社区贡献者必须严格遵循以下硬件安全红线**：

1. **纯净 USB 有线纯粹性**：当前已认证纯有线机型（ES68 / AE64-MAX / DV63 / Su66 Max / 八宝80 HE 等）内部无锂电池，**严禁**在 UI 中渲染虚假电量百分比或无线假状态。
2. **杜绝假开关与伪功能**：严禁在界面中放置未实际下发硬件协议的假开关或虚构参数；所有展示项必须与硬件寄存器真实对齐。
3. **杜绝虚假品牌套用**：严禁对未真实入库的设备随意冠以第三方商业品牌名；没有专属独立配置文件的方案一律规范标定为「客制化方案 / 客制化方案键盘」。
4. **高级按键允许全部清空**：支持用户逐条删除或一键清空至 0 组，**严禁**弹出拦截弹窗强制保留。
5. **弹窗防御规约**：禁绝原生浏览器 `alert()` / `confirm()` 阻塞式弹窗，全软件统一采用自研 `useToast()` 与无焦液态玻璃桌面通知。
6. **硬件真实坐标隔离**：硬件底层的矩阵引脚与视觉显示坐标严格隔离，写入硬件后遵循 `GFSParamSave` 固化协议。

---

## 更新日志 (Changelog)

> **同步说明**：主页更新日志同步跟随 [GitHub Releases](https://github.com/onekuta/AstraFlux-Hub/releases) / [Gitee Releases](https://gitee.com/Kutaze/astra-flux-hub/releases) 进行维护与归档。

<details open>
<summary><b>点击展开 / 折叠版本更新日志 (Changelog Archive)</b></summary>
<br/>

### [V1.2.0] - 2026-12-07（构建码 `26.12.07` · 重大里程碑更新）
* **`[UI 重塑 & HUB 外观中心]`**：全面升级超椭圆语言与 **液态玻璃 2.0（WebGL 光学折射）/ Solid Clean 纯净实色 / Compact Pro 紧凑专业** 三大材质风格；新增 5 套内置主题方案（`Bento Studio`、`ROG 20周年黑金机甲`、`Midnight Slate`、`Graphite Pro`、`Warm Paper`）、多字体与主题 JSON 导入导出；首装默认即享浅色液态玻璃 2.0 + 晨雾极光码动态壁纸，并全面焕新无高光纯双色胶囊品牌 Logo。
* **`[动态壁纸与本地视频壁纸库]`**：内置 **22 套原创动态壁纸**（WebGL 光学折射、WebGL Logo、Canvas 代码涟漪、SVG 流体玻璃），支持导入本地图片与 MP4 / WebM / MOV / OGV 动态视频壁纸、深浅模式独立壁纸及后台省电休眠。
* **`[跟随软件自动切板载]`**：新增独立轻量 Rust 原生前台窗口监测引擎（`astraflux-watcher.exe`），切入指定游戏/软件秒级切换对应板载槽位，支持一键扫描已安装软件、桌面自动回退与顶栏快捷胶囊控制。
* **`[自研通知引擎 & 物理动效系统]`**：新增无焦液态玻璃桌面通知卡与 Caps/Num/Scroll Lock 锁定键 OSD（支持 DirectX 独占全屏与 4:3 拉伸防挤出）；升级侧边栏液态滑块、Modal Origin 缩放展开、刻度滑块跟手气泡与全软件双向安全三角（Safe Polygon）悬停交互。
* **`[独立主页更新提醒]`**：拆分为独立顶栏更新胶囊按钮，悬浮展示简写更新日志并可浮窗内一键直更新，点击本体跳转完整更新页；默认开启且零后台静默下载安装包。
* **`[校准、稳定性与探针升级]`**：轴体校准升级毛玻璃聚焦飞移引导与防卡死保险丝；RT 稳定性 1~15 级详细参数 Tip（关闭零介入）与 0.10mm 隐藏式防误触保底死区；独立探针升级为 **AstraFlux-HUB 键盘适配探针 v1.7.0** 并精准过滤非键盘外设。
* **`[界面精修与底层修复]`**：修复灯光 2D 调色盘边框断层与高度溢出、色相滑块两端截断；清理死区页假开关；清理 8 组重复设备库档案并新增导入去重冲突检测；修复 Win 键锁定实测矩阵、OTA 落盘竞态与切设备偏好串写。

### [V1.1.7] - 2026-11-01
* **`[机型适配]`**：新增 66 键分裂空格（Su66 Max）与 SF60 等机型支持：分裂空格可在「整空格 / 拆分空格」间切换，空格五灯独立可控。
* **`[轴体库]`**：取消内置品牌轴体库，改为以机型配置文件为准；无配置文件的键盘默认展示全轴体库并给出提示；修复江湾库里南轴品牌与行程显示异常。
* **`[多语言 & 更新中心]`**：补全空格布局、硬件校准、快捷指令、更新中心等英文与日文文案；修复同版本重打包误报更新的问题，改为读取真实构建码判定。
* **`[界面优化]`**：修复键帽文字对比度、空格灯珠圆角、设备卡片排版等多处显示问题。

### [V1.1.4] - 2026-10-26
* **`[问题修复]`**：修复狂暴/高性能模式重启重置、选键反向冲刷覆盖、多选数值连锁篡改；实现配置切换与物理轴体解耦；重构配置 100% 完整导入导出；校准系统三状态重构；方向键轴体与高级键原理卡片修复；槽位切换防抖与通信超时熔断。
* **`[新特性]`**：全配列轴体标识主题色统一、杜绝虚假品牌套用、开源项目纯净化、三语无感热切换、FN 层 Pass-Through 穿透键、双数据库 OTA 分离架构。

### [V1.1.3] - 2026-10-23
* **`[新特性]`**：全软件三语国际化支持（简体中文 / English / 日本語）、自定义下拉框（CustomSelect）、数据库更新日志动态展示与 Inno Setup 6 LZMA2 压缩向导。

### [V1.1.0 ~ V1.1.2] - 2026-10-21
* **`[里程碑]`**：确立 `V1.1.x` 版本规范、双轨目录隔离（`database/` 与 `software/`）、GitHub + Gitee 双端同步、QQ 官方技术交流群入口与本地纯净零隐私上传架构。

</details>

---

## 社区交流与反馈 (Community & Support)

欢迎广大外设玩家、电竞极客与客制化键盘创作者加入社区交流群！无论是日常使用疑问、磁轴手感与 RT 调校参数分享，还是新硬件 PCB 适配探针采集，均可入群深入探讨。

<div align="center">

| 社区交流群 | 群号 | 一键跳转与加群组件 |
| :---: | :---: | :---: |
| **AstraFlux-HUB 反馈交流** | **`1131310645`** | <a target="_blank" href="https://qm.qq.com/cgi-bin/qm/qr?k=7RG3iDSoQvmEPAic1ZzNYVLRObp4GZOK&jump_from=webapi&authKey=Xlf2ahwjHImCM02F6DctGvq6spka6sqGE3qLI/msv6ZsqKgaiOh5ol1IHVI0LmBI"><img border="0" src="https://pub.idqqimg.com/wpa/images/group.png" alt="AstraFlux-HUB反馈交流" title="点击一键唤起 QQ 加群"></a><br/><br/>[点击直接唤起 QQ 加群 (1131310645)](https://qm.qq.com/cgi-bin/qm/qr?k=7RG3iDSoQvmEPAic1ZzNYVLRObp4GZOK&jump_from=webapi&authKey=Xlf2ahwjHImCM02F6DctGvq6spka6sqGE3qLI/msv6ZsqKgaiOh5ol1IHVI0LmBI) |

</div>

> **进群交流须知**：  
> 1. 如遇到未识别的磁轴键盘，可使用根目录下 `pcb-probe/AstraFlux-HUB键盘适配探针.exe` 采集设备适配文件后在群内发送给开发者；  
> 2. 请遵守社区文明公约，文明交流，严禁发布商业广告与不良虚假内容。

---

## 赞赏与支持 (Sponsorship)

如果 **AstraFlux-HUB** 为你的磁轴键盘和电竞体验带来了便利与极致性能提升，欢迎通过以下渠道为作者提供支持与赞赏！你的每一份心意都是驱动项目持续演进与适配更多客制化 PCB 的源动力。

<div align="center">

| 微信赞赏 (WeChat Pay) | 爱发电 (Afdian) |
| :---: | :---: |
| <img src="logo/wechat_sponsor.png" alt="微信赞赏码" width="220" /> | <br/><br/>**爱发电平台维护中**<br/><br/><i>（主页正在维护升级中，暂未开放跳转，敬请期待）</i><br/><br/> |
| **一分钱也是爱 · 乐禾泽** | 感谢您的理解与耐心等待 |

</div>

> **特别说明**：本项目为纯粹的开源非盈利社区项目，无需购买任何激活码。官方交流渠道仅为上述 **QQ 交流群 (1131310645)** 与 GitHub Issues，未设立 Discord 社区，请注意甄别，谨防任何冒充官方人员索要费用的虚假信息。

---

## Star History

<div align="center">
  <a href="https://star-history.com/#onekuta/AstraFlux-Hub&Date" target="_blank" rel="noopener noreferrer">
    <img src="https://api.star-history.com/svg?repos=onekuta/AstraFlux-Hub&type=Date" alt="Star History Chart" />
  </a>
</div>

---

## 开发者指南

### 1. 启动与日常调试
```bash
# 进入源码目录
cd source

# 启动前端开发调试（浏览器内调 UI）
npm run dev

# 启动 Electron 真机联合调试
env -u ELECTRON_RUN_AS_NODE npx electron --no-sandbox --disable-gpu --disable-software-rasterizer electron/main.js
```

### 2. 生产构建与安装包封装
```bash
cd source

# 1. 编译前端生产静态文件 -> dist/
npm run build

# 2. 原地热更新双通道 app.asar 与 PE 版本/图标元数据
node repack.js

# 3. 封装正式版三件套 (Inno Setup 6 -> installers/release/V1.2.0/)
node tools/package-release.cjs

# 4. 封装 Beta 测试版三件套 (Inno Setup 6 -> installers/beta/beta0.26.12.07/)
node tools/package-release.cjs --beta
```

---

## 鸣谢与生态致敬 (Special Thanks)

AstraFlux-HUB 的诞生离不开开源社区与技术先锋者的无私分享。在此特别感谢以下项目与团队提供的协议探索、视觉光学参考与工程技术支撑：

* **协议与视觉光学参考**：
  * **[sparklinkplayjoy / keyboard-docs](https://github.com/sparklinkplayjoy/keyboard-docs)**：星闪外设 SDK 键盘标准协议文档与 API 规范参考，极大加速了本项目在底层 WebHID / 标准 HID 键值矩阵解析与指令下发方面的工程化实现（官方在线文档：[键盘 SDK 文档 \| 星闪悦动 (keyboardv2)](https://sparklinkplayjoy.github.io/keyboard-docs/keyboardv2/)）。
  * **[Duoasa / QuotaView](https://github.com/Duoasa/QuotaView)**（[quotaview.app](https://quotaview.app/)）：为本项目 V1.2.0 液态玻璃 2.0（9-Slice 超椭圆透镜折射模型、Snell 弯月面曲率位移与低浊度镜面光学表现）提供了重要的视觉与光学实现灵感。
* **前端、桌面底层与构建工具链**：
  * [React 19](https://react.dev/) & [Vite 8](https://vitejs.dev/) - 现代化极致流畅的电竞响应式界面渲染
  * [Electron](https://www.electronjs.org/) & [Rust](https://www.rust-lang.org/) - 跨平台硬件直连与低开销原生窗口监测
  * [Tailwind CSS v4](https://tailwindcss.com/) & [Lucide Icons](https://lucide.dev/) - 液态玻璃光学视觉与交互图标系统
  * [Inno Setup 6](https://jrsoftware.org/isinfo.php) - Windows 现代安装向导构建与 LZMA2 压缩引擎
  * [@electron/asar](https://github.com/electron/asar) & [electron/rcedit](https://github.com/electron/rcedit) - 桌面端资源封包与 Windows EXE 版本/图标元数据同步
* **开源字体与辅助校验生态**：
  * 字体资产：[思源黑体 (Noto Sans SC)](https://github.com/notofonts/noto-cjk)（OFL-1.1）、[JetBrains Mono](https://www.jetbrains.com/lp/mono/)（OFL-1.1）、[得意黑 (Smiley Sans)](https://github.com/atelier-anchor/smiley-sans)（OFL-1.1）、庞门正道标题体（免费商用）
  * 在线外设测试：[KeyCheck](https://keycheck.online/) - 应用设置页内嵌的在线全键触发与无冲校验工具入口

---

## 免责声明与开源协议 (License & Disclaimer)

### 1. 开源协议
本项目源码完全基于 [MIT License](./LICENSE) 协议开源，允许自由使用、修改与衍生分发。

### 2. 免责与商标声明
1. **第三方属性**：本项目为第三方开源驱动控制中心，由开源社区爱好者独立研发与维护，与华为技术有限公司、星闪联盟 (NearLink / SparkLink Alliance) 或任何商业键盘品牌方均无官方隶属、合作雇佣或商业授权关系。
2. **商标权属**："NearLink"、"星闪"、各外设品牌名称及相关图形标识为各自所有者的注册商标或专属权利，文内引用仅用于硬件型号识别与客观兼容性陈述。
3. **硬件安全性**：软件已实施严格的参数边界保护（如回报率安全上限、死区安全防撞红线等），但对于用户自行刷写第三方非官方固件、超频改装、或极端电压扰动引发的物理损坏，作者及社区贡献者概不承担任何法律连带责任。请始终在官方额定规格内合理调校设备。

<div align="center">
  <p>Crafted by <a href="https://github.com/onekuta">Kutaze</a> and the Open Source Gaming Community.</p>
</div>
