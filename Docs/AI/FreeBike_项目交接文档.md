# FreeBike 项目交接文档（AI 续作必读）

最后更新：2026-12-14
文档位置：`D:\freebike\Docs\AI\FreeBike_项目交接文档.md`
工程位置：`D:\freebike`

> 2026-10-29 已完成迁移与目录重构：旧 `D:\freebikeapk` 已删除，`C:\Users\admin\freebike` 仍是指向 `D:\freebike` 的兼容 Junction（同一份文件，不是副本）；`FreebikeAPK` SMB 共享已改指向 `D:\freebike\Releases\Android`。视频在 `Media\`，构建在 `Releases\`，文档在 `Docs\`，工具在 `Tools\`。本文 §4 已改为新路径；其他章节中的 `D:\freebikeapk\...` 仅作历史记录。
>
> 使用方式：用户只需要说“下一步目标：XXX”。
> AI 先读本文件，再按“AI 协作规则”继续，不要重新探索工程、不要重复已验证/已失败的步骤。

---

## 0. TL;DR（30 秒版）

> **2026-10-25 起当前主线已切换到校园 360 全景 Demo（`panoTest` + `CampusRideApp`），见 §12。第一阶段最新路线选择方案见 `FreeBike_方案变更说明_物理按钮选择路线版_2026-11-10.md`：视频时间轴触发 + 物理按钮选路；它覆盖 §12.8 中 3D 路口方案的第一阶段范围。§1–§9 是旧 3D 工程阶段资料，仍可参考数据链路与踩坑，但场景/UI 不同。**

- **产品目标**：PICO 4 Pro 上的室内健身应用。真实自行车（ThinkRider A1 功率台）提供功率/踏频/速度；Azure Kinect 检测人体姿态与转向；未来在学校的 3D 场景里骑行/原地跑步；后期加入语音指令与 AI 教练。
- **当前状态**：PICO 端可运行，完整 UI 流程、占位自行车与轮子/脚踏动画、功率驱动、手柄调试模式、A1 BLE 框架、Kinect 骨架转向（PC 端）均已实现。树莓派 ANT+ → PC UDP Phase 1 已实测通过：A1 设备 `55189` 可读到真实功率，UDP `50506` 数据包可连续到达 PC。最新 APK：`D:\freebike\Releases\Android\testbike1.9.apk`；上一版 `testbike1.8.apk`。最新 Windows 版：`D:\freebike\Releases\Windows\freebike2.3_2026-11-17\freebike.exe`（切段卡顿修复 + 新 UI + 6K 分流 + PC 串流，2026-11-17 命令行打包）；上一版 `freebike2.2_2026-11-16`。
- **二期技术建设方案（2026-12-14）** 见 `Docs/AI/FreeBike二期技术建设方案-精简版-2页.docx`。方案建议先测量功率采样间隔、端到端延迟、膝踝追踪置信度和视频切段耗时，作为后续验证的基线。
- **PC 启动台 Demo（2026-12-13）**：源码位于 `Tools\RideLauncherDemo\`，双击 `启动骑行台.cmd`；可尝试启动 SteamVR、PICO Connect 与 A1 蓝牙桥接，检查网络/程序文件，全部准备项通过后由用户手动点击运行 FreeBike。Kinect 未纳入。PICO/SteamVR 目前只检测软件进程，未验证头显实际在线与串流状态；A1 绿色状态以成功订阅功率服务为准。验证仅完成 .NET Release 编译，桌面自动化审核拒绝运行新生成程序，因此未完成实际窗口交互验证。
- **当前 UI 状态（2026-11-16）**：已全量替换为 UI 交付包（`Assets/Scripts/UI`，UiRouter 14 态 + 16 屏：开屏/主菜单/运动准备/倒计时/骑行HUD/HUD调整/暂停/结算/帮助/设置/报告列表/报告详情/退出确认/沉浸骑行/沉浸结算/路口选择）。菜单阶段在独立的 8K 校园全景「菜单空间」，倒计时起才出现骑行视频空间。输入沿用 `InputRouter`（手柄映射不变），键盘 WASD/方向键 + Enter/Esc 可调试。旧科技风主面板/Grip 平移代码已随 `CampusRideApp` 重写移除。
- **当前阻塞**：Unity UDP 接收器尚未接入本次已验证的树莓派数据链路；Kinect → PICO 的 UDP 链路尚未在头显内验证；双手离开车把检测被临时关闭。
- **新问题（2026-10-19）**：上/下坡明显眩晕（VIMS / 垂直 vection）。原因、修改计划与文献见 **§9**；**P0/P1 已于 2026-10-20 实现，P3 暗角待做**，需打包实测。
- **下一步**：按 2026-11-10 方案验证视频时间轴路口触发、物理按钮选路、单播放器分段加载与对应转向视频切换；先做 PC 原型，再验证 PICO 独立运行。详细方案见 `Docs/AI/FreeBike_方案变更说明_物理按钮选择路线版_2026-11-10.md` 和同名新方案 Word 文档。
- **转向方案**：先用摄像头（Kinect 双手/肩膀）检测；不行再买转向角传感器。自行车模型继续用占位模型。

---

## 1. 目标与需求（用户原话归纳）

1. PICO 4 Pro 内运行真正的 VR 沉浸式骑行（360° 环顾，头部转动自然，不眩晕）。
2. 第一人称能看到车把；轮子/曲柄/脚踏随速度和踏频转动；默认视角高度 1.6m，可上下调 0.5m。
3. 真实自行车数据（功率/踏频/速度）通过 BLE 进入 PICO，驱动虚拟骑行与 HUD。
4. 方向控制不要手柄摇杆：优先用摄像头（Azure Kinect）检测双手/身体姿态；后期可换车把转向角传感器。
5. 手柄只用于界面操作（选择、确认、暂停）；没有传感器时提供“手柄调试模式”。
6. 后期加入：校园混合场景（普通路段 360 全景视频 + 路口小范围 3D 转向区 + 远景全景照片）、原地跑步（PICO Motion Tracker）、语音指令、AI 健身教练、音乐。
7. 画质：不要模糊；建筑/车辆未来换高质量资产（当前是低模包）。
8. 稳定性：长时间佩戴不晕、不中断；设备断线可恢复。

---

## 2. 硬件与软件清单

### 硬件

| 设备 | 型号/信息 | 状态 |
|---|---|---|
| 头显 | PICO 4 Pro，型号 A8110，序列号 PA8210MGJ5160306G，OS 5.13.7（Android 10，GLES 3.2） | 正常 |
| 功率训练台 | ThinkRider A1（智骑 A1），蓝牙名 `ThinkRider_A1` | 等纽扣电池到货后实测 |
| 姿态摄像头 | Azure Kinect DK，序列号 MSFT20000028402912（Color 1.6.110 / Depth 1.6.79） | 正常（USB 3.0 链路较敏感） |
| PC | Windows，RTX 4060 Laptop + Intel Arc，WLAN 192.168.31.x（DHCP，曾为 .210/.212） | 正常 |
| PICO Motion Tracker | 计划用于原地跑步 | 未接入 |
| 转向角传感器 | 仅在摄像头方案失败时购买 | 未购买 |

### 软件

| 软件 | 路径/版本 |
|---|---|
| Unity Hub / Unity | 6000.6.6f1（Unity 6.6） |
| Android 构建模块 | OpenJDK + Android SDK & NDK（Unity Hub 安装） |
| adb | `C:\Program Files\Unity\Hub\Editor\6000.6.6f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools\adb.exe` |
| PICO SDK | 3.4.0，嵌入包：`C:\Users\admin\freebike\Packages\com.unity.xr.picoxr` |
| XRI / XR Management | XRI 3.6.1、XR Management 4.6.1、core-utils 2.6.0（manifest 已钉版本） |
| Azure Kinect Sensor SDK | 1.4.2：`C:\Program Files\Azure Kinect SDK v1.4.2` |
| Azure Kinect Body Tracking SDK | 1.1.2：`C:\Program Files\Azure Kinect Body Tracking SDK` |
| .NET SDK | 10.0.402（编译 PC 端 Kinect 服务） |
| 手机调试工具 | nRF Connect（排查 A1 BLE 服务） |
| 文档工具 | Word/WPS |

---

## 3. 当前实现架构

### 3.1 数据链路（目标形态）

```
ThinkRider A1 ──BLE(FTMS/CPS)──> PICO(Android BLE 插件) ──> ThinkRiderBleSource ──> BikeTelemetry
                                                                        │
Azure Kinect ──USB3──> PC(KinectSteering.exe, DirectML骨骼) ──UDP:50505──> KinectSteeringReceiver ──> SteeringHub
                                                                        │
                                                              BikeKeyboardRide（速度/转向/贴地）
                                                                        │
                                                     BikeVisualRig（车轮/曲柄/脚踏）/ HUD / 结算
```

### 3.2 Unity 脚本职责（`Assets/Scripts/`）

| 文件 | 职责 |
|---|---|
| `App/RideUi.cs` | 应用主控：启动页→主菜单→设置→倒计时→骑行→暂停→结算→退出；设备连接拦截；手柄调试模式提示；Kinect 转向优先级；清晰度设置；HUD |
| `App/InputRouter.cs` | 键盘 + PICO 左右手柄（仅 UI：摇杆/确认/返回/暂停）；暴露 StickX/StickY/Trigger |
| `App/MenuPanel.cs` | 焦点式菜单（动作/数值/开关），支持标题/副标题/提示 |
| `App/UiTheme.cs` | 颜色、字体（Resources/Fonts/simhei）、圆角面板 |
| `App/RideSettings.cs` | 训练设置持久化（PlayerPrefs `fb.*`）；不参与 groundOffset |
| `App/RideSession.cs` | 时长/距离/最高速/均速统计 |
| `BikeKeyboardRide.cs` | 功率→目标速度平滑；地面贴合；空气墙；**转向=旋转整车/相机（已改回）** + 转向输入平滑 |
| `Bike/BikeVisualRig.cs` | 占位自行车（车架/车把/前叉/双轮/曲柄/脚踏）；轮子按速度、曲柄脚踏按踏频；`BindExternal()` 无缝替换真实模型 |
| `Bike/BikeTelemetry.cs` | `BikeTelemetry` 结构 + `IBikeDataSource` 接口 + 连接状态枚举 |
| `Bike/ThinkRiderParser.cs` | FTMS 0x2AD2、CPS 0x2A63 解析；曲柄→踏频、车轮→速度（含回绕） |
| `Bike/ThinkRiderBleSource.cs` | Android BLE 桥接（Java 插件消息）、连接状态、超时 |
| `Bike/SimulatedBikeSource.cs` | 编辑器模拟功率（W/S 踩踏） |
| `Bike/ControllerBikeSource.cs` | 手柄调试模式：扳机/摇杆踩踏、摇杆向下刹车 |
| `Bike/ControllerSteeringSource.cs` | 手柄调试模式右摇杆转向 |
| `Bike/HandsOnHandlebarDetector.cs` | PICO 手部追踪检测双手是否在车把上（当前默认关闭） |
| `Bike/KinectSteeringReceiver.cs` | UDP 50505 接收 `FBSTEER` 包，实现 `ISteeringSource` |
| `Bike/SteeringSensor.cs` | `ISteeringSource` + `SteeringHub` 预留接口 |
| `XR/HeadPoseDriver.cs` | 运行时读取 XR Head 姿态驱动相机；禁用旧的 TrackedPoseDriver；编辑器 1.6m 模拟 |
| `Video/VideoRouteManager.cs` | 正式分流播放核心（2026-11-16）：双播放器预热/硬切/前向回收，顺序流式播 `seg_*.mp4`（目录解析：StreamingAssets/Tracks6K → 开发机 `BranchTest/Test6K` → 头显 `persistentDataPath/Tracks6K`）；硬切时换 `PanoBikeSpeed.video` 引用并拷贝播放速度，BLE/功率逻辑不改；失败回退单文件 |
| `Assets/Editor/ThinkRiderManifestPostProcessor.cs` | 构建时注入 BLE + INTERNET 权限（不改主 Manifest） |

### 3.3 场景结构（当前施工场景）

`Assets/BrokenVector/LowPolyRoadPack/Demo/Low Poly Road Pack Demo.unity`

```
XR Origin (根，挂 BikeKeyboardRide，groundOffset=0，位置 0,1,-10)
 └─ Main Camera (TrackedPoseDriver 无绑定 → 运行时被 HeadPoseDriver 禁用)
