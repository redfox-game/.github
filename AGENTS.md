# AGENTS.md — 狐妖小红娘 逆向还原工作区

> AI 助手进入本工作区请先读本文件。人类入口见 [README.md](README.md) 与 [docs/INDEX.md](docs/INDEX.md)。
> 本仓库是 GitHub 组织 `redfox-game` 的 `.github` 仓库；同级目录 `game-server/`、`reverse-notes/` 等是各自独立的 Git 仓库。

## 1. 项目是什么

对《狐妖小红娘》手游 APK 做逆向，还原其服务端，使真机客户端能连上本地私服。

链路是「客户端 → 云控 → 地址服 → 版本服 → 目录服 → 游戏服」：

```text
APK/assets
  └─ cloudctrl.gcloud.qq.com:443        RemoteConfig（第一跳；**走官方**，本地不再应答）
  └─ gcloudgbs.com:8080/8085            地址服 QueryAddrSvr → 下发版本服地址
  └─ mtcls.qq.com:41001/41003/41005     版本服 VersionUpdate → 下发更新清单
  └─ mtcls.qq.com:41002/41004/41006     目录服 DirService → 下发服务器列表
  └─ <server>:9100                      游戏服 TConnd（33 66）→ 登录、联机
```

协议栈混合了 4 套线格式：**GBS 帧 + TDR**、**Thrift(pebble TBinaryProtocolT)**、**TLV**、**Protobuf(external_message)**。

## 2. 仓库地图

| 目录（本地） | GitHub 仓库 | 定位 | 技术栈 |
|---|---|---|---|
| `.`（本仓库） | `redfox-game/.github` | 组织门面、跨仓库索引、全局约定 | Markdown |
| `game-server/` | `redfox-game/game-server` | 服务端实现 + **协议真源**（proto / schema） | PHP 8.1 + webman/Workerman |
| `reverse-notes/` | `redfox-game/reverse-notes` | **逆向知识库**（协议结论、Lua 分析、IDA 记录）+ 解包工具链 | Markdown + Python |
| `client-mod/` | `redfox-game/client-mod` | **客户端 Lua 改动真源**（`src/`）+ 基线 + VFS 打包器 | Lua + Python |
| `game-admin/` | `redfox-game/game-admin` | 游戏后台管理面板（待建） | 待定 |
| `build-config/` | `redfox-game/build-config` | 客户端输入与清单（hosts、证书、filelist）；**大文件走 Release** | 配置/脚本 |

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
| IFS 整包打包 / 更新下发 | `client-mod/tools/ifs/`、`client-mod/README.md` |
| 改包后的 Lua / 资源配置 | `reverse-notes/lua-analysis/`、`reverse-notes/vfs/` |
| 消息 ID / 第三方单机版参考 | `reverse-notes/ref-impl/README.md`、`ref-impl/messages/msg_ids.md` |
| 跨仓库总索引 | `docs/INDEX.md` |

**单一真源规则**：协议字段只以 `proto/` 和 `app/protocol/schema/` 为准；文档只引用、不复述字段表，避免两边漂移。

## 4. 仓库边界与禁区

- 不要把 APK、`.ifs`（2.4 GB）、`data*.bytes` 提交进 Git；大文件放 GitHub Release，仓库只放 `checksums.txt` 和拉取脚本。
- 不要提交任何 `*.key` 私钥。
- `game-server/app/protobuf/`（含 `game/Metadata/`）是 protoc 生成物，**不要手改**，改 `proto/` 后重新生成。
- 不要跨仓库复制协议表；需要补充时在真源处改，另一侧只加链接。
- 各子目录是独立仓库，根仓库只跟踪 README / AGENTS.md / docs / `.gitignore`。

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

# 资源解包（产物不入 Git）
python client-mod/tools/ifs/ifs_unpack.py ...
python reverse-notes/vfs/scripts/vfs_extract.py ...
```

## 7. 调试环境事实

- 本机私服地址：`192.168.10.7`，真机地址 `192.168.10.4`（Redmi 24117RK2CC / Android 16）。
- **设备 hosts 用 Virtual Hosts 软件（VPN 方式）实现**，不是改 `/system/etc/hosts`：
  - `/system/etc/hosts` 是 FUSE 挂载，直接 `cat` 会报 `Transport endpoint is not connected`，**不代表劫持失效**。
  - 验证解析用 `adb shell su -c "ping -c 1 <域名>"`，看是否落到 `192.168.10.7`。
  - **Virtual Hosts 与 Reqable 抓包互斥**：两者都占 VPN，不能同时开。抓包前先关 Virtual Hosts，抓完再开。
- `adb pull` 在 Git Bash 下路径会被转换，必须加 `MSYS_NO_PATHCONV=1`。
- 设备已 root（KernelSU），可用 `adb shell su -c ...`。
- PostgreSQL / Redis 连接参数都走 `.env`（`DB_*` / `REDIS_*`，模板见 `game-server/.env.example`）；
  默认值仍是 `n100:5432` 库/用户 `redfox`、`127.0.0.1:6379`。
- 配置里 `192.168.10.7` 仍是硬编码（待收敛为环境变量），换网络时需同步改 `config/gbs.php`、`config/fileserver.php`。
- 客户端启动顺序：443 云控是第一跳，现在**走官方**——设备侧不能劫持 `cloudctrl.gcloud.qq.com`，
  否则会打到本地（已无 443 进程）空端口，客户端卡在拉配置。
- MSDK 走 HTTPDNS（APK 内 `assets/MSDKConfig.ini` 的 `CLOSE_HTTPDNS=false`），
  DNS 层劫持可能被绕过；排查登录问题时优先确认请求实际落到哪个 IP。
- MSDK 的 HTTP 客户端用 APK 自带 CA（`assets/cert/com_tencent_msdk_cacert.pem`，
  so 里硬编码 MD5 `247294da2f913ad84609b3bdd85c16f3`），**不信任本机自签证书**。
  本地 443 进程已删除，`ap6.ssl.msdk.qq.com` 也走官方。
- 真腾讯 `ap6.ssl.msdk.qq.com:443` 从设备可达（实测返回 `{"ret":-505,"msg":"url error!"}` 的 HTTP 响应）。
