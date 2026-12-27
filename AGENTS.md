# AGENTS.md — 狐妖小红娘 逆向还原工作区

> AI 助手进入本工作区请先读本文件。人类入口见 [README.md](README.md) 与 [docs/INDEX.md](docs/INDEX.md)。
> 本仓库是 GitHub 组织 `redfox-game` 的 `.github` 仓库；同级目录 `game-server/`、`reverse-notes/` 等是各自独立的 Git 仓库。

## 1. 项目是什么

对《狐妖小红娘》手游 APK 做逆向，还原其服务端，使真机客户端能连上本地私服。

链路是「客户端 → 地址服 → 版本服 → 目录服 → 游戏服」：

```text
APK/assets
  └─ gcloudgbs.com:8080/8085            地址服 QueryAddrSvr → 下发版本服地址
  └─ mtcls.qq.com:41001/41003/41005     版本服 VersionUpdate → 下发更新清单
  └─ mtcls.qq.com:41002/41004/41006     目录服 DirService → 下发服务器列表
  └─ <server>:9100                      游戏服 TConnd（33 66）→ 登录、联机
```

协议栈混合了 4 套线格式：**GBS 帧 + TDR**、**Thrift(pebble TBinaryProtocolT)**、**TLV**、**Protobuf(external_message)**。

## 2. 仓库地图

| 目录（本地） | GitHub 仓库 | 可见性 | 定位 | 技术栈 |
|---|---|---|---|---|
| `.`（本仓库） | `redfox-game/.github` | private（待收紧） | 组织门面、跨仓库索引、全局约定 | Markdown |
| `game-server/` | `redfox-game/game-server` | private | 更新/账号/支付服（待迁入 `server` monorepo） | PHP 8.1 + webman |
| `game/` | `redfox-game/game` | private | 游戏服 9100（待迁入 `server` monorepo） | PHP 8.1 + webman/GatewayWorker |
| `game-shared/` | `redfox-game/game-shared` | private | 共享 PHP 库/迁移（待迁入 `server/libs/shared`） | PHP |
| `client-res/` | `redfox-game/client-res` | private | **客户端 Lua 改动真源**（`src/data{1,3,4}`）+ 全量资源/IFS 打包与 Actions | Lua + Python + Actions |
| `client-apk/` | `redfox-game/client-apk` | private | 客户端 APK 修改/签名/打包（原 `reverse-notes/thin-apk`） | Python + Android 工具链 |
| `redfox-dist/` | `redfox-game/redfox-dist` | **public** | 公开产物仓库：`hosts`、APK/资源包 Release、校验清单 | 文本/Release |
| `reverse-notes/` | `redfox-game/reverse-notes` | private | **逆向知识库**（协议结论、Lua 分析、IDA 记录）+ 分析工具 + `inputs/` 本地缓存 | Markdown + Python |
| `unity-pipeline/` | `redfox-game/unity-pipeline` | private | Unity 2017.4.28f1 AssetBundle 构建工具 | C#/Python |
| `luaharness/` | `redfox-game/luaharness` | private | 客户端 Lua 本地测试 harness | Lua |

## 3. 路由表（问题 → 去哪找）

| 你要找 | 去看 |
|---|---|
| 协议字段定义（权威） | `game-server/proto/*.proto`、`game-server/app/protocol/schema/*.php` |
| 协议逆向结论、调用链 | `reverse-notes/tdir.md`、`reverse-notes/lua-analysis/` |
| 更新服怎么跑 | `game-server/README.md` → `game-server/docs/` |
| 游戏服登录/联机 | `game-server/docs/game-gateway.md` |
| 账号 / 数据库 | `game-server/docs/account.md`、`game-server/docs/database.md` |
| 客户端与服务端差异矩阵 | `game-server/docs/client-server-compare.md` |
| `.eifs` / VFS / AssetBundle 格式 | `reverse-notes/{eifs,vfs,assetbundle}/README.md` |
| IFS 整包打包 / 更新下发 / 自动发版 | `client-res/tools/build.py`、`client-res/README.md`、`client-res/.github/workflows/package-resource.yml` |
| data1/3/4 相对原版改动 | `client-res/src/`、`git -C client-res diff baseline-1.0.83 -- src` |
| 客户端 APK 打包 / 签名 / 瘦身 | `client-apk/README.md`、`client-apk/build.py` |
| 公开 hosts / 公开 APK / 资源包下载 | `redfox-dist/hosts`、`redfox-dist/README.md`（GitHub Releases） |
| 客户端原始输入 / 解包缓存 | `reverse-notes/inputs/README.md` |
| 改包后的 Lua / 资源配置 | `reverse-notes/lua-analysis/`、`reverse-notes/vfs/` |
| 消息 ID / 第三方单机版参考 | `reverse-notes/ref-impl/README.md`、`ref-impl/messages/msg_ids.md` |
| 跨仓库总索引 | `docs/INDEX.md` |