PICO_Manager (PXR_Manager)
Map / 建筑 / 道路 / 天空盒 / Near Ground(Sand 材质) 等
运行时自动创建：RideUI、BikeVisual(Rig)、Cameras/UI、BLE/手柄/Kinect 数据源
```

Build Settings 只启用该场景（SampleScene 已禁用）。

### 3.4 关键参数（当前默认）

| 参数 | 值 |
|---|---|
| 最高速度 | 36 km/h（设置可调 10–60） |
| 功率→速度 | `kph = 8 + powerW × 0.16`，再按加速度/减速度平滑 |
| 转向速度 | 50°/s（`turnSpeedDeg`），乘灵敏度 0.5–1.5 |
| 转向平滑 | `Lerp(steer, 1-exp(-10·dt))` |
| 视角高度 | 1.6m 基准，设置 ±0.5m（`eyeHeightOffset`） |
| 占位车把 | 高 0.98m、前伸 0.52m、握把半宽 0.21m、轮半径 0.335m |
| 手柄调试 | 扳机/摇杆上=踩踏，摇杆下=刹车，右摇杆=转向，B=暂停 |
| Kinect 转向 | 双手连线相对肩膀连线偏角；最大 45°；死区 0.05；掉置信度保持 0.6s；默认反向 `invert=true` |
| UDP | 50505，广播 255.255.255.255 + 本机子网广播 |
| 渲染 | Mobile_RPAsset：RenderScale=1.0、MSAA=Off；MultiPass；纹理 mip 0、各向异性强制开启 |

---

## 4. 路径速查

### Unity 工程

- 工程根：`D:\freebike`
- 主场景：`D:\freebike\Assets\Scenes\panoTest.unity`
- 脚本：`D:\freebike\Assets\Scripts\`（见 §3.2）
- 编辑器脚本：`D:\freebike\Assets\Editor\`
- 资源：`Assets\Resources\Fonts\simhei.ttf`、`Assets\Resources\PXR_ProjectSetting.asset`
- URP 资产：`Assets\Settings\Mobile_RPAsset.asset`、`PC_RPAsset.asset`
- PICO 设置：`Assets\XR\Settings\PXR_Settings.asset`
- Android 插件：`Assets\Plugins\Android\ThinkRiderBle.jar`
- 插件源码：`NativePlugins\ThinkRiderBle\src\com\freebike\ble\ThinkRiderBlePlugin.java`
- 插件构建脚本：`NativePlugins\ThinkRiderBle\build.ps1`（javac + jar，输出到 Assets/Plugins/Android）
- Unity 日志：`D:\freebike\Logs\Editor.log`（打开工程后自动生成，Git 忽略）

### 构建产物 / 安装

- 构建目录：`D:\freebike\Releases\`
- Windows 最新：`Releases\Windows\demo_2026-10-27\freebike.exe`
- Windows 上一版：`Releases\Windows\freebike2.0_2026-10-26\FreeBike.exe`
- Android 最新：`Releases\Android\testbike1.9.apk`
- Android 上一版：`Releases\Android\testbike1.8.apk`
- Benchmark：`Releases\Benchmark\PicoVideoBenchmark.apk`
- SMB 共享：`FreebikeAPK` → `D:\freebike\Releases\Android`；头显文件管理“局域网”登录 Windows 账号 `admin` + 开机密码
- adb 路径见 §2

### PC 端 Kinect 转向服务

- 工程：`D:\freebike\Tools\KinectSteering`
- 源码：`Program.cs`；项目：`KinectSteering.csproj`（net10.0，引用两个 C# 封装 DLL）
- 可执行：`Tools\KinectSteering\bin\Release\net10.0\KinectSteering.exe`
- 运行日志：`...\bin\Release\net10.0\run.log`（同时控制台输出）
- Kinect 工具：`C:\Program Files\Azure Kinect Body Tracking SDK\tools`（k4arecorder / k4aviewer / k4abt_simple_3d_viewer / dnn_model_2_0_op11.onnx）
- 模型路径在代码里是绝对路径 `...\tools\dnn_model_2_0_op11.onnx`

### PC 端校园骑行启动台 Demo

- 目录：`D:\freebike\Tools\RideLauncherDemo`
- 启动：双击 `启动骑行台.cmd`；技术栈为 Windows Forms / .NET 8。
- 行为与检测边界见同目录 `README.md`。程序默认指向 `Releases\Windows\freebike2.3_2026-11-17\freebike.exe`；PICO Connect 与 SteamVR 的软件进程状态不能单独证明头显串流已连通。

### 文档 / 日志 / 报告

- 本交接文档：`D:\freebike\Docs\AI\FreeBike_项目交接文档.md`
- Word 版：`D:\freebike\Docs\AI\FreeBike_项目交接文档.docx`（由 md 生成）
- 最新路线选择方案：`D:\freebike\Docs\AI\FreeBike_方案变更说明_物理按钮选择路线版_2026-11-10.md` 与 `D:\freebike\Docs\AI\FreeBike_新方案_物理按钮选择路线版.docx`
- 历史日报 / 周报：`D:\freebike\Docs\WorkLogs\`
- 技术报告：`D:\freebike\Docs\Reports\FreeBike_工作报告_2026-10-29.docx`（上一版 `..._before_20261029_addendum.docx`）
- 报告素材与生成脚本：`D:\freebike\Docs\Reports\media\`、`Docs\Reports\_scripts\`
- 运行时报告：`D:\freebike\Docs\RuntimeReports\CyclingReport\`
- 构建 / 迁移日志：`D:\freebike\Docs\Logs\`
- 迁移记录：`D:\freebike\Docs\Migration\`
- AI 生成资料：`D:\freebike\Docs\Resources\`（安装清单、方案选型、TestPano、校园数据说明、UI 交互包）
- UI 交接包：`D:\freebike\Docs\Handoff\FreeBike_UI_Handoff_2026-10-25\`

### 媒体

- 6K60 原片：`D:\freebike\Media\Video\6k60fps.mp4`
- 优化版：`D:\freebike\Media\Video\6k60fps_hevc.mp4`
- 全景静帧：`D:\freebike\Media\Stills\`

### 网络 / 传输（可能变化）

- PC WLAN：`192.168.31.x`（DHCP，曾 .210/.212）；头显同一 Wi-Fi（SSID：VR_01）
- UDP：50505（PC→PICO 广播）、50506（A1 桥接）
- 防火墙规则（已加）：`FreebikeAPK8000`(TCP8000)、`FreebikeSMB445`(TCP445)、`FreebikeNetBIOS`(UDP137-138)
- 注意：SMB 共享对 Everyone 只读，项目暂停/交付前建议删除共享与规则

---

## 5. 已完成 / 未完成 / 已知问题

### 已完成（并验证过）

1. 应用 UI 全流程（启动页/主菜单/训练设置/倒计时/骑行 HUD/暂停/结算/退出确认）。
2. 中文界面（simhei 动态字体）；世界空间面板固定在骑行装置前方。
3. 头部追踪修复：`HeadPoseDriver` 接管相机，旧的 TrackedPoseDriver 被禁用（原因见 §6.1）。
4. PICO 4 Pro 构建与安装：包名 `com.freebike.ride`、API29、GLES3、IL2CPP/ARM64、横屏、MSAA 关。
5. 第一人称占位自行车 + 轮子/曲柄/脚踏动画；`BindExternal` 支持替换真实模型。
6. 功率驱动速度、HUD 功率/踏频；手柄只做 UI；无传感器手柄调试模式（5 秒提示）。
7. ThinkRider BLE 框架：Java 插件（扫描/连接/订阅/消息）、C# 桥接、FTMS/CPS 解析、权限注入、PXR 手部追踪配置。
8. Kinect DK 硬件验证：30 秒录制 0 错误；Body Tracking DirectML 平均 38.7ms/帧（约 26fps）。
9. PC 端骨骼转向：肩膀参考系 + 双手偏角；反向与 45° 量程已按实测调整；断线自动重试。
10. PICO 端 UDP 接收器（`KinectSteeringReceiver`）与 SteeringHub 优先级（Kinect > 手柄）。
11. 清晰度：RenderScale 0.8→1.0、纹理 mip 关闭、各向异性强制开启。
12. 转向方案回退：由“世界固定”改回“视角跟随行进方向”，并加转向平滑（用户实测认为世界固定不实用）。

### 未完成 / 待验证

1. **A1 真机 BLE**：未实际连接；功率/踏频/速度读取、断线重连未验证。等纽扣电池。
2. **Kinect → PICO UDP 端到端**：头显状态栏未确认显示“Kinect 转向已连接”；PC 端程序需保持运行；广播可能被 Wi-Fi/AP 隔离拦截，备选点对点 UDP。
3. **双手离开车把检测**：实现完成但误触发（走两步就暂停），当前 `handsPauseEnabled=false` 关闭；需修正坐标/置信度后再启用。
4. **真实自行车模型**：仍用占位；用户决定先不换。
5. **高质量场景/建筑**：当前是低模包，纹理分辨率低；真正提升需替换资产。
6. **UI 重构**：已完成科技风可编辑 Prefab；见 §12.6。
7. **语音指令 / AI 教练 / 音乐**：未实现；PICO SDK 有 `SpeechService`（ASR），推荐云端 LLM+TTS。
8. **原地跑步 + PICO Motion Tracker**：未接入。
9. **学校 3D 场景**：未导入/替换。
10. **阻力控制（FTMS 0x2AD9）**：未实现（一期只读）。
11. **一键画质优化（编辑器批处理/质量档位）**：方案已确认可做，未实现。
12. **舒适模式**（转向限速、视野收缩）：未实现；当前仅转向平滑。
13. **坡道眩晕舒适包**：P0（垂直限速/去吸附）与 P1（地面射线只认道路）已于 2026-10-20 实现，**实测眩晕 10 → 4 分**；P2 在新场景下不需要；**P3 舒适暗角仍未做**（见 §9）。

### 已知问题/风险

- PICO SDK 3.4.0 官方仅验证到 Unity 6.3，本项目用 6.6，属超范围；已修已知编译问题，运行期风险仍在。
- Azure Kinect USB 3.0 链路敏感：长线/充电线会 Code 43 或深度相机掉线；需要短认证线、直插、加固。
- PICO adb 连接不稳定（offline/掉线）；安装优先用 SMB。
- Kinect 需要看到上半身（1.5–2.5m）；下车会报 `no body`（正常）。
- TensorRT 模式在 RTX 4060 上初始化失败；用 DirectML。
- 转向输入依赖 Kinect 手/肩可见性；遮挡或置信度低时会短暂保持/回中。

---

## 6. 踩坑与失败方案（重要，避免重复）

### 6.1 “2D 大屏 / 画面贴脸 / 转头世界跟着转”
- 根因：Main Camera 上的 `TrackedPoseDriver` **没有任何输入绑定**（`m_SingletonActionBindings: []`），头部姿态从未应用。
- 修复：`HeadPoseDriver` 运行时读取 `XRNode.Head` 的 `devicePosition/deviceRotation` 并驱动相机；禁用旧的 TrackedPoseDriver。
- 注意：不要重新启用场景里的旧 TrackedPoseDriver；否则会覆盖/冲突。

### 6.2 Unity 6.6 与 PICO SDK 3.4.0 兼容
- `Object.GetInstanceID()` 在 Unity 6.6 是硬错误 → 已把 `Packages/com.unity.xr.picoxr/SpatialAudio/Runtime/PXR_Audio_Spatializer_SceneGeometry.cs` 改为 `GetEntityId().GetHashCode()`（仅用于文件名）。
- 损坏的 `SpatialAudio/Samples/material/unity_logo.mat` 导致导入时 MaterialPostprocessor 空引用刷屏 → 已删除整个 `Packages/com.unity.xr.picoxr/SpatialAudio/Samples`。
- GameActivity → 必须使用 **Activity**（Player Settings → Application Entry Point），否则构建失败。
- URP + GLES3 + MultiPass 时 **MSAA 必须关闭**，否则 PICO 校验报错。
- 图形 API 只保留 **OpenGLES3**（PICO 4 + Unity 6 的 Vulkan 有已知问题）。
- 16KB 对齐警告只影响 Android 15+（PICO 4 是 Android 10），可忽略。
- TensorRT 模式初始化失败（SDK 内置 TRT 7.2 与 RTX 4060 驱动不兼容）→ 用 DirectML。

### 6.3 PICO 检视面板 NRE
- `PXR_ManagerEditor.OnInspectorGUI` 假设场景有 XRI 的 `XROrigin`；我们是自建 XR Origin 空物体 → 选中 PICO_Manager 时报 NRE。
- 已在该 SDK 编辑器脚本加 `xrOrigin != null` 保护。编辑器噪音，不影响构建。

### 6.4 Unity 编辑器噪音（可忽略）
- `KeyNotFoundException: services-gateway`（Unity Connect/Services 内部）。
- `generators.ai.unity.com` 错误（Unity AI 助手联网）。
- Sentis/Shader 警告、PICO 示例 prefab 缺脚本、MeshCollider pre-bake 警告。

### 6.5 Kinect USB 3.0
- 现象：只枚举麦克风/HID，深度相机不出现；SDK 报 `libusb unavailable` / Code 43。
- 原因：USB 2.0 链路（充电线/手机线/长线）或接触不良。
- 处理：短认证 USB3 线、直插蓝色 USB-A 3.0 口、避开扩展坞；关闭 USB 选择性暂停（powercfg）；插紧/做应力释放；拔插可恢复深度相机。
- 判断成功：设备管理器出现 `Azure Kinect Depth Camera`，`k4arecorder --list` 输出 `Index:0 ... Depth:1.6.79`。

### 6.6 PICO adb 掉线
- 现象：`offline` / 设备消失。
- 处理：头显内确认“允许 USB 调试”、保持亮屏、换后置口/短线；不稳定时改用 SMB 传输 APK、头显文件管理安装。

### 6.7 手部离开车把误触发
- 现象：上车/走两步就暂停。
- 链接：早期版本置信度/坐标处理不严；当前已整体关闭（`RideUi.handsPauseEnabled=false`）。
- 修复方向：用掌心/手腕组合、加置信度滞回、在车把附近定义空间区域、必要时改用 Kinect 手部检测。

### 6.8 转向两次改法（已试错）
- 方案 A（已回退）：转向时相机/世界完全固定，只改行进方向与车体 → 眩晕减轻但用户认为“视角与前进方向不一致、不实用”。
- 方案 B（当前）：转向旋转整车/相机，视角跟随行进方向；增加 `steer` 低通平滑（`1-exp(-10dt)`）。
- 若仍晕：降低 `turnSpeedDeg`（50→35）、增加舒适模式（转向时视野收缩/暗角）、限制最大转向速率。

### 6.9 UDP 广播注意
- PC 发送到 255.255.255.255 + 子网广播；Android 端需 `INTERNET` 权限（已注入）。
- 若头显收不到：改为发给 PICO 的具体 IP（点对点）或检查路由器 AP 隔离/访客网络。
- 状态栏显示“Kinect 转向已连接”依赖 `KinectSteeringReceiver.Available`（0.5s 内有包）。

### 6.10 其他
- 桌面重定向：用户桌面是 `D:\Users\admin\Desktop`。
- 工程内 `Packages/com.unity.xr.picoxr` 是嵌入包，修改会直接生效；升级 SDK 前备份补丁点。
- SMB 共享与防火墙规则是临时措施；交付前清理。

---

## 7. 构建 / 安装 / 测试手册

### 7.1 Unity 构建 APK
1. 打开工程 `C:\Users\admin\freebike`，等编译完成或用 Ctrl+R。
2. Console 只应有黄字；出现 `error CS` 必须先修。
3. File → Build Profiles（或 Build Settings）→ Android。
4. 确认 Scene List 仅勾选 `Low Poly Road Pack Demo`。
5. Build → 输出到 `D:\freebikeapk\testbike1.x.apk`。
6. 安装：头显文件管理 → 局域网 → PC（账号 `admin` + 开机密码）→ `FreebikeAPK` → 复制 APK → 安装；或 `adb install -r <apk>`。

### 7.2 PC 端 Kinect 服务
```powershell
cd C:\Users\admin\freebike\Tools\KinectSteering
dotnet build -c Release
# 运行（工作目录必须是 tools，便于加载模型/CUDA DLL）：
$tools = "C:\Program Files\Azure Kinect Body Tracking SDK\tools"
Start-Process ".\bin\Release\net10.0\KinectSteering.exe" -WorkingDirectory $tools
```
- 日志：`bin\Release\net10.0\run.log`
- 快捷键（控制台窗口聚焦）：`C`=重新校零，`M`=手/侧倾模式，`I`=反向，`Q`=退出
- 启动后保持直行姿势约 1.5 秒自动校零；`invert=true`（左转=负、右转=正）
- 断线会自动重试；USB 深度相机掉线时需拔插

### 7.3 快速自检
- Kinect 设备：`k4arecorder --list` 应输出 `Index:0 ... Depth:...`
- 骨骼查看器（会占用设备，先关 PC 服务）：`k4abt_simple_3d_viewer.exe`
- UDP 本机收包测试：在 PC 上监听 50505 应收到 `FBSTEER|...`
- 头显状态栏：`Kinect 转向已连接`（收到包才会显示）

### 7.4 头显内测试清单
1. 进入应用 → 启动页 → 主菜单。
2. 无 A1：等 5 秒 → 右侧“调试模式”提示 → 进入手柄模式。
3. 扳机/摇杆上踩踏 → 车速、轮子、曲柄、HUD 功率/踏频变化。
4. 转车把（Kinect）→ 视角跟随行进方向（当前行为）。
5. B 暂停 → 继续/结束/返回主菜单。
6. 结算数据（时长/距离/均速/最高速）正确。
7. 检查清晰度与头晕情况；如晕，记录出现场景（转向/加速/坡道）。

---

## 8. 下一步路线图（按用户指定顺序）

### Phase 1：A1 真机 BLE（等纽扣电池）
- 目标：`ThinkRider_A1` 扫描/连接/订阅 `0x2AD2` 与 `0x2A63`，读到功率/踏频/速度。
- 步骤：
  1. 手机 nRF Connect 确认服务（关闭 ThinkRider Tools / OnelapFit，避免单连接占用）。
  2. PICO 端确认 BLE 权限（首次会弹窗）、能扫描到设备。
  3. 验证 `ThinkRiderBleSource` 状态与数值；修解析边界。
  4. 训练开始前强制要求 A1 已连接（现有逻辑已拦截）。
  5. 数据超时 → 暂停 + 重连提示。
- 验收：HUD 功率/踏频随真实踩踏变化；轮子/曲柄同步；断线可恢复。
- 暂不做阻力控制（0x2AD9）。

### Phase 2：Kinect 骨架接入（姿态监视 + 转向）
- 目标：把已跑通的 PC 骨骼服务正式接入 PICO；状态栏可见；转向可用；同时采集姿态用于后续分析。
- 步骤：
  1. 确保 PC 程序常驻、同一 Wi-Fi。
  2. 若广播收不到 → 改为点对点 UDP（需要 PICO IP）。
  3. 头显内验证“Kinect 转向已连接”、转向方向/死区/量程。
  4. 增加姿态输出（肩/髋/手），为“双手离开车把暂停”和动作分析做准备。
- 验收：无手柄也能转向；断线自动回退手柄；不增加眩晕。

### Phase 3：全链路稳定
- 目标：A1 数据 + Kinect 转向/姿态 + UI + HUD 同时稳定运行 30–60 分钟。
- 内容：延迟测量、断线重连、权限、发热/帧率、舒适参数（转向限速/视野收缩）。
- 验收：连续骑行不中断、无明显眩晕、数据与画面一致。

### Phase 4：学校 3D 场景替换
- 目标：用学校的 3D 模型替换当前低模城市；保留骑行/跑步玩法。
- 注意：模型面数、材质、碰撞、烘焙、LOD；性能预算（XR2 目标 72fps）。
- 验收：场景可骑、可跑；帧率达标；无明显穿模/悬空。

### Phase 5：原地跑步 + PICO Motion Tracker
- 目标：新增“跑步模式”，用 Motion Tracker 识别原地跑步动作/步频。
- 内容：设备配对、骨骼/姿态输入、步频→速度映射、模式切换 UI。
- 验收：跑步动作驱动前进；与骑行模式互不干扰。

### Phase 6：体验完善
- 语音指令（PICO `SpeechService`）+ 云端 AI 教练/TTS。
- 音乐播放与 ducking。
- UI 重构（主流 3D 赛车风格）。
- 高质量资产、写实自行车模型（`BindExternal` 命名约定见 §3.2）。
- 一键画质优化（编辑器批处理 + URP 质量档位）。
- 转向角传感器备选接入 `SteeringHub`。

---

## 9. 坡道眩晕专项（下一步修改点，2026-10-19 新增）

> 用户反馈：戴头显上坡/下坡时明显眩晕，像晕机；平路相对可接受。本节记录原因、为什么这样改、以及下一步实施顺序。

### 9.1 结论（一句话）

这是**视觉诱发晕动症（VIMS / cybersickness）**：眼睛看到身体在坡道上上下运动，但前庭没有对应的俯仰/加速度。当前实现又把“垂直变化”做得过于直接（只升降不俯仰、落差直接吸附、射线可能打到桥面），所以上/下坡最明显。

### 9.2 当前实现的原因（前因后果）

| # | 原因（代码/场景） | 为什么会晕 | 表现 |
|---|---|---|---|
| 1 | 相机只升降、不俯仰（`BikeKeyboardRide.ApplyMotion` 只改 `position.y`） | 视觉有垂直运动，前庭没有俯仰/重力变化 → 视觉-前庭冲突 | 电梯感、晕机感 |
| 2 | 大落差 3m 直接吸附（`Mathf.Abs(p.y - targetY) > 3f` 时 `p.y = targetY`） | 垂直位置瞬间跳变，加速度无穷大，前庭无法预期 | 过坡顶/坡底/桥接缝时突然一沉或一抬 |
| 3 | `groundMask = ~0`，向下射线打所有层 | 可能命中桥面、上层道路、建筑，而不是脚下路面 | 高度瞬间切换、上下“弹跳” |
| 4 | 速度只由功率决定，与坡度无关（`kph = 8 + power×0.16`） | 真实上坡会减速、下坡会加速；恒速+高度变化让视觉预期与身体感受矛盾 | 上坡像被“推上去”，下坡像“飘下去” |
| 5 | 地图包含桥梁/高架/环路/跳跃等陡坡与接缝 | 坡度变化率大 → 垂直加速度大 | 强刺激，最容易晕 |
| 6 | 地面平滑只做指数插值，不限制垂直速度/加速度 | 平滑解决抖动，但不限制突变 | 起伏时“浮沉” |
| 7 | 没有舒适暗角/视野收缩 | 外围光流全量进入，vection 更强 | 周边画面拉扯感 |
| 8 | MSAA 关闭、RenderScale=1.0、低模大色块 | 边缘闪烁/抖动；若掉帧更严重 | 画面“沙沙”抖，久了更晕 |
| 9 | 头部姿态与垂直运动叠加，无 late-latching/预测调优 | 头动与画面不同步，延迟被放大 | 头动时画面“拖” |
| 10 | HUD 下倾 22°，位于视线下方 | 坡道上低头看码表，视觉冲突叠加 | 看 HUD 更晕 |
| 11 | 坐姿水平，但虚拟坡度不改变身体姿态 | 真实上坡应前倾；身体没有对应反馈 | 姿态线索矛盾 |
| 12 | IPD/佩戴/个体差异 | 双眼图像不一致或前庭敏感 | 更容易晕 |

补充说明：

- **垂直方向比水平方向更容易诱发晕动症**。水平移动时人还能靠视觉光流“接受”前进；上下坡的垂直加速度是前庭系统最敏感的部分。
- **“相机只升降”是最关键的放大因素**：真实骑行上坡时，身体和车一起俯仰，视野地平线也变化；我们只有高度变化，大脑收到的信号是“身体在电梯里上下”，而不是“在骑车爬坡”。
- **“落差吸附”是第二关键**：任何瞬时位置跳变都会造成极强的眩晕，哪怕只有几厘米。
- **速度与坡度不联动**让大脑的“运动预期”落空：上坡视觉上应该变慢，实际速度不变，冲突叠加。

### 9.3 修改计划（按优先级；每完成一步重新打包对比）

#### P0：垂直运动限速/限加速度，去掉 3m 吸附

- **改哪里**：`Assets/Scripts/BikeKeyboardRide.cs` → `ApplyMotion`
- **怎么做**：
  - 记录上一帧的 Y，目标高度变化按“最大垂直速度（建议 1.2–1.5 m/s）+ 最大垂直加速度”限幅；
  - 删除 `> 3f` 直接吸附，改为限速过渡；
  - 地面高度突变超过阈值时，宁可短暂“悬浮”或忽略，也不要瞬移。
- **为什么**：垂直加速度是晕动症最强诱因；把“无界跳变”变成“可预期的缓慢变化”，前庭系统才能接受。
- **验收**：过坡顶/坡底/桥接缝无跳变；连续上下坡 5 分钟无明显“电梯感”。

#### P1：地面射线只认道路

- **改哪里**：`BikeKeyboardRide.IsOnRoad / HasGround / ApplyMotion`，以及 `groundMask`
- **怎么做**：
  - 射线命中后校验 `hit.collider.transform.IsChildOf(roadRoot)`；不是道路则忽略，沿用上一次有效高度；
  - 或为道路单独建 Layer，把 `groundMask` 限制到该层。
- **为什么**：当前 `groundMask=~0` 会命中高架/桥面/建筑，导致高度瞬间切换；这是“突然升降”的常见来源。
- **验收**：在高架/桥梁旁骑行不再突然升高/降低。

#### P2：坡度-速度联动

- **改哪里**：`BikeKeyboardRide.TargetSpeed`
- **怎么做**：
  - 用射线法线或前后采样计算坡度角；
  - 上坡乘 0.75–0.9，下坡乘 1.05–1.2（仍受最大速度限制）。
- **为什么**：真实骑行上坡减速、下坡加速；让视觉运动与身体预期一致，减少冲突。
- **验收**：上坡明显变慢、下坡略快；主观眩晕下降。

#### P3：舒适暗角（vignette）

- **改哪里**：新建 `Assets/Scripts/XR/ComfortVignette.cs`，挂在相机上；`RideUi` 增加开关。
- **怎么做**：
  - 相机前方一块全屏黑色渐变遮罩（中心透明、边缘黑），alpha 由速度/坡度/转向强度平滑驱动；
  - 只收窄视觉边缘，不改变 FOV、不旋转画面。
- **为什么**：减少外围光流是主流 VR 舒适方案，对 vection 最直接有效。
- **验收**：开启后上下坡眩晕明显降低；可一键关闭；不影响看 HUD。

#### P4：地平线策略 A/B（可选）

- 方案 A：相机保持水平（当前），只有高度变化；
- 方案 B：只让车体/车把轻微俯仰，相机仍保持水平（视觉提示，不转视角）；
- **为什么**：真实上坡身体前倾，但让相机俯仰会引入新的视觉-前庭冲突；车体俯仰能提供线索又不转视角。
- **验收**：两种模式各骑 5 分钟，选主观更舒适者。

#### P5：帧率与清晰度权衡

- 目标稳定 72fps；若不足，RenderScale 1.0→0.95、阴影距离 50→30、关闭不必要的后处理；
- MSAA 仍按 PICO 校验关闭（URP+GLES3+MultiPass 要求）。
- **为什么**：judder 会显著放大眩晕，稳定帧率比“更清晰”更重要。

#### P6：佩戴与适应

- 检查 IPD 与佩戴松紧；短时多次使用；可加风声/胎噪、远处固定参考物、虚拟鼻子等辅助。

### 9.4 总原则（为什么不继续“把世界钉死”）

- 已试过“相机完全不转、世界固定”：眩晕下降，但视角与前进方向不一致，实用性差（用户实测），且横向滑动仍可能诱发不适。
- 正确方向是**减少“没有身体动作对应的视觉运动”**，而不是让视觉与运动脱节。
- 优先级：先处理垂直加速度与错误高度来源（P0/P1），再处理视觉预期（P2），最后用暗角兜底（P3）。

### 9.5 参考文献

1. Reason, J. T., & Brand, J. J. (1975). *Motion Sickness*. Academic Press.（sensory conflict 理论）
2. LaViola, J. J. (2000). A discussion of cybersickness in virtual environments. *ACM SIGCHI Bulletin*, 32(1), 47–56. https://doi.org/10.1145/333329.333344
3. Keshavarz, B., & Hecht, H. (2011). Validating an efficient method to quantify motion sickness. *Human Factors*, 53(4), 415–426. https://doi.org/10.1177/0018720811403736
4. Palmisano, S., et al. (2015). Future challenges for vection research. *Frontiers in Psychology*, 6:193. https://doi.org/10.3389/fpsyg.2015.00193
5. Moullec, Y., et al. (2025). To Use or Not to Use Viewpoint Oscillations When Walking in VR? *IEEE TVCG*. https://doi.org/10.1109/TVCG.2024.3436858
6. Balancing the Virtual Path: Influence of Amplitude, Frequency, and Input Method on VR Locomotion (2026). *IEEE TVCG*. https://doi.org/10.1109/TVCG.2026.3680614
7. Factors affecting vection and motion sickness in a passive virtual reality driving simulation (2024). *Scientific Reports*. https://doi.org/10.1038/s41598-024-80778-4
8. Palmisano, S., et al. (2026). Contributions of headset IPD fit, vection and sway to cybersickness. *Applied Ergonomics*, 137:104821. https://doi.org/10.1016/j.apergo.2026.104821
9. Keshavarz, B., et al. (2026). Individual-difference factors in VIMS and vection. *J Vestib Res*, 36(4), 193–206. https://doi.org/10.1177/09574271251388971
10. Preregistered test of whether a virtual nose reduces cybersickness (2024). *Cognitive Research*. https://doi.org/10.1186/s41235-024-00593-3
11. Cross-modal synchrony between music and visual motion modulates vection and comfort in VR (2026). https://doi.org/10.1007/s10055-026-01356-9

### 9.6 状态

- **2026-10-20 已实施 P0 + P1（轻量版）+ 转向降速**，见下方记录；P2 在新的校园场景方案下不再需要，P3（暗角）待做。
- **已改（`BikeKeyboardRide.cs`）**：
  - P0：删除 `|Δy|>3m 立即吸附`，改为「指数平滑 + `maxVerticalSpeed=1.2 m/s` 限幅」，任何落差都按速度过渡，无瞬移；
  - P1：新增 `TryRaycastGround` 只认「朝上的水平面」（`minGroundNormalY=0.5`，排除建筑立面/桥侧面），`TryGetGround` 再叠加 `roadRoot`（`Map`）限定；空中墙判定仍用宽松版 `HasGround`，避免卡死在边界；
  - 转向：`turnSpeedDeg` 50 → 35（脚本默认值 + 场景序列化值都已改）。
- **未做**：P2（坡度-速度联动，新场景不需要）、P3（舒适暗角）、P4–P6。
- **实测结果（2026-10-20，用户主观评分）**：改前 **10 分**（很晕）→ 改后 **4 分**，降 6 分（60%）。用户判断剩余 4 分主要来自**素材低清/低模 + 画面抖动**，而非运动逻辑。
- **剩余 4 分的归因与对策**：① 边缘闪烁（MSAA 被禁 + 纹理 mip 关闭 + 低模大色块）→ 用 URP 后处理 FXAA 代替 MSAA、恢复 mip 或加 mip bias；② 无舒适暗角 → P3；③ 素材本身低清 → **新校园场景（8K 实拍、21.3 PPD）会直接消除这一项**。
- 建议：旧低模场景不再投入优化，只把 P3 暗角做成可复用组件，其余随新场景一起解决。

---

## 10. AI 协作规则（省 token 必读）

1. **先读本文件**，按 §4 路径直接打开目标文件；不要重新扫描整个工程。
2. 一次只做一个目标；用户说目标后，先给 3–6 步计划，再动手。
3. 不要重复已验证的步骤（见 §5 已完成）；不要重复已失败方案（见 §6）。
4. 修改 Unity 工程文件前，先 `Read` 确认上下文；改完在本文档“当前状态/变更记录”追加一行。
5. **不要修改**：Azure Kinect / PICO SDK 的驱动与安装目录、`ProjectSettings` 中的构建参数（除非任务明确要求，并记录）。
6. 用户执行 Unity 编译和打包（无自动化桥）；AI 负责改代码、给操作步骤、核对文件。
7. 回复用中文、简洁；代码注释可用中文；不要输出无关总结。
8. 每次任务结束更新本文档：日期、改了什么、验证结果、下一步。
9. 涉及硬件测试时，先给最短验证路径（能 1 分钟确认的先确认）。
10. 若信息不足，只问 1–3 个关键问题，避免长问卷。

### 会话恢复模板（用户直接复制）

```
按 D:\freebikeapk\AI文档\FreeBike_项目交接文档.md 继续。
下一步目标：<例如：A1 电池到了，把功率/踏频接进 PICO>
约束：不重复已完成内容；先给计划再改。
```

---

## 11. 变更记录

| 日期 | 内容 |
|---|---|
| 2026-12-14 | 按用户要求打包「非源码」资料包 `D:\freebike\FreeBike_项目资料包_2026-12-14.zip`（199 个文件，81.0 MB，解压 83.1 MB），供文员同学写材料使用：收录 `Docs/`（文档、报告、日志类文档、PDF、按页渲染图）、`Design/`（UI 设计稿、竞品参考、模型预览）、`Media/Stills`（8K 全景照片）、根 `README.md`，并新增包内导航 `00_资料包说明.txt`；剔除源视频（`Media/Video` 约 5.7 GB、`BranchTest` 切片）、源代码与工程文件（`Assets`/`Packages`/`ProjectSettings`/`NativePlugins`/`Tools`、`*.cs`/`*.py`/`*.unity` 等）、构建产物 `Releases`（APK + Windows 约 6 GB）、日志与临时目录。zip 以 UTF-8 文件名标志写入，中文名在资源管理器可正常显示；未改 Unity 工程与代码。 |
| 2026-12-14 | 归档二期技术建设方案精简版，补齐 11 月的数据接入与视频播放方案、调试报告和 UI 说明文档。同步更新交接文档及 Word 版，核对了方案正文、表格和 UI 预览图链接。二期功能仍处于规划阶段，下一步按方案开展基线测量。 |
| 2026-12-13 | 新增 PC 校园骑行启动台 Demo（`Tools/RideLauncherDemo`）：校园自然色系界面、PICO Connect/SteamVR 启动尝试、A1 桥接后台重连、网络和程序文件检查；全绿后需用户手动点击运行 FreeBike。Kinect 不纳入。Release 编译通过；桌面自动化审核拒绝运行新程序，尚未完成窗口实测。 |
| 2026-12-08 | 按用户要求核对 UI 单独交付包位置：当前独立包为 `Docs/AI/FreeBike_UI_交付包_2026-11-16(1)/FreeBike_UI_Delivery_2026-11-16/`，含 `01_source`、`02_docs`、`03_design`、`04_tools`；其中 `01_source/Assets/Scripts/UI` 已复制到工程 `Assets/Scripts/UI`，当前工程实际使用该目录，未修改 Unity 工程代码。 |
| 2026-11-27 | 新增 §14“高校交通安全教育与挑战杯方向”：核对国家教育数字化/交通安全教育政策与挑战杯章程，建议定位为高校校园骑行情境式安全教育与行为评估；明确现有 VR 骑行底座与未实现的教学功能，补充最小原型、对照试点指标、学生成果归属与实验合规要求。结论为“方向有契合点、值得孵化，但需先形成可演示闭环和真实试点证据”；未修改 Unity 工程。Word 版按 Markdown 重生成；渲染检查因环境缺少 LibreOffice 未完成。 |
| 2026-11-23 | **Unity 编辑器打开项目后卡顿/崩溃定位**：`Logs/Editor.log` 显示初次 AssetDatabase 导入约 15.0 秒、脚本编译约 3.7 秒，随后出现 `Fatal Error! d3d12: Unrecoverable GPU device error` 并触发 Crash。当前优先用 Unity 6000.6.6f1 的 `-force-d3d11` 启动参数绕过 D3D12 编辑器设备错误；未修改 PICO/Azure Kinect 驱动与项目构建配置。 |
| 2026-11-23 | **补充 UI 可视化调整边界**：确认当前主线 `CampusRideApp.BuildNewUi()` 运行时动态创建 16 个页面，`Assets/Resources/Prefabs/CampusRideUI.prefab` 目前只适合编辑主面板/HUD/RowTemplate 壳，直接改 Prefab 不会改变动态页面的子控件排版。新增 §12.13，记录 Prefab Mode、RectTransform、预览场景调整方式，以及后续把页面持久化为场景/Prefab 的重构要求。未改 Unity 脚本，未做 Unity 编译。 |
| 2026-11-17 | **骑行"每 5 秒卡一下"定位并修复，打包 freebike2.3**。排查证据：① 今早 08:47 用户实际跑的是 **2.1**（`Player.log` 首行 Mono path），串流已建立（SteamVR/OpenXR，PICO 4，**无线**，头显 **90Hz**，骑行 87s）；② `D:\Steam\config\steamvr.vrsettings` 里 `supersampleScale=0.32`、`gpuSpeedRenderTargetScale=0.56`，每眼分辨率从昨晚 2496² 掉到 1764² → GPU 帧时间超预算被自动降分辨率；③ PICO Connect 日志显示骑行期间反复 `start/stop_stream_desktop`（捕获 3200×2000@60、9.2Mbps 投 EPSON 投影仪），与 VR 串流抢 NVENC 和 WiFi；④ 两份 `a1_bridge.py` 同时发 UDP 50506（功率值来回跳）；⑤ 日志无一条「段尾到了，下一段还没预热好」→ 预热没失败。**根因**：用户反馈"大约每 5 秒卡一下"= 切段帧 hitch —— 14 段切片 **moov 全在文件尾**（每段 60–84MB），`Prepare()` 要 seek 到尾部读索引；而旧 `Cut()` 在切段那一帧同时做 `Stop()` 旧段 + `Prepare()` 下一段，解码器拆解/初始化全压在这一帧。**修复**：① 14 段无损 remux `-c copy -movflags +faststart`（原片备份 `BranchTest/Test6K/_orig_nofs/`，校验 300 帧 / 5.01s / 6400×3200 / 59.94fps / 码率与原片一致）；② `VideoRouteManager` 切段帧只 `Pause()` 旧段，`Stop()+Prepare()` 延后到 `prepareDelayAfterCut=0.6s` 由新增 `PollDeferredPrepare()` 执行，并加 `logCutTiming`：每段一行「切到 segN｜切段帧 Xms｜该段预热 Yms」（切段帧开销体现在下一帧 deltaTime，故延后一帧打）。**`PanoBikeSpeed.cs`/BLE 零改动**。编译 0 错误，batchmode Succeeded（`Tools/build_win23_2026-11-17.log`），产物 `Releases/Windows/freebike2.3_2026-11-17/freebike.exe`，`Releases/README.md` 已同步。**待实测**：骑 ≥60s 后看 Player.log 的切段帧 ms；若仍高，下一步候选 = 图形 API 改 D3D11（VideoPlayer 走 Media Foundation/D3D11，D3D12 每帧跨 API 共享 6K 纹理）、关桌面投屏、只留一份桥接、USB3 串流。**另一独立问题未解**：90Hz 头显 vs 59.94fps 视频是 3:2 节奏抖动（与切段 hitch 不同），根治需把素材重转 90fps 或 45fps。 |
| 2026-11-16 | **UI 交付包全量替换 + Windows 版 freebike2.2 打包成功**：按 `Docs/AI/FreeBike_UI_交付包_2026-11-16(1)` 把 31 个 UI 脚本复制进 `Assets/Scripts/UI`（UiRouter 14 态状态机 + 16 屏 + UiInputNavigator + UiSpaceController + UiMenuBackdrop + UiBridge + FreeBikeUiKit/Icons 等），编辑器预览菜单 `Assets/Editor/FreeBikeUiPreview.cs`。`CampusRideApp.cs` 重写为「视频链路 + 功率配置 + 菜单/骑行空间切换」胶水：删掉旧 Home/Pause Canvas 与三态机，运行时装配全部屏幕（BuildNewUi），`UiRouter.showBootOnStart` 改 public，`UiBridge` 扩展真实结算（时长/距离/平均速度/最大心率）与 PlayerPrefs 报告持久化（key `freebike.reports.v1`，报告列表/详情已接）。**视频与 BLE 链路零改动**：`PanoBikeSpeed.cs`/`VideoRouteManager.cs` 未动，骑行空间仍是原 PanoSphere + 6K 分流（`UiSpaceController.rideSpace=null`，菜单空间为半径 30 内表面球贴 Resources/homepage）；视频策略靠胶水 `bike.controlPlaybackState` + `route.PauseAll/Resume/Restart` 按 UI 状态切换（暂停/结算冻结画面），**输入沿用 InputRouter**（UiInputNavigator 优先级 InputRouter > XR 直读 > 键盘，手柄映射不变）。编译 0 错误（`Tools/compile_ui_2026-11-16.log`）；batchmode 打包 Succeeded（`Tools/build_win22_2026-11-16.log`），产物 `Releases/Windows/freebike2.2_2026-11-16/freebike.exe`，`Releases/README.md` 已同步。待用户实机验证新 UI 全流程；PICO Connect 串流会话仍未建立（SteamVR 报 No headset detected）。 |
| 2026-11-16 | **Windows 版 freebike2.1 命令行打包成功**：Unity 6000.6.6f1 batchmode（`-buildTarget Win64 -executeMethod BuildWindowsCampusRide.Build`，日志 `Tools/build_win_2026-11-16.log`），产物 `Releases/Windows/freebike2.1_2026-11-16/freebike.exe`。构建脚本输出目录改为版本化命名并支持 batchmode 退出码。内容 = 6K 切片分流播放（读开发机 `BranchTest/Test6K`）+ PC 串流（PICO Connect→SteamVR→OpenXR）；**交互完全沿用前版**（CampusRideApp/InputRouter 未动，仅非编辑器分支 SimpleLook 改为 XR 未激活时保留）。桥接默认 127.0.0.1 即达。注意：batchmode 已把工程平台切到 Win64，下次打 Android 需在编辑器切回。`Releases/README.md` 已同步。待用户串流实测。 |
| 2026-11-16 | **部署路线改为 PC 打包 + PICO 串流**（用户决定，替代头显独立 APK 方案）：Windows 版直接用开发机切片目录 `BranchTest/Test6K`，桥接默认 127.0.0.1 即达，无需拷文件/改 IP。XR 已确认 Standalone=OpenXRLoader+KHR Simple Controller，串流走 PICO Connect→SteamVR→OpenXR。`CampusRideApp` 非编辑器分支改为：XR 未激活时保留 `SimpleLook` 鼠标视角（显示器调试），XR 激活后自动关闭避免与头追冲突。上一条的头显私有目录解析、桥接目标 IP 参数、`拷贝切片到头显.cmd` 保留备用（将来独立 APK 仍可用）。待用户 Windows 打包 + 串流实测。 |
| 2026-11-16 | **分流播放编辑器实跑通过，准备 PICO 打包**：① `VideoRouteManager.ResolveFolder` 增加头显目录 `persistentDataPath/Tracks6K`（Android 上 StreamingAssets 在 APK 压缩包内不能直接播，切片不进 APK，用 adb/SMB 拷入应用私有目录）；② `Tools/A1/a1_bridge.py` 增加可选目标 IP 参数（`python a1_bridge.py <头显IP>`，默认仍 127.0.0.1，BLE 订阅与 UDP 协议零改动），`启动骑行台桥接.cmd` 透传 `%1`；③ 新增 `Tools/A1/拷贝切片到头显.cmd`（adb push 14 段约 900 MB 到 `/sdcard/Android/data/com.freebike.ride/files/Tracks6K`）。头显实时链路：A1 →BLE→ PC 桥接 →UDP 50506→ 头显 IP（`PanoBikeSpeed` 监听 `IPAddress.Any`，无需改）。打包沿用现有 Android 配置（包名 `com.freebike.ride`、IL2CPP/ARM64、GLES3、MSAA 关，只启用 panoTest），不动 PICO SDK。待用户打包实机验证。 |
| 2026-11-16 | **主程序换成 6K 切片分流播放（BLE 链路零改动）**：新增 `Assets/Scripts/Video/VideoRouteManager.cs`（TrackPlaybackTest 验证过的双播放器预热/硬切/前向回收核心转正式），`CampusRideApp` 启动时在 PanoSphere 上挂载并优先走分流：自动扫 `BranchTest/Test6K/seg_*.mp4`（14×5s，打包回退目录 StreamingAssets/Tracks6K），RT=6400×3200。**`PanoBikeSpeed.cs` 一行未改**：UDP 50506/BLE 功率→playbackSpeed/停踩暂停逻辑原样，硬切瞬间由 manager 把 `bike.video` 引用换到新 front 并拷贝播放速度、延续播放状态。切片缺失/解码失败自动回退原单文件 `6k60fps_hevc.mp4` 逻辑（原回退字段保留）。待用户在 Unity 实跑验证。 |
| 2026-11-16 | **6K60 素材切片并接入分流加载**：`Media/Video/6k60fps.mp4`（6400×3200 / 59.94fps / H.264 / yuvj420p / 359 Mbps，属错误导出格式）按方案 §4 转码为 HEVC 100 Mbps GOP=60 yuv420p(tv) 母版（裁整 70s）→ 无损切 14×5s，逐段校验，存 `BranchTest/Test6K/`（含 `_master_play.mp4`、`verify.csv`）。`TrackPlaybackTest.TrackDefinition` 新增源分辨率字段，`SelectTrack` 按赛道分辨率重建 RT（6K=6400×3200，8K=7680×3840）；场景生成器预置 5 条赛道：1=6K 14 段连续、2=6K 28 段循环、3/4/5=原 8K 4/20/40 段。需在 Unity 里重跑菜单 `FreeBike/赛道测试/创建赛道播放测试场景` 生成新场景后实跑。 |
| 2026-11-16 | 新增《FreeBike_视频分流与赛道播放方案_2026-11-16.md》：把「路网（节点+路段）→ 赛道」素材模型、拍摄规范（8K 2D 59.94fps HEVC、手动曝光、关 HDR/i-Log/FlowState、段首尾静止）、Stitcher 导出参数、ffmpeg 转码/切段/校验命令、双播放器硬切状态机与三机制验证方法、路口安全教育（静态全景+虚拟行人+判定+评分）、已知问题（球面细分导致直线弯折、RT 尺寸导致模糊）与规格决策记录全部整理成文。本文档 §12.10 的实测数据与待办已并入该方案。 |
| 2026-11-13 | **8K60 播放链路实测通过**：Pro 2 导出 8K 单目 59.94fps HEVC（187 Mbps）→ ffmpeg 转 100 Mbps GOP=60 → 切 4×5s；`TrackPlaybackTest` 在 4060 Laptop 上跑通双播放器硬切：prepare 265ms、提前量 4.6s、卡顿 0、掉帧 0、内存/显存 916/892 MB。**关键修正：解码纹理 RT 必须按源尺寸建（7680×3840），用默认 4096×2048 会明显糊。** 同时查明 `test01.mp4` 为错误导出（H.264 Baseline / 503 Mbps / yuvj420p），不可用。新增趋势日志（每 10 段打印内存/显存增量）与显存泄漏告警。 |
| 2026-11-12 | 清理工程：删除未被 `panoTest` 引用的 3D 资源包 `BrokenVector`（含旧 3D 场景 `Low Poly Road Pack Demo.unity`）、`Urban_Props_Pack_Rozity`、`Polyeler`、`Environment`、`TutorialInfo`、空目录 `Video`，以及废弃场景 `Scenes/SampleScene.unity`、`Scenes/panoTest.unity.bak_direct_video`；同步清理 `EditorBuildSettings.asset` 中的失效场景条目。Assets 由约 173 MB 降到 21 MB。删除前已核对：`panoTest` 仅引用 6 个资源（`Models/Cockpit` 两个、`PanoMat.mat`、4 个脚本），代码无按路径引用。保留 `PicoVideoBenchmark.unity`、`_Recovery/0.unity`（当日崩溃自动保存）。 |
| 2026-11-12 | 明确“视频分流”真实模型：校园地图上可点亮的道路 + 预置赛道，玩家选一条后按预写顺序流式播放（非路口按钮选方向）。据此重建验证夹具：`Assets/Scripts/Video/TrackPlaybackTest.cs`（双播放器一路播一路预热到第 1 帧后暂停、**段间硬切不淡化**、切后立即释放旧段，统计选路延迟/Prepare/提前量/起播帧偏移/卡顿/内存显存）、`Assets/Editor/TrackPlaybackTestSceneBuilder.cs`（菜单 `FreeBike/赛道测试/创建赛道播放测试场景`，预置 4/20/40 段三条赛道）。`BlitCrossFade.shader` 保留但当前不用。测试切片在 `D:\freebike\BranchTest\`（约 1.2 GB，非 Assets）。待用户实跑记录数据。 |
| 2026-11-11 | 完成树莓派 ANTUSB2 + ThinkRider A1（设备 `55189`）到 PC 的 UDP `50506` 联调；确认 PC `192.168.31.212`、树莓派 `192.168.31.105`、20 Hz JSON 数据包和 Windows 防火墙规则均正常。新增并更新 `Docs/AI/关于数据通信.md`，明确 Python 接收器仅用于测试，后续由 Unity 独占端口；Unity 接收器待下一阶段实现。 |
| 2026-11-10 | 归档物理按钮选择路线版方案（Markdown 变更说明 + Word 新方案）至 `Docs/AI/`；主线下一步更新为时间轴路口触发、按钮选路、按需分段播放，配套 Word 版同步生成。|
| 2026-10-17 | UI 框架（RideUi/InputRouter/MenuPanel/RideSettings/RideSession）、桌面试玩通过 |
| 2026-10-18 | PICO SDK 3.4.0 接入、Android 配置、XR 场景化、APK 构建与装机、日工作报告 |
| 2026-10-19 | 头部追踪修复、占位自行车、Kinect 骨骼验证与转向服务、手柄调试模式、清晰度 1.0、转向方案两次调整 |
| 2026-10-19 | 本文档建立；下一步等待纽扣电池 → A1 BLE → Kinect 姿态链路 → 学校场景 → 跑步 |
| 2026-10-19 | 新增 §9 坡道眩晕专项：原因（垂直 vection/相机只升降/落差吸附/射线命中桥面/速度不联动）、修改计划 P0–P6、参考文献；状态：未实现 |
| 2026-10-20 | 校园场景方案定型：放弃建模，改「实拍 360 图片序列 + 沿路线重放 + 分块加载」；产出《方案对照与选型_江汉大学VR骑行》(md/docx) 于 `D:\freebikeapk\Resources`；依据 VZfit / 3DGS / Cesium / 广西交院航测 等调研；AI 产物目录改为 `Resources` |
| 2026-10-20 | 核实 PICO 4 Pro 官方参数：512GB UFS3.1 / 8GB RAM / 2160×2160 / 20.6 PPD / 105° / 眼动追踪+视线追踪渲染 / Wi-Fi 6；结论改为「本地全量预装优先，服务器只做备份/换场景/共享」；8K 全景 ≈21.3 PPD，刚好 1:1 |
| 2026-10-20 | 新增队友：产出《开发环境安装清单_新队友.md》（Unity 6000.6.6f1 + Android 模块、.NET 10.0.402、AK SDK 1.4.2 / BodyTracking 1.1.2、绝对路径待改点、自检清单） |
| 2026-10-20 | 眩晕 P0/P1 落地：`BikeKeyboardRide` 去掉 3m 瞬移吸附（改 1.2 m/s 垂直限速）、地面射线只认水平朝向面 + roadRoot 限定、`turnSpeedDeg` 50→35（脚本+场景均已改）；**实测眩晕 10 → 4 分**（testbike1.6），剩余归因为低模/闪烁 |
| 2026-10-20 | 下载 6 张真实等距柱状测试全景（5.3K–14.4K，CC BY-SA，Wikimedia，经 Clash 代理）到 `Resources\TestPano`，用于 `PanoramaRoute` 管线验证；四个街景源调研结论（Mapillary 需 token / KartaView 需 key / Panoramax 该区域无 360 / Wikimedia 文件服务器被墙）记录在《测试素材说明_全景替身数据.md》 |
| 2026-10-21 | 新建《UI交互》交接包（`Resources\UI交互\`）：复制 UI 相关 7 个脚本 + 字体，撰写《PICO_UI交互实现指南》（四种输入方式、射线五步、尺寸/字号换算、性能与坑、一周计划），交给负责 UI 的同学 |
| 2026-10-25 | 校园 360 PC VR Demo 成型：`panoTest` 场景 + `CampusRideApp`（主菜单/双模式/HUD/心率报警/补水弹幕/总结/JSON 报告/五语言）、A1 UDP 50506 + W/S 回退；菜单改用 360 校园图独立内球，homepage 导入上限 8192；修正心率漂移模型、骑行计时、平均心率、模拟心率标识；Build 场景列表只启用 panoTest；`runInBackground=1`。详见 §12 |
| 2026-10-26 | 科技风可编辑 UI Prefab 已生成并导入 Unity：`Assets/Resources/Prefabs/CampusRideUI.prefab`；`CampusRideApp` 优先加载 Prefab，RowTemplate 统一生成菜单行；交接位置见 §12.6。 |
| 2026-10-26 | 最新 UI 交互修订：HUD 改为视野正中偏下，暂停时合并到暂停面板；菜单/暂停/准备/设置/总结页加入可调深蓝遮罩；移除设置页重置 HUD 按钮；Grip 面板平移扩展为所有非骑行页面；Trigger 为唯一手柄确认，摇杆不再做 VR 菜单导航；新增 `FreeBikeControllerRays` 显示双手控制器位置/射线并支持射线悬停选择；接入 `nighttest360vidio.mp4` 编辑器调试路径和 StreamingAssets 备份。已用生成的 Assembly-CSharp 工程做静态编译校验；完整 Unity 编译待用户打开编辑器。|
| 2026-10-26 | 科技风 UI 交互落地：`CampusRideApp` 主面板改为独立世界空间 Canvas，加入冰青描边与顶部/底部光带；HUD 同步加入深色玻璃底、冰青描边和光带；运动入口改为“运动准备页”；`InputRouter` 增加左右手 Grip 按下/释放与手柄位姿；主页/运动准备页支持单手或双手 Grip 平移主面板，双手以中点平移，固定旋转/缩放，距离限制 1.6–3.2m，松手保留位置且重启恢复默认；新增 `CampusRideApp` Inspector 布局参数，可手动调整主面板尺寸、偏移、距离、颜色、字号、行按钮和 HUD 默认位置；主面板位置未写入 PlayerPrefs。已在 Unity 6000.6.6f1 编辑器 Play 验证 Prefab 实例化与脚本引用；待 PICO 4 Pro 实机验证。|
| 2026-10-26 | 追加 PICO XR 输入兼容性兜底：Trigger/Grip 同时读取按钮与模拟轴（阈值 0.75），保持 Trigger 为唯一确认键；静态检查确认 Unity 日志已生成 Assembly-CSharp.dll、无 error CS，调试视频绝对路径配置成功，StreamingAssets 备份存在。界面自动化验证因实体 Escape 中断，PICO 4 Pro 射线/Grip 仍需实机确认。|
| 2026-10-26 | 按用户要求撤回主页深蓝蒙版：`ShowMenu()` 现在关闭 `DeepBlueMenuOverlay`，主页显示原始 360 背景；运动准备、设置、帮助、报告、暂停、总结页继续保留蒙版。|
| 2026-11-01 | 明确自行车固定在室内骑行台；转向控制器首版采用 AS5600 + 径向磁铁 + ESP32-C3/STM32 开发板验证，后续升级 AS5048A 并设计独立 PCB；采购和安装避坑见 §13.1。|
| 2026-11-01 | 清理交接文档中的非项目内容；第 13 节仅保留转向传感器采购、安装、PCB 架构与实施状态，Word 版同步更新。|
| 2026-11-03 | 更新校园 VR 场景方向：普通道路用 360 全景视频，路口用小范围真实 3D 场景并以全景照片作远景背景；补充转向、转场预加载和 PICO 实机性能验证步骤，Word 版同步更新。|
| 2026-11-09 | 根据当前交接状态生成简版《FreeBike_调试报告_2026-11-09.docx》，加入校园全景与 UI 流程图片；报告记录当前已完成项、PICO/A1/Kinect 待实测项及单路口原型下一步。|

---

## 12. 校园 360 PC VR Demo（当前主线，2026-10-25）

### 12.1 运行形态

- PC 端 Unity 渲染，PICO 4 Pro 通过 **PICO 互联 / PICO Connect + SteamVR + OpenXR** 显示；不是旧 PICO Link，也不是头显独立 APK。
- 360 视频贴到 PanoSphere 内表面；A1 功率由 PC 上的 Python BLE 桥接发 UDP 50506；无 A1 时 W/S 键盘回退。

### 12.2 关键文件

| 文件 | 说明 |
|---|---|
| `D:\freebike\Assets\Scenes\panoTest.unity` | 当前唯一启用的构建场景；含 Camera、PanoSphere、`CampusRideApp` 根物体（InputRouter + CampusRideApp） |
| `Assets\Scripts\App\CampusRideApp.cs` | 主控胶水（2026-11-16 重写）：视频分流/单文件回退、功率链路配置、运行时装配新 UI（BuildNewUi）、菜单/骑行空间切换；旧菜单/HUD/报告代码已删 |
| `Assets\Scripts\UI\`（31 个脚本） | UI 交付包全量：`UiRouter`（状态机）、`UiBridge`（功率→HUD/结算/报告 glue）、`UiInputNavigator`、`UiSpaceController`、`UiMenuBackdrop`、`UiScreen`/`FreeBikeUiKit`/`FreeBikeIcons`、MenuScreens/RideScreens/SummaryScreens、`BootScreenUI`、`BranchSelectionUI` |
| `Assets\Scripts\Video\VideoRouteManager.cs` | 6K 切片双播放器分流播放（预热/硬切/前向回收），失败回退单文件；`CampusRideApp` 启动时挂在 PanoSphere 上 |
| `Assets\Editor\FreeBikeUiPreview.cs` | 编辑器菜单 `FreeBike/UI 预览 ①–⑩`，单独预览各屏 |
| `Assets\Scripts\App\InputRouter.cs` | 手柄/键盘统一输入；摇杆、Trigger、B、Grip |
| `Assets\Scripts\PanoBikeSpeed.cs` | UDP 50506 接收 A1 功率；驱动视频播放速度；<5W 暂停；W/S 回退 |
| `Assets\Resources\homepage.jpg` | 主菜单 360 校园全景（源 `D:\freebike\Media\Stills\homepage_source.jpg`，导入上限 8192） |
| `D:\freebike\BranchTest\Test6K\seg_*.mp4` | 当前主视频：14×5s 6K HEVC 切片，**已 moov 前置（faststart）**；原片备份在 `_orig_nofs/` 子目录（不被 `seg_*.mp4` 顶层扫描匹配）。今后新切片必须带 `-movflags +faststart`，否则每次 Prepare 要 seek 到文件尾读索引 → 切段卡顿 |
| `D:\freebike\Media\Video\6k60fps_hevc.mp4` | 分流失败时的单文件回退视频（`CampusRideApp.externalVideoPath`） |
| `D:\freebike\Tools\A1\a1_bridge.py` | A1 BLE → UDP 50506 桥接 |
| `D:\freebike\Docs\RuntimeReports\CyclingReport\` | 旧版运动报告 JSON 目录（新 UI 改用 PlayerPrefs `freebike.reports.v1`，此目录不再写入） |

### 12.3 交互与规则（2026-11-16 UI 交付包版）

- **输入**：`UiInputNavigator` 每帧把输入转发给当前可见屏幕，优先级 `InputRouter.I`（主线场景，手柄映射沿用前版）> XR 手柄直读 > 键盘。摇杆左右/上下或 A/D、W/S 移动选项（死区 0.55 + 首次延迟 0.38s + 重复 0.16s）；Trigger/主键或 Enter/Space 确认；B/次键或 Esc 返回。**不再用手柄射线点菜单**（`FreeBikeControllerRays` 启动即关）。
- **状态机**：`UiRouter` 14 态 —— Boot / Menu / Prep / Countdown / Riding / Paused / Summary / ImmersiveRiding / ImmersiveSummary / Settings / Help / Reports / ReportDetail / ExitConfirm；模态页记录 `modalReturnState`，返回回到来源页。
- **空间**：菜单组（Boot/Menu/Prep/Settings/Help/Reports/ReportDetail/Summary/ImmersiveSummary/ExitConfirm）只显示「菜单空间」= 相机子物体半径 30 内表面球贴 `Resources/homepage`；Countdown 起显示骑行空间（原 PanoSphere + 6K 分流视频）。`UiSpaceController` 只开关 renderer，不 SetActive，避免 Prepare 重跑。
- **视频策略（胶水，不改功率脚本）**：`CampusRideApp.OnUiState` 里 Countdown/ImmersiveRiding → `route.Restart()+PauseAll()`（回第 1 段冻结）；Riding/ImmersiveRiding → `bike.controlPlaybackState=true` + `route.Resume()`，由 A1 功率开播；其余状态 `controlPlaybackState=false` + `PauseAll()`，画面冻结。
- **HUD**：`UiBridge.pushHudFromBike=true`，速度 = `sqrt(power/300)*24` km/h，心率仍为模拟值（110 + clamp01(power/250)*60，非医疗数据）；Paused/Summary 期间冻结累计。骑行中可进 HudAdjust 调整位置。
- **结算与报告**：Summary 显示时长/最大心率/距离/平均速度（真实累计），可保存报告；报告存 PlayerPrefs `freebike.reports.v1`（JsonUtility），Reports 列表 + ReportDetail 详情已接。**旧版 JSON 目录 `Docs/RuntimeReports/CyclingReport` 不再写入**。
- **退出**：ExitConfirm 确认后 `quitOnExitConfirmed=true` 直接退出应用。
- 旧版的 Grip 平移面板、五语言切换、补水弹幕、130 心率红色报警随旧 `CampusRideApp` 一并移除（新 UI 未实现，需要时另做）。

### 12.4 构建前检查

1. Unity 6000.6.6f1 打开 `D:\freebike`，等编译完成（Console 不应有 `error CS`）。
2. Build Profiles / Build Settings 场景列表只勾选 `Assets/Scenes/panoTest.unity`；`PicoVideoBenchmark`、`SampleScene`、低模 Demo 均不勾。
3. Target Platform 选 Windows（PC VR），XR Plug-in Management 按当前 PICO Connect + SteamVR 的 OpenXR 配置；`Run In Background` 已开启（代码里也强制开启）。
4. 打包输出由 `Assets/Editor/BuildWindowsCampusRide.cs` 固定为版本化目录（当前 `Releases\Windows\freebike2.3_2026-11-17\freebike.exe`）；菜单 `FreeBike/Build Windows Campus Ride`，或 batchmode `-buildTarget Win64 -executeMethod BuildWindowsCampusRide.Build`（需先关编辑器）。
5. 先编辑器 Play 用键盘（WASD/方向键 + Enter/Esc）走通新 UI 全流程，再双击 `Tools/A1/启动骑行台桥接.cmd` 验证功率驱动视频，最后进头显测手柄与串流。

### 12.5 已知限制 / 下一步

- **PICO 无线连接仍未解决**：PC IP 192.168.31.210，头显与 PC 需同网段；优先用网线/路由器 5GHz，检查专用网络、防火墙、AP 隔离，并在头显启动 PICO 互联、PC 启动 PICO Connect + SteamVR。
- 当前视频是夜间测试片，正式演示前替换为校园白天 360 视频（保持 4K H.264、等距柱状、2:1）。
- A1 不接时只能 W/S；正式演示前先运行 `a1_bridge.py` 并用 UDP 50506 确认功率。
- 菜单使用 `FreeBikeControllerRays` 显示左右手柄位置与射线，射线悬停行并由 Trigger 确认；实现基于工程已安装的 Unity XR 原生接口，不调用未确认的 PICO 私有 API。`CampusRideUI.prefab` 已生成，运行时优先加载该 Prefab；如资源缺失才回退旧 UI。
- 报告路径是 Windows 绝对路径；若改到头显独立 APK 需改为 `Application.persistentDataPath`。

### 12.6 可视化 UI 接手方式（2026-10-26）

- Prefab：`D:\freebike\Assets\Resources\Prefabs\CampusRideUI.prefab`
- 重新生成：Unity 菜单 `Tools > Campus Ride > Create Editable UI Prefab`。
- 主面板：Prefab Mode 中打开 `MainPanel`，可直接编辑 RectTransform、颜色、字号、间距。
- 标题/说明：`MainPanel/Title`、`MainPanel/Subtitle`、`MainPanel/Body`。
- 统一按钮样式：`MainPanel/Rows/RowTemplate`；运行时每个菜单行从该模板复制，调整一次即可统一所有入口。
- HUD：`RideHUD/HrCard`、`RideHUD/TimeCard`、`RideHUD/DistCard`；可直接调整卡片位置、宽高、描边颜色、字号。
- 科技切角：选中 `MainPanel/CutCornerFrame` 或各卡片的 `Frame`，修改 `Corner Cut`、`Thickness`、`Color`。
- 反馈：`Danmaku/Text`、`HeartAlert/Text` 可调整位置、字体、颜色和背景。
- `CampusRideApp` 会在运行时从 `Resources/Prefabs/CampusRideUI` 自动实例化，并把 HUD/弹幕挂到头显相机；主面板位置不写入 PlayerPrefs，便于上线前确定默认值。
- 设计建议：保留深海军蓝底 `#051421`、冰青描边 `#22D3EE`、主文字 `#EEF7FC`、次文字 `#96BEC9`、警示红 `#FF4D4D`。

