# 狐妖小红娘 工作区

对应 GitHub 组织 `redfox-game` 下的仓库，每个目录即一个仓库（各自独立仓库）。

| 目录 | 远程仓库 | 定位 |
|---|---|---|
| `game-server/` | `redfox-game/game-server` | 服务端实现（webman）+ **协议真源**（proto / schema） |
| `reverse-notes/` | `redfox-game/reverse-notes` | **逆向知识库**（协议结论、Lua 分析、IDA 记录）+ 解包/格式分析工具 |
| `client-mod/` | `redfox-game/client-mod` | **客户端 Lua 改动真源** + 统一资源打包（data1/3/4 → ifs → Actions Release） |
| `game-admin/` | `redfox-game/game-admin` | 游戏后台管理面板（待建） |
| `build-config/` | `redfox-game/build-config` | 客户端输入与清单（hosts、证书、filelist）；大文件走 Release |

## 从这里开始

| 你是谁 | 先读 |
|---|---|
| 人类 | [docs/INDEX.md](docs/INDEX.md)（知识总索引）→ 目标仓库的 `README.md` |
| AI / 编码助手 | [AGENTS.md](AGENTS.md)（仓库边界、路由表、禁区）→ 目标仓库的 `AGENTS.md` |

## 其它

- 整个项目是对 APK 的逆向还原：客户端 → 443 云控（走官方）→ 8080 地址服 → 41001 版本服 → 41002 目录服 → 9100 游戏服。
- 大文件（APK、`.ifs` 2.4 GB、`data*.bytes`）不进 Git，放 GitHub Release；仓库只放清单与脚本。
- 本仓库是组织 `.github` 仓库，只跟踪本 README、`AGENTS.md`、`docs/` 与各子仓库的 `.gitignore`。
