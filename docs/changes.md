# 整理记录

## 找到的东西

在 `E:\tablescreen\SuperHouseWorkMan` 下只找到：

| 文件 | 大小 | 日期 |
| --- | --- | --- |
| `Housework Superman.exe` | 0.6 MB | 2020-08-10 |
| `Housework Superman_Data/` | 约 26 MB | 2021-11 / 2024-02 |
| `SuperHouseWorkMan.zip` | 22.5 MB | 2022-04-09 |
| `UnityPlayer.dll`、`MonoBleedingEdge`、`UnityCrashHandler64.exe` | — | 2020-08 |

没有 `Assets/`、`ProjectSettings/`、`ProjectVersion.txt`，也没有 `.unity` 场景或 `.cs` 脚本——**源码不在了**。

## 能确认的信息

- 引擎版本：`2020.1.2f1`（从 `Housework Superman_Data/globalgamemanagers` 里读到）；
- 产品名：`Housework Superman`，公司名：`DefaultCompany`（默认设置）；
- 类型：第一人称 3D 室内场景，用拖把/扫把清理杂物；
- 构建时间：exe 的时间戳是 2020-08-10。

## 这次做的

| 改动 | 说明 |
| --- | --- |
| 保留原始包 | `game/SuperHouseWorkMan.zip` 原样提交，保证可运行版本不丢 |
| Release | 用构建目录重新打成自解压 exe（`HouseworkSuperman-1.0.0.exe`），方便直接下载 |
| GIF | 因为不能改工程，改成「运行 exe + 窗口录屏」：启动游戏、移动鼠标转视角、按 W 移动，抓 60 帧合成 |
| README / docs | 落地页 + 运行说明 + 本记录，明确标注「没有源码」 |

## 没有做的事

- 没有反编译 `Assembly-CSharp.dll` 去还原脚本——那不属于「复现」，也违背原意；
- 没有修改构建包内容，exe 和 Data 都是原样。

## 备注

- 这次整理也顺便验证了「窗口录屏」这条路：对没有源码的构建包，先启动、再用 `SetForegroundWindow` + 鼠标/键盘注入 + 定时截屏，同样能产出 GIF。
- 以后如果只拿到构建包，至少要把 `exe + Data` 和一段录屏一起存档，否则连「当年做了什么」都说不清。

## GIF 重录（本人操作）

第一版是脚本注入鼠标转视角，画面晃动、看不清玩法。这一版改成：由我启动游戏并最小化遮挡窗口，本人实际操作（转视角、走动、扫地），后台以约 9 fps 连续截取 564 帧（731×403），再挑出动作最密集的 120 帧，抽帧成 60 帧、480×265 的 GIF。