# 知识索引

> 全项目唯一的文档入口。只放链接与一句话说明，不复述内容。
> 协议字段以 `server/apps/gateway/proto/` 与 `server/apps/gateway/app/protocol/schema/` 为真源。

## 1. 先看这里

| 想了解 | 去哪 |
|---|---|
| 项目是什么、怎么串起来 | [根 README](../README.md)、[AGENTS.md](../AGENTS.md) |
| 完整架构与服务链路 | [server/apps/gateway/docs/architecture.md](../server/apps/gateway/docs/architecture.md) |
| 客户端 / 服务端端口矩阵 | [server/apps/gateway/docs/client-server-compare.md](../server/apps/gateway/docs/client-server-compare.md) |
| **目录与分层规范** | [standards/structure.md](standards/structure.md) |
| **编码规范** | [standards/coding.md](standards/coding.md) |
| **Git / 分支 / PR 规范** | [standards/git.md](standards/git.md) |
| 术语（GBS/TDR/pebble/TConnd/ifs…） | 待建 `docs/glossary.md` |

## 2. 协议

| 协议 | 结论文档 | 代码真源 | 抓包 |
|---|---|---|---|
| GBS 帧 / TDR / 尾块 AES | [server/apps/gateway/docs/protocols/gbs-update.md](../server/apps/gateway/docs/protocols/gbs-update.md) | `app/protocol/gbs/`、`Protocols/Gbs.php` | — |
| 地址服 QueryAddrSvr（0x1001/0x4013） | [server/apps/gateway/docs/protocols/gbs-update.md](../server/apps/gateway/docs/protocols/gbs-update.md) | `app/controller/update/addr/AddrResponder.php` | — |
| 版本服 VersionUpdate | [server/apps/gateway/docs/protocols/gbs-update.md](../server/apps/gateway/docs/protocols/gbs-update.md) | `app/protocol/schema/VersionSchema.php` | — |
| 目录服 DirService（Thrift） | [reverse-notes/tdir.md](../reverse-notes/tdir.md) | `app/protocol/schema/DirSchema.php` | — |
| 443 RemoteConfig | [server/apps/gateway/docs/protocols/http.md](../server/apps/gateway/docs/protocols/http.md) | `app/service/http/CloudCtrlService.php` | — |
| 8787 更新清单 | [server/apps/gateway/docs/protocols/gbs-update.md](../server/apps/gateway/docs/protocols/gbs-update.md) | `app/controller/FileServerController.php` | — |
| 游戏服 C2G/G2C 全量对照 + 实现状态 | [server/apps/gateway/docs/protocols/game-messages.md](../server/apps/gateway/docs/protocols/game-messages.md) | `app/service/game/handler/`、`config/game_protocol.php` | — |
| 游戏服 TConnd（`33 66`） | [server/apps/gateway/docs/game-gateway.md](../server/apps/gateway/docs/game-gateway.md) | `app/protocol/tconnd/` | — |
| Protobuf 代码生成 | [server/apps/gateway/docs/protocols/protobuf.md](../server/apps/gateway/docs/protocols/protobuf.md) | `proto/` | — |
| 上行命令总表 | [reverse-notes/lua-analysis/uplink-commands.md](../reverse-notes/lua-analysis/uplink-commands.md) | — | — |
| TSS 反外挂上报（0x215 `C2G_TSS_ANTI_DATA`） | [reverse-notes/tss-anti-data.md](../reverse-notes/tss-anti-data.md) | `app/service/game/anti/TssReportParser.php` | 2026-12-24/25 日志 |
| 消息 ID 全表（C2G 522 / G2C 805） | [reverse-notes/ref-impl/messages/msg_ids.md](../reverse-notes/ref-impl/messages/msg_ids.md) | — | — |

## 3. 客户端逆向

| 主题 | 去哪 |
|---|---|
| Lua 框架 / 模块 / 文件表 | `reverse-notes/lua-analysis/README.md`、`modules.md`、`files.md` |
| 登录与账号（C2G） | `reverse-notes/lua-analysis/c2g-analysis.md`、`deep/02-login-account.md` |
| 战斗 / 社交 / 经济 / 成长 / PVP / 剧情 | `reverse-notes/lua-analysis/deep/` |
| `.eifs` 封装 | `reverse-notes/eifs/README.md` |
| VFS（`data*.bytes`） | `reverse-notes/vfs/README.md` |
| AssetBundle | `reverse-notes/assetbundle/README.md` |
| APK 瘦身 / 启动类 dex patch 绕过完整性校验（统一双 ABI 正式包） | `client-apk/README.md` |
| 第三方单机版参考（协议速览/缺口/已证伪路径） | `reverse-notes/ref-impl/README.md` |
| 配置表解析与派生脚本 | `reverse-notes/ref-impl/scripts/` |
| **客户端改动与资源打包/发版** | [client-res/README.md](../client-res/README.md)（`src/data{1,3,4}` + `tools/build.py` + Actions） |
| **公开 hosts / 公开产物下载** | [redfox-dist/README.md](../redfox-dist/README.md)（`hosts` + GitHub Releases） |

## 4. 服务端运维

| 主题 | 去哪 |
|---|---|
| 本地运行、端口、测试 | `server/apps/gateway/README.md`、`server/apps/gateway/docs/operations.md` |
| 数据库与迁移 | `server/apps/gateway/docs/database.md` |
| 账号 / 令牌 / 云存档 | `server/apps/gateway/docs/account.md` |
| 架构 / 协议分层 / DI 约定 | `server/apps/gateway/docs/architecture.md` |
| AI 开发规则 | `server/apps/gateway/AGENTS.md` |

## 5. 调试入口

| 目的 | 命令 / 文件 |
|---|---|
| 跑全部测试 | `cd game-server && composer test` |
| 起全部 TCP/HTTP 进程 | `cd game-server && php windows.php` |
| 代码风格检查 | `cd game-server && composer cs:check` |
| 证书（设备需信任 `ca.crt`） | `server/apps/gateway/resource/certs/` |

## 6. 待补文档（规划）

- [ ] `docs/glossary.md` 术语表
- [ ] `docs/onboarding.md` 新机器 30 分钟跑起来
- [ ] `reverse-notes/docs/protocols/` 统一收纳协议结论
- [ ] `server/apps/gateway/docs/decisions/` ADR
