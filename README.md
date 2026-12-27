# 狐妖小红娘 工作区

对应 GitHub 组织 `redfox-game` 下的仓库，每个目录即一个仓库（各自独立仓库）。

| 目录 | 远程仓库 | 可见性 | 定位 |
|---|---|---|---|
| `game-server/` | `redfox-game/game-server` | private | 服务端更新/账号/支付（待迁入 `server` monorepo） |
| `game/` | `redfox-game/game` | private | 游戏服 9100（待迁入 `server` monorepo） |
| `game-shared/` | `redfox-game/game-shared` | private | 服务端共享 PHP 库/迁移 |
| `client-res/` | `redfox-game/client-res` | private | 客户端 Lua 改动 + 全量资源/IFS 打包（data1/3/4 → ifs → Actions） |
| `client-apk/` | `redfox-game/client-apk` | private | 客户端 APK 修改 / 签名 / 打包 |
| `reverse-notes/` | `redfox-game/reverse-notes` | private | **逆向知识库** + 分析工具 + 原始输入本地缓存 |
| `redfox-dist/` | `redfox-game/redfox-dist` | **public** | 公开 hosts、APK/资源包 Release、校验清单 |
| `unity-pipeline/` | `redfox-game/unity-pipeline` | private | Unity AssetBundle 构建工具 |

## 从这里开始

| 你是谁 | 先读 |
|---|---|
| 人类 | [docs/INDEX.md](docs/INDEX.md)（知识总索引）→ 目标仓库的 `README.md` |
| AI / 编码助手 | [AGENTS.md](AGENTS.md)（仓库边界、路由表、禁区）→ 目标仓库的 `AGENTS.md` |

## 其它

- 整个项目是对 APK 的逆向还原：客户端 → 443 云控（走官方）→ 8080 地址服 → 41001 版本服 → 41002 目录服 → 9100 游戏服。
- 源码仓库默认 private；公开分发统一走 `redfox-dist`（仅 `hosts`、Release 产物与校验清单）喵。
- 大文件（APK、`.ifs` 2.4 GB、`data*.bytes`）不进 Git，放 GitHub Release；仓库只放清单与脚本。
- 本仓库是组织 `.github` 仓库，只跟踪本 README、`AGENTS.md`、`docs/` 与各子仓库的 `.gitignore`。
