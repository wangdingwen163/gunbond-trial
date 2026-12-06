# GUNBOND

![GUNBOND](docs/shots/banner.jpg)

**俯视角射击 × 枪械融合 Roguelite** · Unity 2022.3 / C# · 一个人独立完成

捡枪、融合、越滚越强。5 层 × 3 波 + 守卫长，30 条融合路线，20 条成就。

**[▶ 在线试玩页](https://wangdingwen163.github.io/gunbond-trial/)**　·　**[⬇ 下载最新试玩包](https://wangdingwen163.github.io/gunbond-trial/downloads/GUNBOND_Trial_v0.2gh29_20261205.zip)**　·　**[⌨ 看源码（Unity 工程）](https://github.com/wangdingwen163/gunbond-full)**

## 长什么样

<table>
<tr>
<td><img src="docs/shots/01.jpg" width="420" alt="实机 1"></td>
<td><img src="docs/shots/02.jpg" width="420" alt="实机 2"></td>
</tr>
<tr>
<td><img src="docs/shots/03.jpg" width="420" alt="实机 3"></td>
<td><img src="docs/shots/04.jpg" width="420" alt="实机 4"></td>
</tr>
</table>

完整 8 张在[试玩页](https://wangdingwen163.github.io/gunbond-trial/)首屏，或 `docs/shots/`。

## 这一版在做什么

- **枪械融合**：5 把基础枪 × 6 种材料 = 30 条配方。每条配方改的是手感与行为（爆炸、燃烧、穿透、吸血…），不是加几个数字。
- **单局循环**：5 层 × 3 波（2 普通 + 1 守卫长）→ 局内升级三选一 → 死亡结算给出层数、击杀、用时与本局残响。
- **永久成长**：军械库 7 节点。设计前提是「不点永久强化也能打到第 3 层」，被卡住应该是操作问题，不是数值门槛。
- **可追溯**：包内自带 Player.log 与崩溃上报，每个问题都能在日志里定位到具体一帧。

## 下载

| | |
|---|---|
| 最新版本 | **v0.2gh29**（2026-12-05）· Windows 64 位 · 免安装 · 中英双语 |
| 体积 | 41,002,152 B（39.10 MB） |
| 国内直连（推荐） | [GUNBOND_Trial_v0.2gh29_20261205.zip](https://wangdingwen163.github.io/gunbond-trial/downloads/GUNBOND_Trial_v0.2gh29_20261205.zip) |
| GitHub Release | [v0.2gh29](https://github.com/wangdingwen163/gunbond-trial/releases/tag/v0.2gh29)（同一文件；国内访问 Github 下载域名常被重置，优先用上面那条） |
| 全部版本 | [Releases](https://github.com/wangdingwen163/gunbond-trial/releases) |

解开压缩包后双击 `GUNBOND.exe` 即可运行，**免安装**。

## 系统要求

| 项 | 最低 |
|---|---|
| 系统 | Windows 10 64 位 |
| 显卡 | 支持 DirectX 11 |
| 内存 | 4 GB |
| 硬盘 | 300 MB（含存档与日志） |

## 包里有什么

```
GUNBOND.exe                主程序
GUNBOND_Data\              资源与托管程序集
UnityPlayer.dll            引擎运行时
UnityCrashHandler64.exe    崩溃上报
纯净体验.bat                用干净存档启动（不读旧进度）
重置存档.bat                清空进度、恢复初始状态
EULA.md                    最终用户许可协议
PRIVACY.md                 隐私政策
THIRD_PARTY_LICENSES.md    第三方组件许可
```

> 包内没有单独的说明文档，操作看游戏内「操作说明」页（封面可进）。

存档位置：`%USERPROFILE%\AppData\LocalLow\王鼎文\GUNBOND\`

## 源码

完整 Unity 工程（含场景、ScriptableObject 数据表、154 个 C# 脚本、第三方资源清单）在
**[wangdingwen163/gunbond-full](https://github.com/wangdingwen163/gunbond-full)**，默认分支 `art-pilot` 即当前版本。
本仓库只存放**可执行试玩包与发布页**。

## 反馈

遇到 bug 或想提建议，开一个 [Issue](../../issues) 并附上：

- 构建版本（下载文件名里的 `v0.2gh29`，或游戏内版本串）
- 复现步骤
- `%USERPROFILE%\AppData\LocalLow\王鼎文\GUNBOND\Player.log`

## 许可

试玩包按 `EULA.md` 授权，仅限个人试玩，禁止再分发或商用。
第三方组件许可见 `THIRD_PARTY_LICENSES.md`；美术与音频来源见源码仓库的 `ASSETS_CREDITS.md`。

---

王鼎文 · 大连理工大学 软件工程 · 2029 届 · 求职方向：游戏策划（系统 / 数值 / 关卡）
