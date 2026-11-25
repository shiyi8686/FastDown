# IDM平替下载器·全网视频下载器·快下FastDown · Windows 全能下载器

**简体中文** | [English](README.en.md)

> **IDM 的免费替代**：[直链多线程](#-直链--普通文件)、[磁力 / BT](#-磁力--bt)、[视频音频解析](#-视频--音频)、[字幕下载](#-视频--音频)，
> 一个客户端全搞定。内置 **yt-dlp / ffmpeg / aria2c**，不装环境、下载解压即用。

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4)
![Type](https://img.shields.io/badge/type-download%20manager-2E7D32)
![IDM](https://img.shields.io/badge/IDM-alternative-C62828)
![Price](https://img.shields.io/badge/price-free-success)

> 本仓库只放**发布包、视频教程与使用说明**，不含源码。

---

## ✨ 一个软件，四件事

| 你会用到的场景 | 快下怎么做 |
|---|---|
| 下载普通文件（zip / exe / iso / pdf…） | 粘贴直链即下，**多线程分块加速 + 断点续传** |
| 磁力链接 / .torrent 种子 | 内置 BT 引擎自动常驻**做种提速**，先弹文件清单再勾选下载 |
| 网页里的视频、音频、字幕 | 悬浮条一键嗅探，**4K~480P 任选**、可只下 MP3、字幕可多选 |
| 整个页面/主页/合集要批量 | B站合集、YouTube 播放列表、抖音博主主页……一次勾选全部推队列 |

## 🚀 核心特色

- **悬浮条嗅探**：打开视频页右上角出现「⬇ 快下」，自动跟随当前视频，列出真实文件名 + 分辨率 + 大小
- **本页资源面板**：按 图片 / 视频 / 音频 / 字幕 / 歌词 / 文档 / 磁力种子 分类，可按大小、分辨率、格式筛选后批量送下载
- **浏览器接管**：网页里的磁力链接、`.torrent`、直链文件点一下就自动交给快下，不用复制粘贴
- **画质与音轨**：4K ~ 480P 可选，只下音频出 MP3；音轨自动优选 AAC，杜绝「有画面没声音」
- **字幕导出**：字幕多选下载，还可同时导出 `.lrc` 歌词文件
- **全自动代理**：境外站点自动识别走系统代理，国内站直连，不用手动切换
- **任务持久化**：关掉软件重启任务还在，支持右键重试、打开所在文件夹
- **多语言界面**：简体中文 / 繁體中文 / English，内置 简洁 / 暗黑 / 赛博 / 科技 / 可爱粉 五款皮肤

## 🌐 支持的站点（主流站点）

- **国内**：B站、抖音、快手、微博、小红书、西瓜视频、腾讯视频、优酷、爱奇艺、AcFun、芒果TV
- **国外**：YouTube、X（推特）、TikTok、Instagram、Facebook、Vimeo、Dailymotion、Twitch
- **音乐**：网易云音乐、QQ音乐、酷狗、酷我
- **其它**：磁力 / BT 链接、`.torrent` 种子、mp4 / m3u8 直链、任意文件直链、央视频道节目

> 站点非常多，个别站点若不能自动解析，用「网页悬浮条」或「本页资源分类面板」照样能下。

## ⬇️ 下载

到 [**Releases**](../../releases/latest) 页面下载最新版：

| 文件 | 说明 |
|---|---|
| `FastDown_v6.1_Setup_win64.zip` | 安装版（安装向导 + 主程序 + 浏览器扩展 + 使用手册） |
| `FastDown_v6.1_Tutorial_zh.mp4` | 6 分钟视频教程（中文语音 + 中文字幕） |

解压后双击 `FastDown_Setup.exe`。**`FastDown` 文件夹必须和 `FastDown_Setup.exe` 放在一起**，安装程序要从里面复制文件。

**系统要求**：Windows 10 / 11（64 位）。无需管理员权限即可运行；装到 `Program Files` 时才需要管理员。

## 🎬 视频教程（6 分钟，在线看）

[![点封面即可在线观看 →](https://i2.hdslb.com/bfs/archive/fed70cd3600d03e611ded26ae179c3d059a77041.jpg@1280w.jpg)](https://www.bilibili.com/video/BV16qn96uEDi)

▶ **点上方封面直接在线播放**（B 站，6 分钟，中文字幕）

- 想离线看：下载 [`FastDown_v6.1_Tutorial_zh.mp4`](https://github.com/shiyi8686/FastDown/releases/download/v6.1/FastDown_v6.1_Tutorial_zh.mp4)（259 MB）
- 字幕文件：[中文](https://github.com/shiyi8686/FastDown/releases/download/v6.1/FastDown_v6.1_Tutorial_zh.srt) · [English](https://github.com/shiyi8686/FastDown/releases/download/v6.1/FastDown_v6.1_Tutorial_en.srt)

> 不想看视频也行，下面「怎么用」5 步就是全部核心操作，装完 3 分钟能上手。

## 🔧 安装步骤

1. 解压 zip，双击 `FastDown_Setup.exe`
2. 选择安装位置 → 下一步 → 完成（可勾选「创建桌面快捷方式」「开机自动启动」）
3. 启动「快下FastDown」，客户端会监听本机 `127.0.0.1:18586` 供浏览器扩展调用
4. 装浏览器扩展（**三选一，只装一个**，重复装会出现多条悬浮条）：

   | 浏览器 | 操作 |
   |---|---|
   | Chrome | `chrome://extensions` → 打开「开发者模式」→「加载已解压的扩展程序」→ 选安装目录下 `浏览器扩展\Chrome(谷歌浏览器)` |
   | Edge | `edge://extensions` → 打开「开发人员模式」→「加载解压缩的扩展」→ 选 `浏览器扩展\Edge(微软浏览器)` |
   | 360 浏览器 | 扩展管理 → 开发者模式 → 加载已解压 `浏览器扩展\360浏览器` |

5. 打开任意视频页，右上角出现「⬇ 快下」悬浮条即装好

> Chrome 137 以后直接拖 `.crx` 会提示「未列在 Chrome 应用商店」并**默认停用**，需要手动把开关拨开；用「加载已解压」更省事。

## 📖 怎么用

1. **粘贴下载（最常用）**：复制视频/文件链接 → 粘到主窗口顶部输入框 → 点「添加任务」→ 选画质
2. **悬浮条**：视频页右上角点「⬇ 快下」，自动嗅探本页视频，勾选画质直接下
3. **本页资源面板**：点扩展图标，按类型勾选整页资源批量下载
4. **磁力 / BT**：粘贴 `magnet:` 或点「🧲 打开种子」选本地 `.torrent`
5. **批量**：B站合集 / 收藏夹 / 博主主页、YouTube 播放列表 / 频道、TikTok 主页，粘贴后弹列表勾选

## ❓ 常见问题

**悬浮条显示「连不上客户端」**
先启动「快下FastDown」桌面客户端（它占用 `127.0.0.1:18586`）。若客户端已在运行仍报错，关掉重开一次。

**点了下载没反应 / 任务 0%**
多为链接需要登录或已失效。可在「设置」里导入浏览器 Cookie，或回原网页重新复制最新链接。

**YouTube / TikTok 慢或失败**
软件会自动走代理，请确保代理软件已开启并换一个非机房节点。

**分类面板里视频/音频是空的**
这类资源边播边加载，先在网页里播放几秒再点扩展图标。

**普通文件直链会弹画质选择框吗**
不会。`.zip` / `.exe` / `.pdf` 等自动按文件类型直下，不走视频解析。

## 🆕 更新日志

### v6.1（2026-10-28）
- 修复：Chrome 下扩展报 `background.scripts requires manifest version of 2 or lower`（manifest 按浏览器分叉）
- 修复：Chrome 下内容脚本直连 `127.0.0.1` 被页面 CSP 拦截，导致悬浮条「连不上客户端」（改由后台代发）
- 修复：点击 GitHub Releases 等**相对路径**下载链接时任务 0% 失败（`unknown url type`）
- 修复：B 站页面报「不支持的链接格式」（地址归一化 + 自动重试）
- 改进：解析失败时面板显示「解析对象」，便于排查

## 🔒 校验

每个 Release 附件都附 `sha256`，核对（PowerShell）：

```powershell
Get-FileHash .\FastDown_v6.1_Setup_win64.zip -Algorithm SHA256
```

## ⭐ 关注更新

- 点右上角 **Star** / **Watch** → 新版本发布第一时间收到通知
- 用着有问题、有想要的站点，欢迎到 [Issues](../../issues) 留言，优先处理
- 觉得好用，把它分享给同样被下载速度折磨的朋友 🙌

## ⚠️ 免责声明

本工具仅供个人学习与研究使用，请勿用于侵犯版权或违反站点服务条款的用途。下载内容的版权归原作者所有。