### 12.7 本次补充（2026-10-26）

- 清理旧交互文案与废弃 HUD 调整状态：帮助页各语言改为“射线悬停 + 食指 Trigger 确认 + B 返回/暂停 + Grip 全局移动主面板”。
- 删除旧的 `AdjustHud` 状态与摇杆调 HUD 逻辑；主面板仅在骑行期间锁定，其他页面均可通过 Grip 调整。

### 12.8 校园路线的全景视频与 3D 路口混合方案（2026-11-03，已确定，待原型验证）

- 普通道路继续播放 360° 全景视频，保留实拍路线的真实感，并控制场景制作量和设备资源占用。
- 在岔路口建立一个范围受控的小型真实 3D 场景，至少包含路面、路口标线和近处少量建筑。骑行者进入该区域后，车把转向传感器连续控制虚拟方向和行进轨迹；不把左、直、右选择实现为到岔口后瞬间切换整段视频。
- 路口周边较远的环境使用从固定拍摄点采集的 360° 全景照片作为背景。该照片只提供远景视觉，不随骑行者平移产生正确视差，因此应把可活动范围限制在由 3D 几何覆盖的区域内。
- 根据骑行者在 3D 路口内实际驶出的出口，切换到对应的左转、直行或右转 360° 全景视频。进入和离开 3D 区域时使用短淡化/渐变衔接，避免硬切造成的画面跳变。
- 为降低转场卡顿，在当前全景视频播放期间预加载路口资源；路口资源准备完成后再触发进入切换。离开路口后释放不再需要的资源，并在 PICO 上实测实际帧率、内存与切换耗时。
- 性能策略：制作端 RTX 4060 用于开发和烘焙；最终约束是 PICO 头显。先做一个小路口、少量近景模型和受控分辨率的全景背景，使用移动端纹理压缩；若实测掉帧或内存过高，优先缩小 3D 活动范围、减少近景模型和降低背景照片分辨率。
- 最小验证路线：接近路口的全景视频 → 小型 3D 路口内连续转向 → 左/直/右出口全景视频。先在 PC 验证路径判定、视频对应关系和转场，再部署到 PICO 测性能与舒适度。
- 当前状态：这是本次讨论确定的技术方向，尚未修改 Unity 场景或实现路口切换；不采用 3D Gaussian Splatting。下一步先整理一个路口的拍摄素材、几何范围与出口视频映射，再实现原型。

