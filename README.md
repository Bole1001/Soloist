# Soloist

个人音乐项目，包含 iOS 和 macOS 两个独立应用。

## iOS

本地音乐播放器。

- 本地音乐库与播放列表管理
- 音乐播放、队列及系统媒体控制
- LRC 歌词显示
- 专辑封面展示
- WebDAV 无线文件传输
- Shortcuts 与 Handoff

## macOS

Apple Music 歌词显示工具，不负责音乐播放。

- 监听 Apple Music 的播放状态
- 自动匹配本地 LRC 歌词
- 桌面悬浮歌词窗口
- 菜单栏歌词显示
- 菜单栏播放控制

歌词文件放在音乐文件夹下的 `Lyrics` 目录中，与歌曲文件同名。

## 项目结构

```
Soloist/
├── Soloist.xcworkspace
├── Soloist/
│   └── iOS 项目
└── SoloistMac/
    └── macOS 项目
```

iOS 和 macOS 使用独立的 Xcode Project，通过同一个 Workspace 管理。

## 运行

使用 Xcode 打开 `Soloist.xcworkspace`。

- `Soloist-iOS`：iOS 应用
- `SoloistMac`：macOS 应用