**单一真源规则**：协议字段只以 `proto/` 和 `app/protocol/schema/` 为准；文档只引用、不复述字段表，避免两边漂移。

## 4. 仓库边界与禁区

- 不要把 APK、`.ifs`（2.4 GB）、`data*.bytes` 提交进 Git；大文件放 GitHub Release，仓库只放 `checksums.txt` 和拉取脚本。
- 源码仓库一律 private；公开产物只走 `redfox-dist`（`hosts` + Release 产物 + 校验清单），不放源码/私钥/构建脚本。
- 不要提交任何 `*.key` 私钥。
- `game-server/app/protobuf/`（含 `game/Metadata/`）是 protoc 生成物，**不要手改**，改 `proto/` 后重新生成。
- 不要跨仓库复制协议表；需要补充时在真源处改，另一侧只加链接。
- 各子目录是独立仓库，根仓库只跟踪 README / AGENTS.md / docs / `.gitignore`。
- **客户端 Lua 改动唯一入口是 `client-res/src/`（data1/data3/data4 完整解包树）**，打包/发版统一走 `client-res/tools/build.py` + GitHub Actions（推送 `version.json` 触发）；排查/修复优先改还原的服务端（`game-server/`、`game/`、`game-shared/`），不要为了绕过服务端问题随手改客户端 Lua。

## 5. 全局约定

- 文档中文，代码/标识符英文；每份协议文档头部注明：状态、验证客户端版本、证据来源、关联代码路径。
- 逆向结论必须可复现：写清是哪份抓包、哪个 IDA 函数/地址、哪条真机日志。
- 文档命名：`docs/protocols/<协议名>.md`；决策记录：`docs/decisions/ADR-<序号>-<标题>.md`。
- README 只做导航，硬上限约 150 行，细节进 `docs/`。

## 6. 常用命令

```bash
# 服务端
cd game-server
composer install
composer test            # 单测，必须全绿
composer cs:check        # PSR-12 检查
php windows.php          # Windows 起全部进程
php start.php start      # Linux/macOS

# 资源解包 / 打包（产物不入 Git；完整流程见 client-res/README.md）
python reverse-notes/vfs/scripts/vfs_extract.py ...
cd client-res && python tools/build.py --base-ifs base_1.0.83.0.ifs --out dist --jobs 8
```

## 7. 调试环境事实

- 本机私服地址：`192.168.10.8`，真机地址 `192.168.10.4`（Redmi 24117RK2CC / Android 16）。
- **设备 hosts 用 Virtual Hosts 软件（VPN 方式）实现**，不是改 `/system/etc/hosts`：
  - `/system/etc/hosts` 是 FUSE 挂载，直接 `cat` 会报 `Transport endpoint is not connected`，**不代表劫持失效**。
  - 验证解析用 `adb shell su -c "ping -c 1 <域名>"`，看是否落到 `192.168.10.8`。
- `adb pull` 在 Git Bash 下路径会被转换，必须加 `MSYS_NO_PATHCONV=1`。
- 设备已 root（KernelSU），可用 `adb shell su -c ...`。
- PostgreSQL / Redis 连接参数都走 `.env`（`DB_*` / `REDIS_*`，模板见 `game-server/.env.example`）；
- 配置里 `192.168.10.8` 仍是硬编码（待收敛为环境变量），换网络时需同步改 `config/gbs.php`、`config/fileserver.php`。
- MSDK 走 HTTPDNS（APK 内 `assets/MSDKConfig.ini` 的 `CLOSE_HTTPDNS=false`），
  DNS 层劫持可能被绕过；排查登录问题时优先确认请求实际落到哪个 IP。
- MSDK 的 HTTP 客户端用 APK 自带 CA（`assets/cert/com_tencent_msdk_cacert.pem`，
  so 里硬编码 MD5 `247294da2f913ad84609b3bdd85c16f3`），**不信任本机自签证书**。