### 12.9 第一阶段路线选择方案更新（2026-11-10）

- 最新方案文档：`Docs/AI/FreeBike_方案变更说明_物理按钮选择路线版_2026-11-10.md`；配套 Word 新方案：`Docs/AI/FreeBike_新方案_物理按钮选择路线版.docx`。
- 第一阶段改为：360° 2D 全景视频按时间轴触发路口等待，体验者通过物理按钮选择左/直/右，只按选择结果加载对应转向视频，并按需分段播放。
- PC VR 串流与 PICO 4 Pro 独立运行均为目标；单 VideoPlayer、按钮硬件和 BLE HID 兼容等仍需原型/实机验证，不视为已完成。
- 该方案更新第一阶段的路线选择范围；§12.8 的小型 3D 路口方案保留为历史讨论，不再作为当前第一阶段下一步。

### 12.10 赛道顺序播放验证夹具（2026-11-12）

> **完整方案已整理成独立文档：`Docs/AI/FreeBike_视频分流与赛道播放方案_2026-11-16.md`（素材模型 / 拍摄规范 / 后期管线 / 播放实现 / 路口教学 / 已知问题）。本节只保留夹具与实测记录。**

> 2026-11-12 二次澄清后的模型（以本节为准，取代“路口按钮选方向”的理解）：把校园地图抽成赛道图，有视频的道路在地图上可点亮；**玩家从预置赛道里选一条**，每条赛道背后的视频顺序是提前写好的；选完即按顺序流式播放，长赛道（十几分钟以上）不允许一次性全部加载。
> 因此本阶段验证对象不是“路口选方向”，而是：**选路→起播延迟、段与段的衔接、滚动预加载、长时间播放的内存稳定**。

