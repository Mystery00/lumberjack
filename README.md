# Lumberjack（已归档）

> [!WARNING]
> 本仓库已经停止维护并归档，不再接受新功能、问题修复或 Pull Request。

请迁移到新的滚动日志库 [Mystery00/rollwriter](https://github.com/Mystery00/rollwriter)。Rollwriter 最低支持 Go 1.21，提供以下能力：

- 按文件大小滚动；
- 按天滚动；
- 类似 Logback 的按天与大小组合滚动；
- 自定义归档时间格式；
- gzip 压缩；
- 按时间、数量和总容量清理归档；
- 基于 `io.Writer` 的通用接口，可用于 `slog`、标准库 `log`、Logrus、Zap 等日志组件；
- `compat.Logger` 兼容层，帮助现有 lumberjack 用户快速迁移。

## 迁移

新项目请直接安装 Rollwriter：

```bash
go get github.com/Mystery00/rollwriter
```

现有项目可以先使用兼容包迁移：

```go
import "github.com/Mystery00/rollwriter/compat"

writer := &compat.Logger{
	Filename:   "app.log",
	MaxSize:    100,
	MaxAge:     30,
	MaxBackups: 10,
	Compress:   true,
	SplitByDay: true,
}
```

请注意：兼容层保留旧 API 的字段和方法，但归档文件名统一使用 Rollwriter 的“名称、时间、序号、扩展名”格式。依赖旧文件名的日志采集规则需要同步调整。

- [Rollwriter 项目说明](https://github.com/Mystery00/rollwriter#readme)
- [完整迁移指南](https://github.com/Mystery00/rollwriter/blob/main/docs/migration.md)
- [v0.1.0 版本](https://github.com/Mystery00/rollwriter/releases/tag/v0.1.0)

感谢所有使用和改进本仓库的贡献者。
