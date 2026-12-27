# Spec：全量 C2G 消息收发与业务逻辑补全

> 状态：待评审
> 目标仓库：`server/apps/gateway/`（PHP 8.1 + webman/Workerman + PostgreSQL）
> 关联仓库：`client-res/`（客户端 Lua 真源，用来确认回调字段与时序）
> 验证客户端版本：以 `client-res/src` 当前基线为准
> 证据来源：`config/game_protocol.php`、`proto/external_message.proto`、`client-res/src/**`、`database/migrations/*`

## 1. 背景与目标

需求原文：根据现有资料，完成所有 game 的 msgid 的收发与逻辑编写，可自行分析、操作数据库、修改代码、查看客户端 lua 逻辑；编写过程中适当添加简单逻辑说明；完成后多轮验证、review，确保逻辑无误和协议关联性，直到完整跑通游戏逻辑。

本 spec 的目标：

1. 448 条唯一 C2G 消息全部有明确的收发行为（真实 handler / 兜底 ACK / 明确无响应但不报错）。
2. 玩家主流程所需系统全部落真实业务逻辑与持久化，而不是空回包：
   登录选角 → 背包/装备 → 卡牌/阵容 → 技能/法宝 → 场景/副本/战斗 → 任务 → 邮件 → 好友/组队 → 商店 → 公会 → 活动。
3. 每个模块有可复现验证：单测 + 真实 DB 冒烟 + 线级 e2e + 覆盖率报告。
4. 不伪造服务端无法权威计算的状态（跨服 PVP、真实支付、实时战斗结果等），这些只保证协议不阻塞客户端。

## 2. 现状（实测，2026-11-30）

`php tools/protocol_coverage.php`：

```
C2G 唯一 msgid：448
  真实 handler ：37 (8.3%)
  兜底 ACK     ：15
  兜底 空同步  ：384
  无响应       ：12
```

已有基础设施：

| 文件 | 作用 |
|---|---|
| `app/service/game/MessageDispatcher.php` | 扫描 `#[GameMessage]`，未命中走 `FallbackResponder` |
| `app/service/game/ProtocolCatalog.php` | 协议目录（req/rsp/kind） |
| `app/service/game/FallbackResponder.php` | 按目录空回包，含 UNSAFE 黑名单 |
| `app/service/game/RoleStateService.php` | 货币/道具/任务/场景/称号/签到持久化 |
| `app/service/game/BagSyncFactory.php` | `g2c_itembag_sync` 全量组包 |
| `app/service/game/handler/{Login,Role,Scene,Misc,Quest,Item,Mail}Handler.php` | 已有 37 条真实 handler |
| `config/game_protocol.php` | 448 条 C2G→G2C 目录 |
| `tools/proto_extract.py` | 按 message 名抽取 proto 定义 |
| `tools/protocol_coverage.php` | 覆盖率统计（`--list`） |
| `tools/smoke_handlers.php` | 真实 DB 驱动 dispatcher |
| `tools/e2e_client.php` | 线级握手→登录→选角→切图→任务→心跳 |

当前验证基线：`composer test` 71 tests / 370 assertions 全绿；`smoke_handlers.php` ALL OK；`e2e_client.php` ALL OK。

## 3. 关键设计决策（先定，避免各模块各写一套）

### D1 分发与兜底不变

- 真实 handler 仍用 `#[GameMessage(msgid, state: GameSession::STATE_IN_GAME)]`，返回 `list<Message|GameFrame>`。
- 未实现消息继续走 `FallbackResponder`；随着模块实现，兜底自动让位。
- 禁止把 `c2g_select_role`、`c2g_change_scene`、任务列表、背包全量同步等加入空包黑名单之外的行为。

### D2 持久化复用现有表，不新增表；装备穿戴状态用 `pos` 符号编码

`role_equips` 只有 `pos`，没有 `charid/equip_slot`。为避免改表与旧库迁移，约定：

- `pos >= 0`：在装备背包里，`pos` 即装备背包槽位。
- `pos <= -1`：已穿戴，装备栏槽位 `slot = -pos - 1`，取值 `0..5`（注意 `slot=0` 不能用 `-0` 表示）。