| 文件 | 作用 |
|---|---|
| `Assets/Scripts/Video/TrackPlaybackTest.cs` | 赛道播放核心：两个 VideoPlayer（一路播 + 一路预备）。**段间硬切，不做淡化**：下一段提前 Prepare → 开播取出第 1 帧后立刻暂停 → 段尾到点只换纹理引用并续播，旧段立刻释放。统计选路→首帧、每段 Prepare、提前量（lead）、起播帧偏移、段尾卡顿、掉帧、内存/显存 |
| `Assets/Shaders/BlitCrossFade.shader` | 交叉淡化用的混合 Shader。**当前方案不用**（硬切只需要两张 RT 互切），保留备用 |
| `Assets/Editor/TrackPlaybackTestSceneBuilder.cs` | 菜单 `FreeBike/赛道测试/创建赛道播放测试场景`，生成 `Assets/Scenes/TrackPlaybackTest.unity`（不勾选进 Build，不影响打包），预置 5 条赛道：6K 14 段连续 / 6K 28 段循环 / 8K 4 段 / 8K 20 段 / 8K 40 段（循环赛道用素材段拼长，只用于压力测试） |
| `D:\freebike\BranchTest\*.mp4` | 测试切片（6400×3200 HEVC，15–17 s）：`seg1_approach` / `seg2_left` / `seg3_straight` / `seg4_right` / `seg1_dup`（同内容对照，未使用） |

