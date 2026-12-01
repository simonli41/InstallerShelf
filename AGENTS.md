# InstallerShelf 的 AI 协作说明

InstallerShelf 是一款 macOS 工具。它扫描当前用户的「下载」文件夹，预览候选安装项，再把当前列表中明确勾选的项目移到 `~/Downloads/安装包归档`。界面使用简体中文。

## 代码入口

| 要修改的功能 | 文件 |
| --- | --- |
| App 启动、导航和快捷键 | `Sources/InstallerShelf/InstallerShelfApp.swift` |
| 搜索、分类、勾选与操作状态 | `Sources/InstallerShelfWorkflow/ShelfModel.swift` 中的 `@MainActor ShelfModel` |
| 文件列表、压缩包筛选、详情和整理记录 | `Sources/InstallerShelf/FileLibrary.swift`、`HistoryView.swift` |
| 下载目录、文件类型与识别证据 | `Sources/InstallerShelfCore/ShelfTypes.swift`、`InstallerScanner.swift` |
| ZIP、RAR、7z 的成员清单 | `Sources/InstallerShelfCore/ArchiveInstaller.swift`、`ZipInstaller.swift`、`NativeArchiveInstaller.swift` |
| 归档、恢复、保留标记与磁盘操作 | `Sources/InstallerShelfCore/ShelfStore.swift`、`Disk.swift` |
| 构建 App、生成图标和版本号 | `scripts/build-app.sh`、`scripts/icon.swift`、`Resources/Info.plist` |

`InstallerShelf` 是 SwiftUI 可执行目标。`InstallerShelfWorkflow` 通过 `InstallerShelfCore` 的 `ShelfStore` 读取和更新状态。`CArchive` 只声明用于读取 RAR 和 7z 的 macOS 系统 libarchive 接口。SwiftPM 依赖关系写在 `Package.swift`。

## 识别与勾选规则

- 独立 DMG、PKG、MPKG、macOS APP 和直接包含安装项的普通文件夹可默认勾选。文件夹内的搜索有深度和条目数限制。只有深层命中时进入「待确认」，移动时以外层文件夹为单位。
- ZIP、RAR 和 7z 读取成员清单，依据 DMG、PKG、MPKG 或标准 macOS APP 包结构识别安装项。普通压缩包、分卷 RAR、清单无法读取的包、XIP 和 ISO 进入「待确认」。请为解析保留字节、时间和遍历上限。
- 「压缩包」分类含 ZIP、RAR、7z 和 XIP。格式筛选与「可归档」「待确认」「已保留」范围叠加。归档对象取自 `ShelfModel.checkedItems`，也就是「待整理」中当前可见并勾选的项目。
- 「留在下载」通过文件身份持久化。刷新后，出现同名新文件或原文件发生变化时，用新的扫描结果重新核对归档资格。

## 文件移动与恢复

- 扫描只读取目录和归档元数据。各次归档和恢复移动原文件或整夹，保留压缩包字节及附带文件。保持识别与执行安装器、解包到磁盘、删除文件分离。
- 归档前 `ShelfStore` 会复扫并核对文件身份、修订和识别结果。`DiskDirectory` 用文件夹描述符、同宗卷检查和 `renameatx_np` 的独占重命名移动项目。归档同名时在扩展名前递增编号。原位置已存在文件时，撤销保留归档中的原项并返回冲突。
- 状态位于 `~/Library/Application Support/InstallerShelf/State.json`。操作用 `flock` 串行写入意图，移动后更新结果。下次读取时通过文件身份协调中断状态。修改状态结构或移动流程时，保留旧记录可读性、部分成功的报告和重复尝试的行为。

## 验证和构建

使用 macOS 15 或更新版本，以及带 Swift 6 的 Xcode 或 Command Line Tools。在仓库根目录执行以下命令。

```sh
swift test --disable-xctest
INSTALLER_SHELF_PREVIEWS="$PWD/dist/previews" swift test --disable-xctest
./scripts/build-app.sh
```

- `ShelfStoreTests.swift` 覆盖文件夹移动、同名冲突、撤销、并发和中断恢复。`ZipInstallerTests.swift` 与 `NativeArchiveInstallerTests.swift` 覆盖压缩格式和文件字节一致性。`WorkflowTests.swift` 覆盖筛选、勾选和归档入口，也会按环境变量生成界面预览。
- 验证文件操作时，使用 `ShelfFixture` 或向 `ShelfStore` 注入指向临时目录的 `ShelfLocations`。界面验证可使用虚构项目检查窄窗口、浅色、深色和状态切换。
- 构建脚本默认输出 arm64 和 x86_64 通用包。版本取自 `Resources/Info.plist`。验证发布包时检查 ZIP 完整性、两个架构和 `codesign --verify --strict --all-architectures`。`dist/` 和 `.build/` 为本机构建目录。

界面沿用现有 `ShelfColors`、`ShelfChoices`、`ShelfMenu` 和 `ShelfType` 组件。优先用简短的动词说明操作，把实际结果放在用户当前所在的页面。
