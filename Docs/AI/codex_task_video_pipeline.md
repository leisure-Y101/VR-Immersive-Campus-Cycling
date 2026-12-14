# Codex 任务书：视频切段管线脚本（FreeBike）

> 你在一台 Windows 机器上，工程目录 `D:\freebike`（Unity 6.6 项目）。
> 只做下面这件事，做完写一份简短报告。全程中文输出。

## 背景（一句话）

这是 VR 校园骑行项目。每条赛道是**一次连续录制的一整条 360 视频**，后期切成若干段，运行时按顺序流式播放、段间硬切（不淡化）。所以切段必须满足：**切点落在关键帧、段与段首尾严格相接、每段能独立解码**。

## 必做：写 `D:\freebike\Tools\VideoPipeline\cut_track.ps1`

### 目标

输入一条已拼接好的整条母版 mp4，输出：可在运行时顺序播放的分段文件 + 校验报告 + 赛道清单。

### 参数

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `-Source` | 是 | | 母版 mp4 绝对路径 |
| `-TrackName` | 是 | | 赛道名，用作输出子目录名 |
| `-OutRoot` | 否 | `D:\freebike\Media\Tracks` | 输出根目录 |
| `-SegmentSeconds` | 否 | `90` | 每段时长（秒） |
| `-Bitrate` | 否 | `100M` | 播出母版目标码率 |
| `-Ffmpeg` | 否 | `D:\freebike\Tools\ffmpeg\ffmpeg\imageio_ffmpeg\binaries\ffmpeg-win-x86_64-v7.1.exe` | ffmpeg 可执行文件 |

### 流程

1. **探测源参数**：分辨率、帧率、时长。帧率取整后 × 1 秒 = GOP 帧数（例：59.94fps → GOP 60）。
2. **生成播出母版** `_master_play.mp4`：
   - 编码 `hevc_nvenc`，`-preset p5 -rc vbr -b:v <Bitrate>`
   - **`-g <GOP> -keyint_min <GOP>`（关键：每秒一个关键帧，切点才精确）**
   - `-pix_fmt yuv420p -an -movflags +faststart`
   - 不加缩放滤镜（保持源分辨率）
3. **无损切段**（不重新编码）：
   `-c copy -f segment -segment_time <SegmentSeconds> -reset_timestamps 1`，输出 `seg_000.mp4 / seg_001.mp4 ...`
   - 校验 `SegmentSeconds` 必须是 GOP 的整数倍；不是则自动向下取整并打印警告。
4. **逐段独立解码校验**：对每段跑 `ffmpeg -v error -i <段> -f null -`，**stderr 必须为空**；有输出即判该段不合格（说明段首不是关键帧）。
5. **时长校验**：各段时长之和与母版时长比较，差值超过 1 帧判为异常并打印。
6. **产出**：
   - `track.json`：`{ "trackId": ..., "displayName": ..., "segments": [ { "label": ..., "file": ... } ] }`
   - `verify.csv`：段名、时长、字节数、解码校验结果
   - 屏幕上打印一份摘要（段数、总时长、每段 OK/FAIL）

### 要求

- PowerShell 5.1 兼容，不依赖任何外部模块，只调用 ffmpeg。
- 中文注释、中文输出，错误信息要说清楚“哪一步、哪个文件、什么原因”。
- 可重复运行：重跑时先清掉同名的旧输出目录（要有明确提示）。
- 任何一步失败立刻停止并返回非 0 退出码。

### 自测（必须做）

用现有素材跑一遍，证明能用：

```
-Source "D:\freebike\Media\Video\6k60fps_hevc.mp4"   # 只取前 30 秒
-TrackName "pipeline_test"
-OutRoot "D:\freebike\BranchTest"
-SegmentSeconds 8
```

预期：生成 3–4 段、每段解码校验 OK、总时长 ≈ 30 秒、`track.json` 能被 JSON 解析。
把自测的实际输出贴进报告。

## 选做：用 Unity batchmode 生成测试场景

工程里已有菜单脚本 `Assets/Editor/TrackPlaybackTestSceneBuilder.cs`（生成赛道播放测试场景）。
尝试无人值守执行一次：

```
& "C:\Program Files\Unity\Hub\Editor\6000.6.6f1\Editor\Unity.exe" -batchmode -quit -projectPath "D:\freebike" -executeMethod TrackPlaybackTestSceneBuilder.Build -logFile "D:\freebike\Logs\batch_scene.log"
```

- 成功：`Assets\Scenes\TrackPlaybackTest.unity` 存在即算成功。
- 失败：**不要反复重试**（Unity 打不开通常是许可证/工程被占用），把日志里的关键错误行摘出来写进报告即可。

## 硬约束（违反即失败）

1. **不要修改 `D:\freebike\Assets` 下的任何文件**（Unity 脚本和场景已由他人改好，动了会冲突）。只允许读取。
2. **不要修改 `D:\freebike\Media\Video\` 下的原片**。
3. 不要执行 `git commit` / `git push`。
4. 不要安装任何软件、不要联网下载。
5. 不要动 `ProjectSettings/`、`Packages/`。

## 交付

写一份报告到 `D:\freebike\Docs\AI\codex_report_video_pipeline.md`，包含：

1. 新增/修改的文件清单
2. 自测命令与实际输出摘要（段数、各段校验结果、总时长对比）
3. 遇到的问题与解决方式
4. 选做项（Unity batchmode）的结果：成功 / 失败原因
5. 下一步建议（一句话）

最后在终端里用 3–5 行中文总结你做了什么。