用法：菜单生成场景 → Play，自动播放第 1 条赛道（6K）；`1-5` 换赛道、`空格` 暂停、`R` 重跑。每次硬切打一行日志，CSV 写 `Application.persistentDataPath\track_playback_results.csv`。

硬切方案的两个前提（必须由素材保证）：
1. **接缝画面一致**：第 N 段最后一帧与第 N+1 段第一帧的机位、朝向、地平线、曝光要能接上，否则任何代码都救不了。
2. **切点无跳帧**：当前实现把下一段预热后停在约第 1 帧，切过去会跳过约 1 帧（16 ms）；要绝对零跳帧需改成 `playbackSpeed=0` 预热或对切点做 `frame=0` 精确定位，等实测量到能看见跳变再做。

判读标准（先在 PC 编辑器测，再去 PICO 独立版）：
- 选路→首帧 ≤ 500 ms，且每段 `early=True`、`lead` 为正 → 双播放器 + 一路预加载够用。
- 出现 `early=False` 或 `stall>0` → Prepare 慢于段长节奏，要提高提前量（更早开始准备、或多播放器/多段缓冲），或降码率。
- 40 段跑完后内存/显存明显爬升不回落 → 存在泄漏，长赛道不可用。
注意：夹具用绝对 Windows 路径，只适合 PC 验证；PICO 独立版需把切片放进 `StreamingAssets` 或 `persistentDataPath` 并重新评估双路 6K 解码。