`role_cards`、`role_spirits`、`role_spells`、`role_talents`、`role_card_teams`、`role_friends` 等均按 migrations 现有列使用；缺列时新增 migration，不手改已应用迁移。

### D3 装备部位配置：从客户端 item 表生成，不手抄

服务端没有 item 配置。装备穿戴必须知道 `res_id → 部位(1..6)`，否则替换装备时客户端无法移除旧件。

- 新增 `tools/gen_item_equip_slots.py`：解析 `client-res/src/data3/table/item.lua`。
- 判定：行内包含 `itEquip`，且包含唯一 `eltSlot[1-6]`；行首整数即 `res_id`。
- 生成 `config/item_equip_slots.php`：`return [res_id => slot, ...];`
- `EquipService::slotOf(res_id)` 查表；查不到时回退 `0`（测试道具），并在日志 warning。

已验证客户端枚举与映射（`game_enum_define.lua` / `equipdefine.lua`）：

| eltSlot | 枚举值 = 协议 slot | 部位 | 显示 Pos |
|---|---|---|---|
| eltSlot1 | 0 | 头部 | 1 |
| eltSlot2 | 1 | 上衣 | 2 |
| eltSlot3 | 2 | 下装 | 3 |
| eltSlot4 | 3 | 鞋子 | 6 |
| eltSlot5 | 4 | 护手 | 5 |
| eltSlot6 | 5 | 首饰 | 4 |

协议里的 `slot` / `slot_list` 使用枚举值 `0..5`，不是显示 Pos。

`ITEM_BAG_TYPE`（`game_enum_define.lua`）：1 主背包 / 2 装备 / 3 法宝 / 4 装备栏 / 5 传承栏 / 6 神通栏 / 7 神通 / 8 行囊。

### D4 登录后主动推送全量持久化数据

`c2g_select_role` 的 5 帧之后，追加推送：

- `g2c_itembag_sync` type=1（主背包）、2（装备）、7（神通）、8（行囊）
- `g2c_equipcol_sync`（装备栏）
- 已有的任务/场景帧保持顺序不变

客户端 `EquipBagProxy` 靠 `g2c_itembag_sync type=2` 初始化装备背包，靠 `g2c_equipcol_sync` 初始化装备栏；不推则 UI 永远空。

### D5 装备穿脱的线级回包

客户端 `equipbagproxy.lua`：

- `C2G_EQUIP_PUTON(charid, slot_list=装备背包 pos 列表)`
  → 服务端回 `G2C_ITEMBAG_SWAP(charid, l_bag=4(ibtEquipCol), l_slot=部位, r_bag=2(ibtEquip), r_slot=背包 pos)`
  → 再回 `G2C_EQUIP_PUTON(char=charid, slot=部位, bag_slot=背包 pos)` 用于特效。
- `C2G_EQUIP_PUTOFF(charid, slot_list=已穿戴部位列表)`
  → `G2C_ITEMBAG_SWAP(charid, l_bag=2, l_slot=新背包 pos, r_bag=4, r_slot=部位)`
  → `G2C_EQUIP_PUTOFF(char=charid, slot=部位)`。

`l_slot` 必须等于客户端 item 配置的 `nParam2`（部位 1..6），否则客户端替换时会残留旧件。

### D6 单服内存态 + DB 兜底

组队、匹配、临时房间等用进程内单例（`TeamManager` 等）保存；DB 只落需要跨进程/重启恢复的最小字段。单机私服单 worker 场景可接受；若多 worker，再用 Redis。

### D7 无法权威计算的功能：协议可通、状态不伪造

以下只做参数校验与 ACK/空同步，不生成虚假排名、支付结果、跨服战报：

- `pay_*`、`sycee_trade_*`、`diamond_trade_*`（真实交易）
- `arena_*`、`wheel_arena_*`、`total_war_*`、`guild_league_*`（跨服/PVP 匹配）
- `gm_command`、`client_stat`、`tss_anti_data` 等运维/埋点
- `pvp_red_packet_start`、`friend_assistance_start` 等需要外部协作的启动类

### D8 校验与错误处理

- 所有写操作先校验 `roleid > 0`、数量 > 0、槽位存在、归属正确。
- 当前协议没有统一错误码，失败即不回包（客户端按超时/无变化处理），但必须 `Log::warning` 带 msgid 与关键参数。
- 不因单个坏包抛异常影响连接。

