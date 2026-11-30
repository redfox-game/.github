# 编码规范

> 适用于 `game-server` 全部 PHP 代码。

## 1. 语言与文件

- PHP 8.3+，每个文件 `declare(strict_types=1);`。
- 一个文件一个类；类默认 `final`（需要继承/被 mock 的例外要写注释说明）。
- 文件编码 UTF-8，缩进 4 空格，行尾 LF。
- 生成代码（`app/protobuf/game/*`、`config/game_protocol.php`）文件头保留 `@generated` 标记，禁止手改。

## 2. 依赖注入

- controller / service / controller(game) / dispatcher 一律 **属性注入**：

```php
#[Inject]
private ShopService $shop;
```

- 构造函数注入仅用于：值对象 / 帧对象（`GameSession`、`GbsRequest`、`GameFrame`）、按配置构造的客户端（`EpayClient`）。
- `config/dependence.php` 只放注解表达不了的部分：命名实例、配置数组、接口绑定。

## 3. 命名

| 对象 | 规则 | 例 |
|---|---|---|
| Controller | `<域>Controller`，方法 `on<MsgName>` | `GuildController::onC2gGuildCreate` |
| Service | `<域>Service` | `GuildService` |
| 模型 | 单数表名驼峰 | `RoleCardTeam` → `role_card_teams` |
| 配置键 | 小写下划线 | `'default_scene_id'` |
| 常量 | 大写下划线 | `STATE_IN_GAME` |
| 测试 | `<被测类>Test` | `tests/Unit/Guild/GuildServiceTest.php` |

## 4. 错误处理

- 业务失败抛 `GameException`（携带 code/message），由 `MessageDispatcher` 统一转错误回包。
- 禁止 `die` / `exit` / `echo` / `var_dump`；日志用 `support\Log::{info,warning,error}`。
- 外部调用（HTTP/DB/Redis）必须捕获并降级或抛出，不允许静默吞掉。

## 5. 编解码

- 不手写 `pack('N')`、varint、skip；用 `app/protocol/binary` 的 `BinReader`/`BinWriter`。
- 同一线格式的不同消息只写 schema，不复制编解码流程。
- 未知字段统一 `skip`，不要因为新增字段抛错。

## 6. 数据库

- 迁移文件名 `YYYYMMDDHHMMSS_动词_名词.php`，必须可回滚（`down()` 完整）。
- 事务写在 Service；一次请求内不要嵌套事务。
- 查询限制显式 `limit`，禁止无界 `get()`。

## 7. 测试

- 单测放 `tests/Unit/<域>/`，一个被测类一个测试文件。
- 默认内存 SQLite（`phpunit.xml` 已设 `DB_DRIVER=sqlite`），不依赖外部服务。
- 断言业务结果（数据结构/金额/状态），不要断言日志文本。
- 新增 Service 必须带至少一个“正常 + 一个边界”的用例。

## 8. 注释

- 类注释写“职责 + 边界”，方法注释只在行为不直观时写。
- 禁止提交注释掉的整段旧代码（git 有历史）。
- TODO 必须带负责人或 issue 号。
