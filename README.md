# U3D_HouseworkSuperman

**第一人称大扫除：把客厅、厨房里的杂物扫成堆，做个家务超人。**

2020 年 8 月做的 3D 家务模拟小游戏。**源码没有保存下来，这个仓库只保留了当时的 Unity 构建包（exe + Data）和一段实机录屏**——算是给自己留的一个教训锚点。

![实机画面](docs/images/gameplay.gif)

## 开发时间与经验

| 项 | 内容 |
| --- | --- |
| 开发时间 | 2020 年 8 月（大二暑假） |
| 引擎 | Unity 2020.1.2f1（从构建包的 `globalgamemanagers` 读出） |
| 类型 | 第一人称 3D 家务/扫地 |
| 现在留下的 | `Housework Superman.exe` + `Housework Superman_Data`（构建包） |

**当时在做什么**

- 第一人称视角在室内走动，用拖把/扫把清理地上的杂物；
- 3D 场景是厨房 + 客厅：橱柜、台面、地毯、书本、苹果、红色方块等；
- 有物理掉落和可交互的清洁工具。

**留下的教训**

- 这个项目只留了 `Build` 出来的 exe，**Unity 工程（Assets / ProjectSettings）没有备份**，所以现在既不能重新构建，也看不到脚本；
- 2024 年再看时，`Assets` 已经找不到了；同期其他项目（坦克大战、BFS、Roguelike）因为留了工程，才能整理成仓库；
- 从那之后开始有意识地把「工程 + 说明 + 截图」一起存档，这也是这一系列 `U3D_*` 仓库的由来。

## 这是什么

一个已经打包好的 Unity 3D 小游戏：玩家以第一人称待在一个室内场景里，用清洁工具把地上的东西扫走/清理掉。

仓库里**没有源码**，只有：

- `game/SuperHouseWorkMan.zip`：2022 年备份的原始构建包（22.5 MB）；
- Release 里的免安装 exe；
- `docs/images/gameplay.gif`：这次的实机录屏。

## 能干什么

- **直接玩**：Release 下载解压即玩，或解压 `game/SuperHouseWorkMan.zip`。
- **看当年做成了什么样**：GIF 和截图就是全部可见内容。
- **当反面教材**：源码不存档，几年后就只剩一个 exe。

## Quick Start

**方式一：Release（推荐）**

1. 从 [Release](https://github.com/1053278842/U3D_HouseworkSuperman/releases) 下载 `HouseworkSuperman-1.0.0.exe`
2. 双击解压到空文件夹
3. 运行 `Housework Superman.exe`

**方式二：仓库里的原始包**

1. 解压 `game/SuperHouseWorkMan.zip`
2. 运行 `Housework Superman.exe`

## 怎么玩

| 操作 | 说明 |
| --- | --- |
| 鼠标移动 | 转动视角 |
| `W` `A` `S` `D` | 在房间里移动 |
| 鼠标左键 | 使用拖把/扫把清理 |

> 构建包里没有按键说明，以上是实测和画面推断；如果某个键不对，以游戏内实际表现为准。

## 工程结构

```
game/
└── SuperHouseWorkMan.zip    # 原始构建包（exe + Data + UnityPlayer.dll）
docs/
├── images/gameplay.gif      # 实机录屏
├── images/cover.png
├── getting-started.md       # 怎么运行
└── changes.md               # 整理记录：为什么没有源码
```

## 说明

- **没有源码**，无法用 Unity 打开或重新构建，仓库只做存档。
- GIF 是用窗口录制的方式抓的（因为不能改工程注入截图脚本）。
- 构建包里的公司名是 `DefaultCompany`，属于默认设置，未做发布配置。
- exe 未签名，Windows 可能提示未知发布者。