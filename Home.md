# Hibiki 文档

> 本页是仓库 [`docs/index.md`](https://github.com/Serina765P/Hibiki/blob/main/docs/index.md) 的 Wiki 镜像；如有出入，以仓库文档为准。

Hibiki 把 Windows 11 正在播放的系统声音，通过局域网实时发送到 Android 设备的扬声器。

| 文档 | 内容 |
|---|---|
| [使用指南](Usage) | 三种模式对比、连接步骤、端口与网络、系统要求、诊断指标解读 |
| [Windows 发送端](Usage-Windows) | 下载与首次运行、防火墙放行、界面说明、托盘与退出、行为与限制 |
| [Android 接收端](Usage-Android) | 安装 APK、权限与系统设置、启动监听、通知与诊断、注意事项 |
| [故障排查](Troubleshooting) | 连接、声音、权限后台、防火墙脚本、构建与升级问题 |
| [安全与已知限制](Security) | 仅限可信局域网的安全模型、平台与协议限制 |
| [开发与发布](Development) | 项目结构、GitHub Actions 工作流、本地开发测试、测试覆盖、签名与发布流程 |
| [协议规范 v1](Protocol) | 已冻结的线协议规范：发现、控制、音频、NACK、Jitter Buffer 契约与 JSON Schema |
| [测试向量](https://github.com/Serina765P/Hibiki/blob/main/docs/test-vectors.json) | 跨语言黄金向量（由 `tools/generate_test_vectors.py` 生成） |

这些文档在仓库 `docs/` 中维护，并同步镜像到 [GitHub Wiki](https://github.com/Serina765P/Hibiki/wiki)。如有出入，以仓库内文档与 [协议规范](Protocol) 为准。

返回 [项目 README](https://github.com/Serina765P/Hibiki/blob/main/README.md)。