### D9 日志

- 业务摘要 `Log::info`：模块 + roleid + 动作 + 结果。
- 高频逐帧 `Log::debug`，遵循 `docs/logging.md`。
- 不在 handler 内自建 logger。

### D10 proto 兼容

客户端 pb 校验 proto2 `required`。新增 G2C 回包必须补齐 required 字段，否则整包被客户端丢弃。实现前用 `tools/proto_extract.py` 确认字段与 required 标记。

## 4. 模块分解

> 每个模块的统一步骤：
> 1. `python tools/proto_extract.py <C2G...> <G2C...>` 取字段；
> 2. 用 Grep 读对应客户端 proxy，确认回调读取哪些字段、是否需要主动推送；
> 3. 新建/扩展 handler + 持久化 service；
> 4. 扩展 `tools/smoke_handlers.php` 用例；
> 5. 跑 `composer test`、`smoke_handlers.php`、`e2e_client.php`、`protocol_coverage.php`。

### M1 装备与装备背包（P0）

- 新增 `config/item_equip_slots.php`（生成物）
- 新增 `tools/gen_item_equip_slots.py`
- 新增 `app/service/game/EquipService.php`
  - `equipBag(roleid)`、`equipColumn(roleid)`
  - `putOn(roleid, bagPosList)`、`putOff(roleid, slotList)`
  - `slotOf(resId)`、`freeBagPos(roleid)`、`findByPos`、`findEquippedBySlot`
  - `starUp`、`forge`、`wash`、`acceptWash`、`breakThrough`、`refine`、`enchant` 的最小状态更新
- 新增 `app/service/game/handler/EquipHandler.php`
  - `c2g_equip_puton`、`c2g_equip_putoff`
  - `c2g_equip_starup`、`c2g_equip_forge`
  - `c2g_equip_wash`、`c2g_equip_acceptwash`
  - `c2g_equip_break_through`、`c2g_equip_refine`、`c2g_equip_enchant`
- 扩展 `BagSyncFactory`
  - `supports(2)`，`make(roleid, 2)` 用 `role_equips.pos >= 0` 组 `THING_INFO.equip`
  - 新增 `equipColumn(roleid)` → `G2C_EQUIPCOL_SYNC`
- 扩展 `ItemHandler`
  - `c2g_item_lock` 支持 `bag_type=2`（直接改 `role_equips.is_lock`）
  - `c2g_item_resolve` 支持 `bag_type=2`（删除装备并加货币/材料）
- 扩展 `RoleHandler`
  - 选角后追加 `itembag_sync(1/2/7/8)` 与 `equipcol_sync`
- DB：`role_equips`（attrs/exattrs/ex_limits/ex_weight/enchant 以 JSON 存）
- 客户端依据：`equipbagproxy.lua`、`equipvo.lua`、`roleinfovo.lua`、`equipdefine.lua`
- 验证：smoke 造 1 件装备 → puton → 查询装备栏有 → putoff → 回背包；e2e 断言 `g2c_itembag_swap` 与 `g2c_equipcol_sync` 的槽位正确。

### M2 卡牌与阵容（P0）

- 新增 `app/service/game/CardService.php`
- 新增 `app/service/game/handler/CardHandler.php`
- 消息：`c2g_draw_card`、`c2g_buy_card`、`c2g_card_stageup`、`c2g_card_grow`、`c2g_card_absorb`、`c2g_card_lock`、`c2g_card_totop`、`c2g_card_bond_level_up`、`c2g_get_injure_card`、`c2g_get_role_card_team_brief`
- 阵容：`c2g_cardteam_create`、`c2g_cardteam_setone`、`c2g_cardteam_setname`、`c2g_cardteam_setcur`、`c2g_cardteam_save`、`c2g_cardteam_recipe_create/setname/save/apply`
- 外观联动：`c2g_cardavatar_setcur`、`c2g_cardavatar_combine`
- DB：`role_cards`、`role_card_teams`（缺表则新增 migration）
- 客户端依据：`cardbagproxy.lua`、`cardvo.lua`、`cardteam*`、`cardavatar*`
- 验证：抽卡→卡包出现→升级/升阶→上阵→队伍 brief 返回；smoke 断言 `role_cards` 行变化与回包帧。

