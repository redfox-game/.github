# 目录与分层规范

> 适用范围：`game-server`、`reverse-notes`、`client-res`。
> 本文是**契约**：新增文件先对照本表决定放哪里，放不下再讨论，不要就地开新目录。

## 1. 分层原则

1. **一个概念一个位置**：协议入口、业务规则、持久化、编解码、进程各自只有一处归属。
2. **入口即契约**：`#[GameMessage]` 标注的方法就是 Controller，请求类型与回包类型必须写在同一个方法里。
3. **依赖单向**：`process → controller → service → model`；反向依赖一律禁止。
4. **生成物只读**：`app/protobuf`、`config/game_protocol.php` 由工具生成，禁止手改。
5. **可机器校验**：分层是否破线用脚本卡住（见 §6），不靠自觉。

## 2. Spring 类比（心智模型）

| Spring | 本项目 | 位置 |
|---|---|---|
| `@RequestMapping` | `#[GameMessage(C2G_MESSAGE_ID::...)]` | `app/controller/game/` |
| Controller 方法 | `onXxx(C2G_X $req, GameSession $s): array` | 同上 |
| `@RequestBody` / `@ResponseBody` | `C2G_*` / `G2C_*`（protobuf） | `app/protobuf/game/` |
| DispatcherServlet | `MessageDispatcher` | `app/messaging/` |
| HandlerInterceptor | `state: GameSession::STATE_IN_GAME` 校验 | `app/messaging/` |
| `HttpSession` | `GameSession` | `app/service/game/` |
| `@Service` | `*Service.php` | `app/service/game/<域>/` |
| Repository / Mapper | `app/model/*` + `database/migrations` | — |
| 404 兜底 | `FallbackResponder` + `ProtocolCatalog` | `app/messaging/` |

## 3. game-server 目录

```
server/apps/gateway/
├─ app/
│  ├─ process/                 # Workerman 进程入口（gbs_* / game / webman 8787）
│  ├─ controller/
│  │  ├─ http/                 # 8787：Pay、Account、Health、FileServer（443 云控/MSDK 已移除）
│  │  └─ game/                 # 9100：原 handler/*，按域分文件（XxxController.php）
│  ├─ middleware/              # ApiAuth、ObserveRequest 等
│  ├─ messaging/               # 分发骨架（非业务）
│  │  ├─ MessageDispatcher.php
│  │  ├─ HandlerRegistry.php   # 扫描 app/controller/game（递归）
│  │  ├─ ProtocolCatalog.php
│  │  └─ FallbackResponder.php
│  ├─ service/
│  │  ├─ game/                 # 业务规则（按域拆子目录）
│  │  ├─ account/ gbs/ http/ pay/ update/
│  ├─ model/                   # 表映射（casts/relations only）
│  ├─ protocol/                # binary / codec / schema / wire / gbs / tconnd / pebble / game(注解)
│  ├─ protobuf/                # @generated，禁止手改
│  └─ bootstrap/
├─ config/                     # 含生成物 game_protocol.php
├─ database/migrations|seeders/
├─ proto/                      # .proto 唯一真源
├─ resource/                   # 证书、静态清单
├─ docs/                       # 架构 / 协议 / 运维
├─ tests/  Unit/<域>/  Functional/
├─ tools/  gen/  smoke/  e2e/
├─ Protocols/                  # Workerman 协议类（保留，见 §5）
├─ runtime/                    # gitignore
└─ vendor/                     # gitignore
```

## 4. 分层契约

### 4.1 Controller（`app/controller/game/*.php`）

- 只做四件事：**取参数 → 调 Service → 组回包 → 返回帧列表**。
- 必须：`#[GameMessage(...)]` 标注；一个方法一个 msgid；方法名 `on<MsgName>`。
- 禁止：`use app\model\*`、`Db::`、`sleep`、跨域多步编排（>2 步下沉 Service）。
- 同步回包**必须**出现在 `return [...]`；异步推送单独方法，命名以 `push`/`broadcast` 开头。

