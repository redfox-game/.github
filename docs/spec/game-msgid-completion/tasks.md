# Tasks：全量 C2G 消息收发与业务逻辑补全

> 依赖：`spec.md` 第 8 节决策确认后开始执行。
> 每完成一个任务，必须跑对应验证命令；不通过不进入下一任务。

## 阶段 0：准备

- [x] 0.1 确认 spec 第 8 节四项决策。
- [x] 0.2 记录基线：`php tools/protocol_coverage.php --list`、`composer test`、`php tools/smoke_handlers.php`、`php tools/e2e_client.php`。
- [x] 0.3 新增 `tools/gen_item_equip_slots.py`，解析 `client-res/src/data3/table/item.lua`，生成 `config/item_equip_slots.php`。
  - 验证：`php -r "var_dump(count(require 'config/item_equip_slots.php'));"` 数量 > 0；抽样 111→1（eltSlot2）、115→0（eltSlot1）。
- [x] 0.4 新增 `EquipService` 骨架与 `BagSyncFactory` 对 bag=2 的支持。

## 阶段 1：M1 装备

- [x] 1.1 `EquipService`：`slotOf`、`freeBagPos`、`findByPos`、`findEquippedBySlot`、`putOn`、`putOff`。
- [x] 1.2 `BagSyncFactory::make(roleid, 2)` 与 `equipColumn(roleid)`。
- [x] 1.3 `EquipHandler`：`c2g_equip_puton/putoff` 返回 `G2C_ITEMBAG_SWAP` + `G2C_EQUIP_PUTON/OFF`。
- [x] 1.4 `EquipHandler`：`starup/forge/wash/acceptwash/break_through/refine/enchant` 最小状态更新与回包。
- [x] 1.5 `ItemHandler`：`c2g_item_lock`、`c2g_item_resolve` 支持 bag=2。
- [x] 1.6 `RoleHandler`：选角后追加 `itembag_sync(1/2/7/8)` 与 `equipcol_sync`。
- [x] 1.7 单测 `tests/Game/EquipServiceTest`：穿脱、替换、越界、未知 res_id。
- [x] 1.8 冒烟 `smoke_handlers.php`：造装备→穿→查装备栏→脱→回背包。
- [x] 1.9 e2e：断言 `g2c_itembag_swap` 的 `l_bag/l_slot/r_bag/r_slot`。
- [x] 1.10 跑四项验证并记录结果。

## 阶段 2：M12 杂项 + M2 卡牌

- [x] 2.1 `c2g_delete_role`、`c2g_return_select`、`c2g_fetchsrole`、`c2g_getsrolename`、`c2g_get_role_avatar`。
- [x] 2.2 `c2g_change_role_name`、`c2g_role_powerup`、`c2g_transfer_overflow_exp`、`c2g_role_set_power_invisible`、`c2g_set_privacy_switch`。
- [x] 2.3 `c2g_common_message`、`c2g_get_global_var_list`、`c2g_get_area_global_var_list`、`c2g_query_client_patch`。
- [x] 2.4 `CardService` + `CardHandler`：抽卡/购买/升级/升阶/吞噬/锁定/置顶/羁绊。
- [x] 2.5 阵容：`cardteam_*` 全套与 `cardteam_recipe_*`。
- [x] 2.6 `cardavatar_*`、`get_role_card_team_brief`、`get_injure_card`。
- [x] 2.7 单测 + 冒烟 + e2e。

## 阶段 3：M3 技能/天赋/法宝

- [x] 3.1 `SpellService` + `SpellHandler`：学习/装备/卸下/选择/施放。
- [x] 3.2 天赋装备/卸下；`draw_spell`。
- [x] 3.3 法宝：`spirit_puton/eat/accepteat`；`sgem_*`、`spgem_*`、`pulse_*`、`soul_*`。
- [x] 3.4 单测 + 冒烟 + e2e。

## 阶段 4：M8 副本/战斗/场景交互

- [x] 4.1 先读客户端 fight/dungeon/scene proxy，确认是否 lockstep、回调字段。
- [x] 4.2 `DungeonService` + `DungeonHandler`：进入/离开/加载进度/完成/取消编队/加速/托管/选卡。
- [x] 4.3 战斗指令：`add/modify/give/clear_fight_command`、`select_dialog_option`、`query_quest_question`。
- [x] 4.4 场景交互：`spawn_doodad`、`operate_doodad`、`char_skip_arrange`。
- [x] 4.5 任务计数联动：副本通关、采物、击杀。
- [x] 4.6 单测 + 冒烟 + e2e。

## 阶段 5：M5 好友 + M6 组队

- [x] 5.1 `FriendService` + `FriendHandler`：增删/粉丝/推荐/赠礼/黑名单/特殊关注/结义/召回。
- [x] 5.2 `TeamManager` + `TeamHandler`：建队/邀请/申请/踢人/换队长/匹配/队伍信息。
- [x] 5.3 单测（内存状态机）+ 冒烟。

## 阶段 6：M7 商店

- [x] 6.1 `ShopService`：购买扣货币、发货、背包 sync。
- [x] 6.2 兑换/幸运奖励/等级奖励/团购/创投/一次性免费道具/砸蛋。
- [x] 6.3 `pay_*` 展示字段回包（不伪造到账）。
- [x] 6.4 单测 + 冒烟 + e2e。

## 阶段 7：M9 公会

- [x] 7.1 新增 guild 相关 migration（若缺表）。— 表已存在，无需新增 migration（guilds/guild_members/guild_applies/guild_buildings/guild_rights/guild_variables/guild_logs/guild_async_wars 均已在 20261130000200_create_social_tables.php）。
- [x] 7.2 `GuildService` + `GuildHandler`：创建/搜索/申请/审批/邀请/退出/踢人/职位/公告/设置/权限。
- [x] 7.3 签到/建设/上交/周薪/活跃/许愿/礼物盒/竞猜。
- [x] 7.4 跨服/联赛/合并/弹劾按 D7 ACK。
- [x] 7.5 单测 + 冒烟（另补 e2e 建会/拉信息/退会，均 ALL OK）。

## 阶段 8：M4 外观 + M10 活动

- [x] 8.1 `AppearanceService` + `AppearanceHandler`：头像/头像框/自定义外观/抽取/成就称号。
- [x] 8.2 `ActivityService` + `ActivityHandler`：签到/在线/限时/找回/八日签到。
- [x] 8.3 竞技/远征/迷宫/战令/音游/师徒/客栈/生活技能/战术：最小闭环。
- [x] 8.4 单测 + 冒烟。

## 阶段 9：M11 交易

- [x] 9.1 `TradeService`：sycee/diamond 挂单/查询/撤单/成交（单服）。
- [x] 9.2 单测 + 冒烟。

## 阶段 10：收口

- [x] 10.1 `php tools/protocol_coverage.php --list`：P0/P1 真实 handler 100%，无未知 msgid。
- [x] 10.2 新增 `tools/protocol_coverage.php --check` 退出码。
- [x] 10.3 `composer test`、`composer cs:check`、`smoke_handlers.php`、`e2e_client.php` 全绿。
- [x] 10.4 多轮 review：逐模块核对 proto 字段、required、客户端回调、DB 一致性。
- [x] 10.5 `docs/protocols/` 补每模块结论文档。— 已更新 `server/apps/gateway/docs/protocols/game-messages.md` 的「实现状态」分节（模块→handler 导航 + D7 允许名单）。