### M3 技能 / 天赋 / 法宝 / 灵石 / 魂（P0）

- 新增 `app/service/game/SpellService.php`
- 新增 `app/service/game/handler/SpellHandler.php`
- 消息：`c2g_learn_spell`、`c2g_equip_spell`、`c2g_unequip_spell`、`c2g_select_spell`、`c2g_cast_spell`、`c2g_select_target`、`c2g_equip_talent`、`c2g_unequip_talent`、`c2g_draw_spell`、`c2g_equip_spell`、`c2g_equip_talent`
- 法宝：`c2g_spirit_puton`、`c2g_spirit_eat`、`c2g_spirit_accepteat`、`c2g_sgem_puton/putoff/eat`、`c2g_spgem_*`、`c2g_pulse_openslot/gemon/gemoff/gem_combine/gem_batch_combine`
- 魂：`c2g_soul_stageup`、`c2g_soul_grow`
- DB：`role_spells`、`role_talents`、`role_spirits`
- 客户端依据：`mainroleserviceskillpartial.lua`、`rolespirit_pr3/**`
- 验证：学技能→装备到槽→角色数据 begin 的 `spell_list/spell_slot_list` 一致。

### M4 外观 / 头像 / 图鉴（P1）

- 新增 `app/service/game/AppearanceService.php`
- 新增 `app/service/game/handler/AppearanceHandler.php`
- 消息：`c2g_change_portrait`、`c2g_change_portrait_box`、`c2g_avatar_change`、`c2g_avatar_change_color`、`c2g_avatar_custom_save/open/name`、`c2g_draw_avatar`、`c2g_query_draw_avatar_reward`、`c2g_avatar_attr_activated`、`c2g_tachie_activate/unlock`
- 持久化：`roles.extra.appearance`（头像/头像框/自定义配色/称号激活）
- 验证：改头像后再选角，`role_data_begin.portrait` 回读一致。

### M5 好友 / 社交（P1）

- 新增 `app/service/game/FriendService.php`
- 新增 `app/service/game/handler/FriendHandler.php`
- 消息：`c2g_friend_add/delete/getfans/present/addspecial/delspecial/oath/fate_data/rela_recall/sethinttype`、`c2g_blacklist_add/delete`、`c2g_query_recommend_friend`、`c2g_getsrolefriend`、`c2g_chat_inblacklist`、`c2g_sns_promotor_*`、`c2g_sns_share_msg`、`c2g_query_share_reward`、`c2g_send_barrage/get_barrage`
- DB：`role_friends`（缺黑名单列则加 migration）
- 验证：加好友→查询→拉黑→删除；回包与 DB 双向一致。

### M6 组队（P1）

- 新增 `app/service/game/TeamManager.php`（进程内单例）
- 新增 `app/service/game/handler/TeamHandler.php`
- 消息：`c2g_team_make/exit/leave/come_back/accept_invite/refuse_invite/accept_join/refuse_join/leader_change/apply_leader/deal_apply_leader/kick_member/call_back/deal_call_back/get_team_info/team_get_friend_list/change_flag/get_teams/change_target/match/stop_match/change_commander/query_game_variable/sync_npc_dialog`
- 验证：创建队→加人→换队长→踢人→退队；单测覆盖内存状态机。

### M7 商店 / 抽卡 / 兑换 / 充值展示（P1）

- 新增 `app/service/game/ShopService.php`
- 新增 `app/service/game/handler/ShopHandler.php`
- 消息：`c2g_buy_shop_item`、`c2g_exchange_gold`、`c2g_buy_lucky_reward`、`c2g_buy_level_reward`、`c2g_group_buy`、`c2g_receive_group_buy_reward`、`c2g_buy_venture_capital`、`c2g_receive_venture_capital_reward`、`c2g_once_free_item`、`c2g_hit_egg_hit`、`c2g_hit_egg_update_free_charge_status`、`c2g_query_group_buy_role_count`
- `pay_*`：仅回 `g2c_pay_*` 展示字段（D7 不伪造到账）
- 验证：买道具扣货币并发背包 sync；余额不足不回包并 warning。