**实测结果（2026-11-13，RTX 4060 Laptop 8G / 32G RAM，真 8K60 HEVC 100 Mbps 素材，4 段 ×5s）**：

| 指标 | 实测值 | 判定 |
|---|---|---|
| 解码纹理 RT | 7680×3840（曾用 4096×2048，画面明显糊） | ✅ 必须按源尺寸建 |
| prepare | 265 ms | ✅ |
| 预热提前量 | 4617 ms（段长 5s） | ✅ 余量极大 |
| 起播帧偏移 | 3 帧（约 50 ms） | 可接受 |
| 段尾卡顿 / 掉帧 | 0 ms / 0 | ✅ |
| 内存 / 显存 | 916 MB / 892 MB | ✅ 远低于 8 GB |
| 编辑器未锁帧 FPS | 181–242 | ✅ 余量充足 |

结论：**流式加载 + 分段预热（提前一段）+ 前向回收（切完即 Stop）三件套在真 8K60 上验证通过**，双播放器只吃约 900 MB 显存。硬切主观上看不出来。已知小瑕疵：起播帧偏移 3 帧，可后续用 seek 回 0 优化，但不影响观感。

> 素材来源：`Media/Video/test2.mp4`（7680×3840 / 59.94fps / HEVC / 187 Mbps / yuv420p tv）→ 转码 100 Mbps GOP=60 → 切 4×5s，存放在 `BranchTest/Test01/`（`Media/Tracks` 目录有写入权限问题）。
> 同批 `test01.mp4` 是错误导出：H.264 Constrained Baseline、503 Mbps、yuvj420p，GPU 解码仅 95fps，不可用。
> 6K 素材（2026-11-16）：`Media/Video/6k60fps.mp4`（6400×3200 / 59.94fps / H.264 / yuvj420p / 359 Mbps）→ 转码 HEVC 100 Mbps GOP=60 yuv420p(tv)、裁整 70s → 切 14×5s，存放在 `BranchTest/Test6K/`。`Media/Video/6k60fps_hevc.mp4` 虽是 HEVC 但仍是 yuvj420p 全范围且 GOP 不固定，未采用。

### 12.13 UI 可视化调整方式（2026-11-23）

用户后续需要在 Unity 编辑器里手动调整界面和弹窗的大小、位置、间距、字号与颜色，优先使用 uGUI 的 `Canvas`、`RectTransform` 和 Prefab Mode 完成。当前项目需要区分下面两种情况：

- `Assets/Resources/Prefabs/CampusRideUI.prefab` 可以在 Prefab Mode 中可视化编辑 `MainPanel`、`RideHUD`、`Danmaku`、`HeartAlert`、`Rows/RowTemplate` 及其子物体。可直接拖动 RectTransform、修改 Width/Height、Anchors、Pivot、Pos X/Y、字体大小、颜色和切角参数。
- 当前主场景 `panoTest` 的 `CampusRideApp.BuildNewUi()` 会在运行时创建 `UiFlow` 和 16 个 UI 屏幕。因此直接修改 `CampusRideUI.prefab` 目前只会影响该 Prefab 壳中的主面板/HUD 数据绑定，不能改变运行时动态生成的 `MainMenuScreen`、`PauseScreen`、`SportSummaryScreen` 等屏幕内容。
- 现阶段要检查动态屏幕的整体大小和位置，可使用 Unity 菜单 `FreeBike/UI 预览/⑤ 全部界面浏览（15 屏）` 或 `⑥ 整套流程（UiRouter）`，在生成的预览场景里选中对应屏幕组件，在 Inspector 调整 `Canvas Size`、`Distance`、`Height Offset`、`Ui Scale`、`Panel Size`、`Panel Position`、`Panel Cut`、`Dim Alpha` 和 `Panel Alpha`。这些参数适合先做版式验证，当前不会自动回写主场景运行时的 `BuildNewUi()`。
- 后续若要求所有页面都能像普通 Unity UI 一样拖动子控件并永久生效，需要把 `UiFlow` 和各个页面改成场景/Prefab 中的持久化层级，并让 `CampusRideApp` 只负责加载和绑定数据，页面脚本只更新文字、数值、显隐和按钮事件。完成该重构后，页面的子物体位置、弹窗宽高、锚点和字体都应在 Prefab Mode 修改，不再把排版坐标写在 `BuildContent()` 中。

