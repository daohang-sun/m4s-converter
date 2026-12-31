# B 站缓存转换（m4s-converter）

把哔哩哔哩客户端缓存下来的 `.m4s` 音视频分片，**直接无损封装成 MP4**，不重新编码，保留原画质与音画同步。

[![Release](https://img.shields.io/github/v/release/daohang-sun/m4s-converter?label=release)](https://github.com/daohang-sun/m4s-converter/releases)
[![License](https://img.shields.io/github/license/daohang-sun/m4s-converter)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Windows%20GUI%20%7C%20CLI-0f6cbd)

> 本仓库是 [mzky/m4s-converter](https://github.com/mzky/m4s-converter) 的 fork，当前基于上游 **v1.5.8** 同步维护，并重做了 Windows 桌面界面与交互流程。
>
> ⚠️ 仅用于转换本人通过官方客户端合法缓存的内容，结果仅限个人备份，请勿传播或商用。

## 功能亮点

- **无损封装**：调用内置 MP4Box 直接合并 m4s 分片，不转码、不损伤画质，速度接近磁盘读写上限。
- **现代桌面界面**：基于 WebView2 的工作台，选择目录后自动扫描并给出输出预览树，支持搜索、状态筛选和目录折叠。
- **批量与断点续转**：每个分 P 独立处理；已存在的输出自动跳过，中断后可继续；同名分 P 自动追加序号。
- **按 UP 主归类**：可切换为 `UP 主 / 合集 / 分P` 的目录结构，也支持汇总未合并的缓存文件。
- **实时反馈**：逐分 P 状态与进度、随时取消任务、实时日志查看/复制，完成后可自动打开输出目录。
- **弹幕支持**：自动下载并转换 ASS 弹幕，字体大小可调。
- **可靠合成**：单个视频默认 120 秒超时，可自行调整；失败或取消时清理不完整输出，避免影响续转。

## 界面预览

以下截图来自本 fork 的运行界面，图中路径与视频名称为演示数据。

![输出预览界面](docs/screenshots/ui-preview.png)

| 转换进行中 | 运行日志 |
| --- | --- |
| ![转换进行中](docs/screenshots/ui-running.png) | ![运行日志](docs/screenshots/ui-logs.png) |

## 快速开始（Windows GUI）

1. 前往 [Releases](https://github.com/daohang-sun/m4s-converter/releases) 下载 `m4s-converter-gui.exe` 并运行。
2. 选择 **缓存输入目录**（通常为 `C:\Users\<用户名>\Videos\bilibili`），界面会自动检查并展示输出预览。
3. 按需调整输出目录、按 UP 主归类、生成弹幕 ASS 等选项，点击 **开始转换**。

输出默认保存在缓存目录下的 `output` 文件夹。首次运行会自动释放内置的 MP4Box，无需另装 GPAC。

<details>
<summary>高级设置说明</summary>

- **MP4Box 可执行文件**：通常无需修改；如需自定义 GPAC 版本可在此指定，或通过 `-g` 参数传入。
- **汇总未合并缓存**：将未合并的音频和视频分片复制到输出目录的“未合并文件”子目录，便于排查或手动处理。
- **弹幕字体大小**：默认 `50`，取值范围 8–200，仅影响新生成的 ASS 弹幕。
- **合成超时时间**：默认 `120` 秒，取值范围 5–3600；单个视频超过该时长会中止并清理残留文件。

</details>

## 命令行使用

命令行版本适用于 Windows CLI 及 Linux / macOS 构建，支持与 GUI 相同的核心参数：

| 参数 | 说明 | 默认 |
| --- | --- | --- |
| `-c, --cachepath` | 自定义视频缓存路径 | `~/Videos/bilibili` |
| `-g, --gpacpath` | 自定义 MP4Box 路径；值为 `select` 时弹出选择框 | 内置 MP4Box |
| `-a, --assoff` | 关闭自动下载并转换弹幕功能 | 开启弹幕转换 |
| `-o, --overlay` | 覆盖同名输出视频 | 不覆盖 |
| `-u, --summarize` | 将未合并的 MP3 和视频放入汇总目录 | 不汇总 |
| `-f, --fontsize` | 弹幕字体大小 | `50` |
| `-t, --timeout` | 合成超时秒数 | `120` |
| `-v, --version` / `-h, --help` | 查看版本 / 帮助 | — |

```powershell
# 使用默认缓存目录（CLI 会显示使用条款，确认后继续）
.\m4s-converter-amd64.exe

# 指定缓存目录与自定义 MP4Box
.\m4s-converter-amd64.exe -c "D:\BiliBili\Cache" -g "D:\GPAC\MP4Box.exe"

# 调整弹幕字号与合成超时
.\m4s-converter-amd64.exe -f 60 -t 180
```

上游实测参考（SSD）：1.46GB 文件约 5 秒，11.7GB 文件约 38 秒。

## 关于本 fork

- 与上游 **v1.5.8** 同步：合成超时 `-t/--timeout`、弹幕字号 `-f/--fontsize`（默认 50）、MP4Box 输出过滤、合成诊断日志、免责声明与默认值调整等。
- 本 fork 增强：WebView2 界面、输出预览与筛选、按 UP 主归类、分 P 元数据识别与断点续转、任务取消、日志面板、窗口图标与自动 Release 流程。
- 核心合成逻辑与上游保持一致，便于后续继续同步。

## 本地构建与发布

需要 Go 1.23 及以上版本。

```powershell
# Windows GUI
go build -tags windows -ldflags "-H=windowsgui -w -s" -o m4s-converter-gui.exe ./cmd/m4s-converter-gui

# Windows CLI
go build -tags windows -ldflags "-w -s" -o m4s-converter-amd64.exe
```

也可以使用 `build.sh` 构建多平台版本。推送形如 `v1.5.8-fork.1` 的 `v*` 标签会触发 Release 工作流，自动运行测试、构建 Windows GUI/CLI 并上传产物；也可在 Actions 页面手动触发。

## 其他说明

- Android 手机端缓存合并方法：[上游 Issue #9](https://github.com/mzky/m4s-converter/issues/9)
- Windows / Linux 之外的依赖工具安装：[上游 Wiki](https://github.com/mzky/m4s-converter/wiki/%E4%BE%9D%E8%B5%96%E5%B7%A5%E5%85%B7%E5%AE%89%E8%A3%85)
- 本工具不提供视频下载功能，仅重新封装本地缓存文件。

## 反馈与贡献

- 本 fork 的界面问题与建议：[daohang-sun/m4s-converter Issues](https://github.com/daohang-sun/m4s-converter/issues)
- 上游功能缺陷与通用问题：[mzky/m4s-converter Issues](https://github.com/mzky/m4s-converter/issues/new/choose)

## 致谢

- 上游项目：[mzky/m4s-converter](https://github.com/mzky/m4s-converter)
- 弹幕 XML 转 ASS：[kafuumi/converter](https://github.com/kafuumi/converter)
- 视频合成工具：[GPAC / MP4Box](https://gpac.io)

## AI 辅助说明

本项目在界面重构、文档整理和自动化脚本编写过程中使用了 AI 辅助。所有提交前的代码、文档与发布内容均由仓库维护者检查和确认，最终责任由维护者承担。

## 许可与法律声明

本项目使用 [MIT License](LICENSE)。原始项目版权与上游声明保留；本 fork 中新增的界面与工程修改同样按 MIT License 分发。

使用本工具即表示您同意[免责声明](免责声明.md)。仅允许转换您本人在视频下架前通过官方客户端合法缓存的内容，且转换结果**严格限于个人备份**，禁止传播与商用。