### M8 副本 / 战斗 / 场景交互（P0）

- 新增 `app/service/game/DungeonService.php`
- 新增 `app/service/game/handler/DungeonHandler.php`
- 消息：`c2g_enter_dungeon`、`c2g_leave_dungeon`、`c2g_dungeon_load_progress`、`c2g_dungeon_complete`、`c2g_dungeon_cancel_arranged`、`c2g_set_dungeon_accelerated`、`c2g_set_dungeon_hosted`、`c2g_dungeon_pick_card`、`c2g_spawn_doodad`、`c2g_operate_doodad`、`c2g_char_skip_arrange`、`c2g_pause_dungeon_record`
- 战斗指令：`c2g_add_fight_command`、`c2g_modify_fight_command`、`c2g_give_fight_command`、`c2g_clear_fight_command`、`c2g_select_dialog_option`、`c2g_query_quest_question`
- 任务联动：`dungeon_complete` 增加 `role_quests.pass_dungeon_count`；`operate_doodad` 增加 `kill_doodad_count`
- 客户端依据：`sceneproxy`、`dungeon*`、`fight*`（实现前 Grep 确认回调）
- 验证：进入副本→完成→任务计数+1→离开；e2e 串起来。

### M9 公会（P1）

- 新增 `app/service/game/GuildService.php`
- 新增 `app/service/game/handler/GuildHandler.php`
- 基础：`guild_create/search/get_info/get_apply/apply/accept/deny/deny_all/invite/leave/kick/set_title/modify_name/modify_notice/mass_send_notice/build/set_setting/set_rights/get_rights/get_brief/get_guild_list/get_guild_num/get_record/sign/boss_sign/handin_item/handin_goods/get_goods_list/goods_draw_reward/help_handin_goods/goods_seek_help/draw_week_gold/get_liveness_info/draw_liveness_salary/get_liveness_salary/get_wish_wall/make_wish/get_wish/get_guess_info/guess/get_member_gift_box/distribute_gift_box/get_redpacket_item_list/sync_redpacket_item/chat_forbid/set_variable/bind_group/unbind_group/send_group_msg/fast_apply`
- DB：`guilds`、`guild_members`、`guild_applies`、`guild_records`（缺表新增 migration）
- 跨服/联赛（`guild_league_*`、`async_war_*`、`combine_*`、`impeach/oppose/cancel`）按 D7 只保证 ACK。
- 验证：建会→申请→同意→升职→签到→离开。

### M10 活动与玩法（P2，按优先级）

- 新增 `app/service/game/ActivityService.php` + `handler/ActivityHandler.php`
- 签到/在线/限时/找回：`query_online_reward`、`query_limited_time_reward`、`newbie_check_in`、`eight_day_check_in_*`、`retrieve_reward`、`take_recall_reward`、`take_fm_level_reward`、`take_fm_daily_reward`
- 抽奖/祈福：`draw_var_limit_reward`、`draw_card`、`draw_spell`、`draw_avatar`（部分已归 M2/M4）
- 竞技/远征/迷宫/战令/音游/师徒/客栈/生活技能：`arena_*`、`expedition_*`、`maze_*`、`battle_pass_*`、`music_game_*`、`master_*`、`hotel_*`、`prof_*`、`tactics_*`、`card_arena_*`、`total_war_*`
- 每个玩法只实现客户端可感知的最小闭环（进入/退出/领奖/查询），跨服对抗按 D7。
- 验证：每个功能至少一条 smoke 用例，回包非空且不抛异常。

### M11 交易（P2）

- `sycee_trade_*`、`diamond_trade_*`：单服内存订单簿 + `role_trades` 表；`pay_*` 按 D7。
- 验证：挂单→查询→撤单。

### M12 杂项与查询（P0/P1）

