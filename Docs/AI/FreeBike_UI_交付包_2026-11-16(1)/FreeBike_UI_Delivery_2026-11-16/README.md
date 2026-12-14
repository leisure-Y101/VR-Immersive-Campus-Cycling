# FreeBike UI 交付包（2026-11-16）

> 内容：**15 个界面 + 1 个路口选择 + 1 个开屏**的全部源码、设计规范、流程说明、核对表、设计稿与工具。
> 作者：岗位 B（虚实交互与骑行控制）　工程：`VR-Immersive-Campus-Cycling`（Unity 6000.6.6f1）

---

## 一、包里有什么

```text
FreeBike_UI_Delivery_2026-11-16/
├── 01_source/                  ← 直接放进 Unity 工程的源码
│   └── Assets/
│       ├── Scripts/UI/         24 个运行时脚本 + 3 个分组目录
│       └── Editor/             FreeBikeUiPreview.cs（10 个预览菜单）
├── 02_docs/                    ← 6 份文档（模板规范/流程/状态机自查/按钮核对/清单/预览说明）
├── 03_design/
│   ├── preview/                原设计稿 16 张（01–15 + 总览）
│   ├── our_mocks/              本次实现的预览图（开屏 / 路口选择 / 总览）
│   └── make_ui_*.py            设计稿生成脚本（配色/版式来源）
└── 04_tools/
    ├── make_freebike_mock.py   重出预览图
    ├── probe_mp4.py            视频规格探测（不依赖 ffmpeg）
    └── compilecheck/UnityStubs.cs  离线编译用的最小 Unity 桩
```

## 二、怎么用（3 步）

```text
① 把 01_source/Assets/Scripts/UI 整个文件夹复制到工程的 Assets/Scripts/ 下
② 把 01_source/Assets/Editor/FreeBikeUiPreview.cs 复制到 Assets/Editor/ 下
③ 打开 Unity 等编译 → 菜单 FreeBike → UI 预览 → ⑤/⑥/⑨/⑩
```

预览菜单一览：

| 菜单 | 作用 |
|---|---|
| ① 开屏 ② 路口选择 ③ 并排 ④ 当前场景临时加 | 单屏预览 |
| ⑤ 全部界面浏览（15 屏） | Q/E 翻屏 |
| ⑥ 整套流程（手动） | 主菜单→准备→倒计时→骑行→暂停→结算 |
| ⑦ 重建全部预览场景 | 一次性重建 4 个场景 |
| ⑨ 视频背景测 UI | 用飞鸿大道 6K 全景当背景 |
| ⑩ 流程演示 | 默认手动走；勾 Auto Advance 可自动录屏 |

## 三、界面清单

| # | 界面 | 文件 |
|---|---|---|
| 1 | 开屏 | `BootScreenUI.cs` |
| 2 | 主菜单（2×3 卡） | `MenuScreens/MainMenuScreen.cs` |
| 3 | 运动 HUD | `RideScreens/SportHudScreen.cs` |
| 4 | 倒计时 | `RideScreens/CountdownScreen.cs` |
| 5 | 运动准备 | `MenuScreens/SportPrepScreen.cs` |
| 6 | 调整 HUD | `RideScreens/HudAdjustScreen.cs` |
| 7 | 暂停 | `RideScreens/PauseScreen.cs` |
| 8 | 运动结算 | `SummaryScreens/SportSummaryScreen.cs` |
| 9 | 操作说明 | `MenuScreens/HelpScreen.cs` |
| 10 | 设置（7 项焦点） | `MenuScreens/SettingsScreen.cs` |
| 11 | 报告列表 | `SummaryScreens/ReportsScreen.cs` |
| 12 | 报告详情 | `SummaryScreens/ReportDetailScreen.cs` |
| 13 | 退出确认 | `SummaryScreens/ExitModalScreen.cs` |
| 14 | 沉浸骑行（心率告警） | `RideScreens/ImmersiveOverlayScreen.cs` |
| 15 | 沉浸结算 | `SummaryScreens/ImmersiveSummaryScreen.cs` |
| 附 | 路口选择（物理按钮） | `BranchSelectionUI.cs` |

基础设施：`FreeBikeUiKit.cs`（设计令牌）、`FreeBikeIcons.cs`（18 种程序化线稿图标）、`UiScreen.cs`（基类）、`UiRouter.cs`（状态机）、`UiInputNavigator.cs`（手柄/键盘统一输入）、`UiHeadFollow.cs`（视野中央跟随）、`UiAutoHide.cs`（闲置淡出不挡风景）、`UiSpaceController.cs` + `UiMenuBackdrop.cs`（菜单空间/骑行空间切换）、`UiVideoBackdrop.cs`（视频背景）、`UiBridge.cs`（接入主工程胶水层）、`UiFlowDemoDriver.cs` / `UiGalleryDriver.cs`（演示/浏览）。

## 四、设计规范速查

| 项 | 值 |
|---|---|
| 画布 | 1600×900，`uiScale 0.0011`（1 px ≈ 1.1 mm），距离 1.5 m，面板下移 12 cm |
| 配色 | 冰青 `#22D3EE`、主文字 `#EEF7FC`、次文字 `#96BEC9`、深底 `#040F1A`、面板 `rgba(4,16,27,0.72)`、卡片 `#061826` |
| 面板 | 切角 26–28、描边 2 px、双层外发光 |
| 卡片 | 圆角 14–26、选中放大 1.12 + 向外凸 2 cm |
| 字号 | 标题 34–44、正文 15–17、提示 12–13、版本 10–11 |
| 舒适 | 闲置 3 s 淡出到 12%；压暗 0.35；面板透明 0.72 |

## 五、校验状态（诚实说明）

- **编译**：61 个运行时脚本 + 编辑器脚本，用工程真实 Unity 程序集离线编译 **0 error**（见 `04_tools/compilecheck`）。
- **未验证**：戴头显的实际观感（字号/间距/发光强度）、PICO 独立版字体（`CreateDynamicFontFromOSFont` 在 Android 不可用，需换 `Resources/Fonts/simhei`）。

## 六、没放进包的东西

| 项 | 原因 | 去哪拿 |
|---|---|---|
| 6K 全景视频（飞鸿大道 314 MB） | 体积过大、且是项目素材 | 工程 `Assets/StreamingAssets/Videos/feihong_avenue_6k_360.mp4` |
| Unity 工程本体 | 不能拆 | 团队仓库 / `D:\Unity\Unity xiangmu\VR-Immersive-Campus-Cycling` |
| PICO SDK、第三方模型 | 第三方资产 | 工程内 `Packages/`、`Assets/BrokenVector` 等 |

## 七、已知未完成

- 设置里的语言只切索引，**没有真正 i18n 文案表**；
- 报告列表/详情是示例数据，未接真实骑行记录；
- 心率是功率推算的模拟值；
- 「重置 HUD 位置」只发事件，位置系统未做；
- 路口选择还没接进骑行流程（需要视频时间轴触发）。