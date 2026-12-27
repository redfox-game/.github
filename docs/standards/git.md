# Git 与协作规范

## 1. 分支模型

| 分支 | 用途 | 规则 |
|---|---|---|
| `main` | 可运行基线 | **禁止直接提交**，只接受经过验证的合并 |
| `feat/<域>` | 新功能 | 一个域一条，栈式（后者基于前者） |
| `fix/<主题>` | 缺陷修复 | 尽量小，一处问题一条 |
| `refactor/<范围>` | 结构调整 | 不改行为，必须单测全绿 |
| `docs/<主题>` | 文档 | 不动代码 |
| `chore/<范围>` | 构建/风格/工具 | 不动业务逻辑 |

- 跨阶段的改动（如目录重构）按阶段拆分支，**每阶段可独立回滚**。
- 分支名用英文小写与连字符，例如 `feat/game-social`、`refactor/game-controller-layer`。

## 2. 提交信息

格式：`type(scope): 中文说明`

```
feat(game): 卡牌/卡组服务与消息处理
fix(protocol): GBS comm 字段与 pebble reader 修正
refactor(structure): handler 迁移到 controller/game
docs(standards): 补目录与分层规范
chore(tools): 协议覆盖率脚本分组
```

- `type` ∈ `feat|fix|refactor|docs|test|chore|perf|build|ci`
- 一次提交只做一件事；大改动按“迁移 + 行为”分开提交。
- 破坏性改动在正文加 `BREAKING CHANGE:` 段。

## 3. 提交前检查（本地）

```bash
php -l <改动文件>
phpunit --testsuite unit            # 基线：105 tests / 971 assertions
```

分层门禁见 `structure.md` §6。

## 4. PR 约定

- 标题与提交信息同格式；正文写：**动机 / 改动 / 验证 / 风险**。
- 必填验证：命令 + 结果（贴关键输出）。
- 目录重构类 PR 额外附：`git diff --stat` 与“回滚方式”。
- 不把生成物、二进制、资源包放进 PR。

## 5. 禁止入库的内容

- 运行时产物：`runtime/`、`*.log`、SQLite 库（如 `redfox`）、缓存
- 构建产物：`vendor/`、`.phpunit.cache`、`__pycache__/`
- 官方二进制：APK、`.ifs`/`.eifs`、解包后的完整官方资源
- 敏感信息：密钥、证书私钥、数据库口令、`dbhub.toml`

## 6. 多仓库协作

- 协议字段以 `server/apps/gateway/proto` 为唯一真源；`reverse-notes` 只写结论并链接回真源。
- 客户端改动只在 `client-res/src`（data1/3/4 完整解包树）；统一打包/发版走 `client-res/tools/build.py` + 推送 `version.json` 触发 Actions；产物不入库。
- 全局文档入口固定在 `docs/INDEX.md`（`.github` 仓库），不复述内容，只放链接。