- 角色：`c2g_delete_role`、`c2g_return_select`、`c2g_fetchsrole`、`c2g_getsrolename`、`c2g_get_role_avatar`、`c2g_change_role_name`、`c2g_role_powerup`、`c2g_transfer_overflow_exp`、`c2g_query_drole`、`c2g_role_set_power_invisible`、`c2g_set_privacy_switch`
- 变量：`c2g_common_message`、`c2g_get_global_var_list`、`c2g_get_area_global_var_list`、`c2g_query_client_patch`、`c2g_set_city/lbs/lbs_flag/lbs_recommend`
- 其他：`c2g_ask_duel/answer_duel/duel`、`c2g_play_action/stop_action/play_canbai_action`（已实现部分）、`c2g_set_operate_type`、`c2g_query_quest_question`
- 验证：查询类返回对应列表；删除角色校验二次确认字段。

## 5. 测试与验收

### 5.1 单元测试（phpunit）

- 新增 `tests/Game/` 下按模块分文件：
  - `EquipServiceTest`、`CardServiceTest`、`SpellServiceTest`、`FriendServiceTest`、`TeamManagerTest`、`ShopServiceTest`、`DungeonServiceTest`、`GuildServiceTest`
- 覆盖：状态迁移、边界（负数量、越界槽位、非本角色对象）、幂等。
- 要求：`composer test` 全绿，且新代码 PSR-12：`php vendor/bin/php-cs-fixer fix <files> --config=.php-cs-fixer.php`。

### 5.2 真实 DB 冒烟

- 扩展 `tools/smoke_handlers.php`：每个模块至少 1 条用例；结束时清理测试数据并还原角色字段。
- 要求：`ALL OK`，无「无回包」告警（明确无响应消息除外）。

### 5.3 线级 e2e

- 扩展 `tools/e2e_client.php`：
  - 登录→选角→收到 4 类背包 + 装备栏同步
  - 装备穿脱→`g2c_itembag_swap` 槽位正确
  - 卡牌上阵→队伍 brief
  - 进副本→完成→任务计数
  - 商店购买→背包变更
- 要求：`ALL OK`。

### 5.4 覆盖率

- `php tools/protocol_coverage.php --list`：
  - P0/P1 消息：真实 handler 100%
  - 全量 448：无「未知 msgid」；剩余兜底只允许 D7 明列类别
- 新增 `tools/protocol_coverage.php --check` 失败退出码，便于 CI。

### 5.5 验收标准

1. 448 条 C2G 全部能在目录中找到回包或明确无响应，日志无「未知 msgid」。
2. 主流程（登录→场景→任务→背包→装备→卡牌→技能→副本→商店→邮件→好友→组队→公会）可完整操作。
3. `composer test`、`smoke_handlers.php`、`e2e_client.php`、`cs:check` 全绿。
4. 文档：`docs/protocols/` 为每个新模块补一份结论文档（只写结论+证据，不复述字段表）。

## 6. 风险与限制

- **无 item/card/skill 配置**：服务端只负责状态与同步；属性计算主要依赖客户端配置表。涉及数值结算（战斗伤害、抽卡概率）时以客户端/配置为准，服务端不重复实现。
- **实时战斗**：客户端是否为 lockstep/服务端权威需在 M8 前确认；若客户端自算，服务端只做进入/退出/结算校验。
- **跨服/PVP/支付**：按 D7 不伪造结果，可能表现为功能不可用但不阻塞。
- **数据表解析**：`item.lua` 为 Lua 字面量，生成器用启发式解析；若新增装备 res_id 未覆盖，`slotOf` 回退并 warning。
- **Proto required**：所有新回包必须由 `proto_extract` 核对 required 字段。

## 7. 交付顺序

1. M1 装备（含生成器、登录全量推送、穿脱 swap）
2. M12 杂项查询 + M2 卡牌阵容
3. M3 技能/天赋/法宝
4. M8 副本/战斗/场景交互
5. M5 好友 + M6 组队
6. M7 商店
7. M9 公会基础
8. M4 外观 + M10 活动玩法
9. M11 交易
10. 全量回归与覆盖率收口

## 8. 需要你确认的决策

1. 装备穿戴状态用 `role_equips.pos` 负值编码，不改表 —— 是否接受？
2. 装备部位配置从客户端 `item.lua` 生成 `config/item_equip_slots.php` —— 是否接受？
3. 跨服 PVP / 真实支付 / 交易按「协议可通、不伪造结果」处理 —— 是否接受？
4. 按第 7 节顺序逐模块实现并逐模块验证 —— 是否接受？
