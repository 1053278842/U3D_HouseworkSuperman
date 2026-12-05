# 怎么运行

## 环境

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11，64 位 |
| 依赖 | 无（Unity 构建包自带运行时） |

## 方式一：Release

1. 从 [Release](https://github.com/1053278842/U3D_HouseworkSuperman/releases) 下载 `HouseworkSuperman-1.0.0.exe`
2. 双击，选一个空文件夹解压
3. 运行 `Housework Superman.exe`

## 方式二：仓库里的原始包

1. 解压 `game/SuperHouseWorkMan.zip`
2. 运行 `Housework Superman.exe`

解压后目录结构：

```
Housework Superman.exe
Housework Superman_Data/
MonoBleedingEdge/
UnityPlayer.dll
UnityCrashHandler64.exe
```

exe 必须和 `Housework Superman_Data`、`UnityPlayer.dll` 放在同一层，不能单独拷走。

## 操作

| 操作 | 说明 |
| --- | --- |
| 鼠标 | 转视角 |
| `W` `A` `S` `D` | 移动 |
| 鼠标左键 | 使用清洁工具 |

构建包里没有按键说明，以上为实测/推断。

## 已知问题

- 窗口分辨率可能大于屏幕（构建时没限制），如果显示不全，可以按 `Alt+Enter` 或进游戏设置里改分辨率（如果有）。
- 首次运行 Windows 可能弹「未知发布者」，属于未签名构建的正常提示。