```php
#[GameMessage(C2G_MESSAGE_ID::c2g_exchange_gold, state: GameSession::STATE_IN_GAME)]
public function onExchangeGold(C2G_EXCHANGE_GOLD $req, GameSession $s): array
{
    $r = $this->shop->exchangeGold($s->roleid(), $req->getCount()); // 规则在 Service

    $rsp = new G2C_EXCHANGE_GOLD();
    $rsp->setCode($r->code);
    $rsp->setGold($r->gold);

    return [$rsp, ...$this->bag->syncFrames($s->roleid())];
}
```

### 4.2 Service（`app/service/game/**`）

- 只做：校验、计算、事务、落库，返回**领域结果**（标量 / 数组 / readonly DTO）。
- 禁止：`use app\protobuf\game\*`、构造 `GameFrame`、读取请求对象。
- 事务边界在这里（`Db::transaction`）；业务异常统一抛 `GameException`，由 Dispatcher 转错误回包。

### 4.3 Model

- 只放 `$table` / `$casts` / 关系 / 软删。
- 复杂查询不下放 Model，写进 Service（或后续的 Repository）。

### 4.4 Messaging（框架层）

- 扫描 `app/controller/game`（递归 `*Controller.php`）建立 `msgid → 类::方法` 映射，缓存到 `runtime/game_msg_map.php`；
- 状态校验、未知 msgid 兜底、payload 日志都只在这一层。

## 5. 两处保留的例外

1. `Protocols/`（`Gbs.php`、`GameTconnd.php`）：Workerman 的 scheme 解析依赖 `Protocols\Xxx` 命名空间与 `config/process.php` 里的 `GameTconnd://`，**保留在根目录**。
2. `app/service/game/GameSession.php`：会话对象被 Controller 与 Service 共用，属“值对象 + 会话态”，不受 Service 的 protobuf 禁令约束。

## 6. 质量门禁

```bash
php -l <改动文件>
phpunit --testsuite unit
grep -rn "app\\\\protobuf" app/service --include="*Service.php"        # 必须为空
grep -rn "app\\\\model\|Db::" app/controller/game --include="*.php"      # 必须为空
php tools/protocol_coverage.php                                        # 未覆盖 msgid 清单
```

文件体量红线（超出按**子域**拆，不按层拆）：Controller ≤ 400 行、Service ≤ 800 行、Model ≤ 80 行。

## 7. 跨仓库结构

| 仓库 | 可见性 | 定位 | 允许放 | 禁止放 |
|---|---|---|---|---|
| `server` | private | 服务端 monorepo：`apps/gateway` + `apps/game` + `apps/admin` + `libs/shared` | PHP、proto、迁移、测试、工具、Vue 后台源码 | 客户端资源、APK |
| `client-res` | private | 客户端 Lua 改动 + 全量资源/IFS 打包 | `src/` 完整解包树、`overrides/`、`tools/build.py`、`version.json`、Actions workflow | 二进制容器、APK |
| `client-apk` | private | APK 修改/签名/打包 | `build.py`、签名脚本、公开证书、校验清单 | APK 本体、私钥 |
| `redfox-dist` | **public** | 公开分发 | `hosts`、Release 产物、checksums/校验清单、README | 源码、私钥、构建脚本 |
| `reverse-notes` | private | 逆向结论 + 工具 | 文档、分析脚本、结构分析、原始输入清单（`inputs/`） | 可运行成品、官方资源包 |
| `docs`（`.github`） | private（待收紧） | 全局索引与规范 | `INDEX.md`、`standards/`、`AGENTS.md` | 业务代码 |

## 8. 迁移阶段

| 阶段 | 内容 | 风险 | 验收 |
|---|---|---|---|
| 0 | 本规范 + `.gitignore` 补运行产物 | 零 | 文档可读 |
| 1 | 运行产物/数据文件归位 | 低 | 文档命令可跑 |
| 2 | `service/game/handler/*` → `app/controller/game/*Controller.php`；扫描改递归 | 中 | `php -l` + 单测绿 |
| 3 | `app/service/game/*` 按域拆子目录；全量 `use` 改写 | 高 | 单测绿 + E2E 冒烟 |
| 4（可选） | 规则下沉：超大 Controller 里的计算与落库抽到 Service | 高 | 每个域拆完跑单测 |