推荐的 Unity 编辑器操作顺序如下：

1. 双击 Prefab 或在 Project 窗口右键选择 `Prefab Mode`，先调整根 Canvas 的尺寸和世界空间距离。
2. 选中目标面板的 `RectTransform`，优先设置 Anchors 和 Pivot，再改 Width/Height 与 Pos X/Y，避免直接依赖屏幕分辨率。
3. 弹窗使用独立子物体，背景、边框、标题、正文和按钮分别放在弹窗下，调整弹窗根物体即可整体移动和缩放。
4. 统一菜单按钮先改 `Rows/RowTemplate`，运行时复制出来的菜单行会继承模板样式。
5. 在 `Game` 视图和目标 PICO 分辨率下检查文字裁切、世界空间距离和头部跟随效果，再保存 Prefab。

本节记录的是当前代码状态和可视化调整边界。若开始实施“16 个页面全部 Prefab 化”，应单独建立一次 UI 重构任务，完成后再更新本节。

## 13. 自行车转向传感器与 PCB 项目资料（2026-11-01）

### 13.1 自行车转向传感器采购建议（室内骑行台）

- 原型首选：**AS5600 磁角度传感器模块 + 直径约 6 mm 的径向充磁磁铁 + ESP32-C3 或 STM32 开发板**。AS5600 通过 I2C 输出 0–360° 绝对角度，成本低，适合先验证安装和角度曲线。
- 成品化升级：**AS5048A 14 位磁编码器模块**，使用 SPI，分辨率和抗干扰余量更好。选择明确支持 3.3 V、配套径向充磁磁铁的模块。
- 安装原则：传感器固定在车架/头管一侧，磁铁固定在随车把转动的把立或前叉一侧；两者同轴、间隙稳定，不能同时固定在同一个旋转部件上。优先做可拆的 3D 打印支架，避开刹车线和变速线。
- 采购避坑：不要把 MPU6050/BNO055 当作第一版转角传感器；它们测的是姿态，容易受安装方向和漂移影响。不要买只有脉冲计数的普通增量编码器，断电后还要重新找零点。
- 采购前需实测：把立/头管结构、可用安装间隙、转向左右最大角度、磁铁与芯片的同轴距离。第一版先用开发板通过 USB 串口画出角度曲线，再设计自己的 PCB。

### 13.2 转向传感器 PCB 首版功能划分（2026-11-01）

建议把 PCB 设计成一块“转向角采集器”，最终只保留一套角度传感器，不要把多个现成开发板直接堆在外壳里。推荐首版功能块如下：

| 功能块 | 推荐器件/电路 | 作用 |
|---|---|---|
| 角度测量 | AS5600（原型/低成本）或 AS5048A（成品升级） | 读取把立相对车架的绝对角度；二选一，不同时放置 |
| 主控与无线 | ESP32-C3-MINI-1 | 读取 I2C/SPI 角度数据，做零位/滤波，并通过 BLE 发送到电脑或后续主机 |
| 供电入口 | USB-C 5 V、CC 下拉电阻、ESD 防护、可选自恢复保险丝 | 室内骑行台优先 USB 供电，先不引入锂电池充电风险 |
| 3.3 V 电源 | 低噪声 LDO（如 AP2112K-3.3/TLV75533）及输入/输出去耦 | 给 MCU 和磁编码器提供稳定 3.3 V |
| 调试与校准 | USB-UART 或 ESP32-C3 原生 USB 测试点、BOOT/RESET、中心零位按键 | 下载固件、看串口、执行中心角校准和现场排障 |
| 状态指示 | 1 个 RGB LED 或 2 个单色 LED | 电源、BLE 连接、校准状态指示 |
| 测试点 | 3V3、GND、SDA/SCL 或 SPI、UART、EN/BOOT | 示波器/逻辑分析仪/万用表直接测量，方便形成调试证据 |
| 机械安装 | 2–4 个安装孔、传感器中心标记、磁铁间隙基准面 | 保证传感器与磁铁同轴，便于 3D 打印外壳定位 |

首版建议使用 ESP32-C3-MINI-1 模块，模块已经包含射频匹配和天线，开发重点为电源、传感器、PCB 布线、固件和测试。后续如需迁移到 STM32，可采用 STM32G0/G4 + AS5048A + 独立 BLE 模块。

原理图应包含：USB-C 供电与 ESD、3.3 V 电源、MCU 去耦、角度芯片接口上拉/片选、复位与启动、BLE 天线净空、调试测试点。PCB 交付资料应包含完整的 ERC/DRC、BOM、Gerber、焊接照片和测试记录。

首版不建议放置 MPU6050/BNO055、显示屏、SD 卡、蜂鸣器、电机驱动或锂电池充电管理。它们与室内固定自行车的转向角采集没有直接关系，会增加布线和调试风险；后续有明确需求再扩展接口。

推荐数据链路：磁编码器 → ESP32-C3 → BLE（角度、角速度、连接状态）/USB 串口（调试）→ PC 或 FreeBike。固件中加入上电零位校准、角度环绕处理、限幅、低通滤波、丢包/断连状态和看门狗。

### 13.3 当前状态补充

- 自行车固定在室内骑行台上，车架相对固定；采用磁角度编码器测量把立/前叉相对车架的转角。
- 已确定转向传感器 PCB 的首版功能块：AS5600/AS5048A 二选一、ESP32-C3-MINI-1、USB-C 5 V、3.3 V LDO、调试/校准接口、状态灯、测试点和机械定位孔。
- 首版目标是完成可测量的成品闭环；电池、第二颗传感器和复杂扩展功能暂不纳入第一版。

| 2026-11-01 | 根据室内骑行台场景确定转向采集器 PCB 首版架构：磁角度芯片 + ESP32-C3 BLE + USB-C/3.3 V 电源 + 调试校准 + 测试点 + 3D 打印定位结构；明确不在首版加入 IMU、显示、SD 卡和锂电充电。|

## 14. 高校交通安全教育与挑战杯方向（2026-11-27）

### 14.1 方向判断

FreeBike 可以发展为高校交通安全教育项目，但**目前只是具备 VR 全景骑行、运动数据采集和分段播放等技术底座，交通规则教学、风险情境训练与学习效果评估尚未实现**。现阶段可以申报为前期原型或项目构想；若要竞争“挑战杯”，需要先完成可演示的安全教育闭环并取得真实试点数据。

建议项目定位为：**面向高校校园骑行的 VR 情境式交通安全教育与行为评估系统**。它以真实校园路线为载体，在路口、视线遮挡、行人横穿、机动车交汇、夜间低能见度等场景中设置风险事件，让学生识别风险、选择安全行为，再记录决策和反应表现。核心价值应落在“情境训练 + 行为评估 + 可复用的校园课程资源”，而不是单纯展示 VR 骑行或宣传交通法规。

建议题目：**《FreeBike：基于 VR 全景骑行与情境决策评估的高校校园交通安全教育系统》**。如果首期只做骑行安全，应在题目、样本和结论里限定“校园骑行”，不要泛称覆盖全部交通安全。

### 14.2 政策与竞赛依据

- 《教育强国建设规划纲要（2024—2035年）》提出推进教育数字化和实践育人，并在学校安全教育中提及交通安全。可作为项目的政策背景，但文件没有直接指定高校必须采用 VR 骑行系统。
- 教育部等九部门《关于加快推进教育数字化的意见》提出建设高等教育虚拟仿真实习实践资源，推动数字化教学和过程性、增值性评价。FreeBike 的潜在契合点是可交互的虚拟情境和训练过程数据；是否形成有效教学资源仍需开发和验证。
- “挑战杯”全国大学生课外学术科技作品竞赛章程包含科技发明制作类等赛道；科技发明制作类应有实物或模型展示。项目可优先按科技发明制作方向准备，但最终类别、组别和材料要求以当届通知及学校选拔口径为准。
- 参赛主体与成果归属必须符合章程：核心研究和作品由学生完成，个人申报者须满足章程关于研究工作比例的要求。应保存代码提交、设计记录、实验原始数据和版本记录；AI 可辅助检索、润色或排版，不能代写申报书，也不能把教师/课题组成果包装成学生成果。

官方资料：

1. 国务院：《教育强国建设规划纲要（2024—2035年）》 https://www.gov.cn/zhengce/202501/content_6999913.htm
2. 教育部等九部门：《关于加快推进教育数字化的意见》 https://www.moe.gov.cn/srcsite/A01/s7048/202504/t20250416_1187476.html
3. “挑战杯”全国大学生课外学术科技作品竞赛章程 https://tiaozhanbei.net/rules

### 14.3 与现有项目的衔接和主要缺口

| 现有基础（交接文档已记录） | 面向安全教育仍需完成 |
|---|---|
| PICO/PC VR 校园全景骑行 Demo、赛道选择与分段视频播放 | 建立有明确教学目标的骑行安全课程和情境脚本 |
| A1 功率数据链路、骑行状态与报告界面 | 为训练事件定义可追踪的数据字段；区分运动表现和安全学习表现 |
| 校园路线素材与视频处理方案 | 补拍/制作路口、遮挡、行人/车辆冲突等有代表性的情境，取得素材使用授权 |
| Unity UI、输入与报告能力 | 实现风险点触发、选择/反应记录、解释反馈、评分规则和训练后报告 |
| 现有体验以沉浸骑行为主 | 加入交通规则内容审校、无风险操作反馈、教师端课程配置与复训机制 |

### 14.4 建议的最小可参赛原型

先做一个 5–8 分钟的“校园骑行安全微课”：选择一条短路线，包含 3–5 个经教师或交通安全专业人员审校的风险点；每个风险点提供清晰的观察线索和安全选项，完成后展示逐题反馈、错误类型和个人复训建议。首版聚焦规则理解、风险识别和决策，不要在未经验证时宣称能降低真实道路事故率或替代驾驶/骑行培训。

建议试点评估采用 VR 情境训练组与传统讲授/视频学习组对照，条件允许时随机分组，并统一教学时长和测验题目。至少记录：

- 前测、即时后测与 1–2 周延迟测的规则知识得分；
- 情境风险识别正确率、安全选项比例和反应时间；
- 题目级错误类型、训练完成率与复训后变化；
- VR 舒适度/晕动不适、完成时长和设备故障情况；
- 学生与授课教师对可用性、教学适配度的反馈。

先进行小规模可行性试点（例如每组 15–30 人，具体按学校审批和招募条件确定），报告样本数、纳入标准、缺失数据、均值/区间和限制。小样本结果只能支持“原型可用性或初步学习表现”判断，不能据此证明长期行为改变或事故减少。涉及学生实验时，先按学校要求完成教师指导、知情同意、隐私保护和必要的伦理/教学审批；采集数据去标识化并限制用途。

### 14.5 参赛准备顺序与判断

1. 与学校团委/创新创业学院确认本届挑战杯校赛时间、赛道分类、团队资格和材料模板。
2. 找到一名交通安全、教育学或人因方向的教师审校规则与评价指标，先确定一个明确研究问题。
3. 完成 3–5 个风险点的可运行原型，准备现场演示、系统结构图和版本记录。
4. 做小规模对照试点，保留原始匿名数据、问卷、分析过程和学生实际贡献证明。
5. 用试点结果收敛申报书：说明创新点、适用边界、与讲授/视频方案的比较、成本和校园部署条件。

**判断**：政策方向有契合点，技术底座也有可展示性，值得作为挑战杯项目孵化；但以当前状态还不能把它描述为已完成的交通安全教育成果。项目能否有竞争力，主要取决于能否把真实规则、可复现情境和可信的学习效果证据做出来。竞赛细则每届可能调整，申报前需重新核对当届章程和学校通知。

### 14.6 当前状态

- 已完成：政策与挑战杯章程的方向性核对；提出项目定位、原型边界、试点评估指标和合规要求。
- 未完成：交通安全课程与情境脚本、Unity 教学流程、数据评估模块、师生试点及效果分析。
- 下一步建议：先选定一个校园骑行安全主题和 3–5 个风险点，再做最小 VR 教学闭环；不要先扩成覆盖所有交通参与者的“大平台”。
