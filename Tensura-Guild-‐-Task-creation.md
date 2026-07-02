# Tensura Guild委托任务JSON编写Wiki

这份文档用于给数据包作者、整合包作者或模组维护者新增“自由公会”委托任务。当前公会委托是数据驱动的，大多数新任务只需要新增一个JSON文件和对应语言文件，不需要改Java代码。

## 文件位置

公会委托JSON放在：

```text
src/main/resources/data/tensura_guild/guild_tasks/<task_id>.json
```

例如：

```text
src/main/resources/data/tensura_guild/guild_tasks/kill_5_slimes.json
```

这个文件会注册成任务ID：

```text
tensura_guild:kill_5_slimes
```

如果用数据包扩展，也可以放在自己的命名空间下：

```text
data/<your_namespace>/guild_tasks/<task_id>.json
```

任务ID会变成：

```text
<your_namespace>:<task_id>
```

文件名建议只用小写英文字母、数字和下划线，例如`collect_8_magic_ore_shards.json`。

## 最小结构

一个任务至少需要这些字段：

```json
{
  "title": "task.tensura_guild.collect_4_hipokute_flowers.title",
  "description": "task.tensura_guild.collect_4_hipokute_flowers.description",
  "rank": "F",
  "required_item": "tensura:hipokute_flower",
  "amount": 4,
  "reward_item": "tensura:bronze_coin",
  "reward_count": 6,
  "experience": 5
}
```

`title`和`description`是语言文件key，不是直接显示文本。必须在语言文件里补翻译，否则游戏里会显示key本身。

语言文件位置：

```text
src/main/resources/assets/tensura_guild/lang/zh_cn.json
src/main/resources/assets/tensura_guild/lang/en_us.json
```

语言条目例子：

```json
{
  "task.tensura_guild.collect_4_hipokute_flowers.title": "收集4朵希波库特花",
  "task.tensura_guild.collect_4_hipokute_flowers.description": "希波库特花是恢复药与精炼配方的重要材料。带回4朵希波库特花吧！"
}
```

## 字段总表

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `title` | 字符串 | 是 | 无 | 任务标题的翻译key。 |
| `description` | 字符串 | 是 | 无 | 任务描述的翻译key。 |
| `rank` | 字符串 | 否 | `F` | 任务等级。可用`F`、`E`、`D`、`C`、`B`、`A`、`S`。大小写会被标准化。 |
| `target` | 资源ID | 否 | 无 | 讨伐目标实体ID。有这个字段就是讨伐任务。 |
| `required_item` | 资源ID | 否 | 无 | 提交物品ID。有这个字段就是提交物品任务。 |
| `required_item_tag` | 资源ID | 否 | 无 | 提交物品标签ID。背包内任意匹配标签的物品都可提交。 |
| `required_mod` | 字符串 | 否 | 无 | 依赖的modid。如果该mod没加载，任务不会进入任务池。 |
| `amount` | 正整数 | 是 | 无 | 讨伐数量或提交数量。定位群体刷新任务会被`spawn_count`到`spawn_max_count`的随机数量覆盖。 |
| `reward_item` | 资源ID | 是 | 无 | 奖励物品ID。 |
| `reward_count` | 正整数 | 是 | 无 | 奖励物品数量。 |
| `experience` | 整数 | 否 | `5` | 完成后获得的冒险经验。小于0会按0处理。 |
| `party_only` | 布尔值 | 否 | `false` | 是否必须小队接取。设为`true`时，需要玩家在至少2名在线成员的小队中，由队长接取。 |
| `reward_per_member` | 布尔值 | 否 | `false` | 小队接取时是否每个参与成员都获得完整物品奖励。否则奖励按在线参与成员平分，余数给队长。 |
| `experience_per_member` | 布尔值 | 否 | `false` | 小队接取时是否每个参与成员都获得完整冒险经验。否则经验按在线参与成员平分，余数给队长。 |
| `structure_tag` | 资源ID | 否 | 无 | 结构范围讨伐用。击杀必须发生在这个结构标签内某个结构附近。 |
| `structure_radius` | 整数 | 否 | `0` | 结构范围半径。必须大于0才会和`structure_tag`一起生效。 |
| `time_limit_ticks` | 非负整数 | 否 | 见下文 | 任务限时，单位tick。`20tick=1秒`。建议需要限时就显式填写。 |
| `spawn_target` | 布尔值 | 否 | `false` | 是否接取后生成目标坐标，并在玩家接近坐标后刷新目标实体。只对讨伐任务有效。 |
| `spawn_radius` | 整数 | 否 | `0` | 目标坐标离接取玩家的最大水平距离。必须大于0才会让`spawn_target`生效。 |
| `spawn_min_distance` | 整数 | 否 | `0` | 目标坐标离接取玩家的最小水平距离。会被限制在`0..spawn_radius`。 |
| `spawn_trigger_distance` | 整数 | 否 | `0` | 玩家离目标坐标多近时刷新目标实体。必须大于0才会让`spawn_target`生效。 |
| `spawn_count` | 整数 | 否 | `1` | 定位刷新任务一次刷新目标的最小数量。 |
| `spawn_max_count` | 整数 | 否 | `1` | 定位刷新任务一次刷新目标的最大数量。小于`spawn_count`时会被修正到`spawn_count`。 |
| `spawn_biomes` | 资源ID数组 | 否 | `[]` | 限定目标坐标所在生物群系。为空时不限制生物群系。 |
| `refresh_chance` | 小数 | 否 | `1.0` | 委托栏刷新时进入候选池的概率，范围`0.0..1.0`。手动命令添加不受这个概率限制。 |

## 任务类型

### 1.普通讨伐任务

使用`target`指定实体ID，`amount`是需要击杀的数量。

```json
{
  "title": "task.tensura_guild.kill_5_slimes.title",
  "description": "task.tensura_guild.kill_5_slimes.description",
  "rank": "F",
  "target": "minecraft:slime",
  "amount": 5,
  "reward_item": "tensura:bronze_coin",
  "reward_count": 6,
  "experience": 5
}
```

进度来源是玩家击杀事件。只有实际击杀目标实体才会增加进度。

### 2.提交物品任务

使用`required_item`或`required_item_tag`。玩家提交任务时会检查背包数量并扣除物品。

```json
{
  "title": "task.tensura_guild.collect_5_magic_ore_shards.title",
  "description": "task.tensura_guild.collect_5_magic_ore_shards.description",
  "rank": "F",
  "required_item": "tensura:magic_ore_shard",
  "amount": 5,
  "reward_item": "tensura:bronze_coin",
  "reward_count": 6,
  "experience": 5
}
```

`craft_*`命名的任务本质上也是提交物品任务。系统不会监听合成事件，只会在提交时检查背包物品。

### 3.物品标签提交任务

如果多个物品都能算同一种材料，用`required_item_tag`。

```json
{
  "title": "task.tensura_guild.collect_64_oak_tool_racks.title",
  "description": "task.tensura_guild.collect_64_oak_tool_racks.description",
  "rank": "D",
  "required_item_tag": "tensura_guild:tool_rack",
  "amount": 64,
  "reward_item": "tensura:silver_coin",
  "reward_count": 10,
  "experience": 20
}
```

对应标签文件示例：

```text
src/main/resources/data/tensura_guild/tags/item/tool_rack.json
```

```json
{
  "replace": false,
  "values": [
    "tensura:oak_tool_rack",
    "tensura:spruce_tool_rack"
  ]
}
```

不建议同时写`required_item`和`required_item_tag`，除非你明确希望两者任意一种都能计数。

### 4.结构范围讨伐任务

使用`target`、`structure_tag`和`structure_radius`。目标实体必须在结构标签对应结构附近被击杀才计数。

```json
{
  "title": "task.tensura_guild.party_clear_giant_ant_nest.title",
  "description": "task.tensura_guild.party_clear_giant_ant_nest.description",
  "rank": "E",
  "target": "tensura:giant_ant",
  "amount": 20,
  "reward_item": "tensura:silver_coin",
  "reward_count": 30,
  "experience": 25,
  "party_only": true,
  "experience_per_member": true,
  "structure_tag": "tensura_guild:giant_ant_nests",
  "structure_radius": 150
}
```

结构标签文件示例：

```text
src/main/resources/data/tensura_guild/tags/worldgen/structure/giant_ant_nests.json
```

```json
{
  "values": [
    "tensura:nests/giant_ant"
  ]
}
```

`structure_radius`是方块距离。半径太小会导致玩家在结构边缘击杀不计数，通常建议按结构尺寸留一些余量。

### 5.接取后给坐标并刷新目标的讨伐任务

使用`spawn_target:true`。玩家接取任务后会得到目标坐标；到达`spawn_trigger_distance`范围内后，系统会在目标附近寻找地面刷新实体。

单体例子：

```json
{
  "title": "task.tensura_guild.kill_1_supermassive_slime.title",
  "description": "task.tensura_guild.kill_1_supermassive_slime.description",
  "rank": "D",
  "target": "tensura:supermassive_slime",
  "amount": 1,
  "reward_item": "tensura:gold_coin",
  "reward_count": 1,
  "experience": 40,
  "time_limit_ticks": 36000,
  "spawn_target": true,
  "spawn_radius": 3000,
  "spawn_min_distance": 1000,
  "spawn_trigger_distance": 100,
  "refresh_chance": 0.2,
  "reward_per_member": true,
  "experience_per_member": true
}
```

群体例子：

```json
{
  "title": "task.tensura_guild.kill_unicorn_group_flower_forest_c.title",
  "description": "task.tensura_guild.kill_unicorn_group_flower_forest_c.description",
  "rank": "C",
  "target": "tensura:unicorn",
  "amount": 3,
  "reward_item": "tensura:gold_coin",
  "reward_count": 1,
  "experience": 25,
  "time_limit_ticks": 36000,
  "spawn_target": true,
  "spawn_radius": 3000,
  "spawn_min_distance": 0,
  "spawn_trigger_distance": 100,
  "spawn_count": 3,
  "spawn_max_count": 6,
  "spawn_biomes": [
    "minecraft:flower_forest"
  ],
  "refresh_chance": 0.85
}
```

群体刷新任务会在接取时随机生成本次实际击杀数量，范围是`spawn_count..spawn_max_count`。如果`spawn_count`或`spawn_max_count`大于1，`amount`仍然必须写，但实际需求数量会使用随机值。

`spawn_biomes`不为空时，系统会尝试在`spawn_radius`范围内寻找最近的允许生物群系。找不到合适生物群系时，任务不会显示或无法接取。

单体刷新任务会追踪具体实体UUID。如果目标被非任务授权玩家击杀，任务组会失败。群体刷新任务则按目标坐标附近的击杀计数。

### 6.小队任务

设定`party_only:true`可以强制任务必须小队接取。

```json
{
  "title": "task.tensura_guild.kill_1_orc_disaster_party.title",
  "description": "task.tensura_guild.kill_1_orc_disaster_party.description",
  "rank": "B",
  "target": "tensura:orc_disaster",
  "amount": 1,
  "reward_item": "tensura:gold_coin",
  "reward_count": 2,
  "experience": 30,
  "party_only": true,
  "reward_per_member": true,
  "experience_per_member": true,
  "spawn_target": true,
  "spawn_radius": 3000,
  "spawn_min_distance": 500,
  "spawn_trigger_distance": 100,
  "spawn_biomes": [
    "minecraft:desert",
    "minecraft:badlands",
    "minecraft:eroded_badlands",
    "minecraft:wooded_badlands",
    "tensura:desert_of_death"
  ]
}
```

注意：

- `party_only:true`表示必须至少2名在线成员，并且由队长接取。
- 即使`party_only:false`，玩家在小队中接取任务时也会按小队任务处理。
- `reward_per_member:false`时，物品奖励平分，余数给队长。
- `experience_per_member:false`时，冒险经验平分，余数给队长。

## 等级与刷新

`rank`决定任务显示给哪个冒险等级的玩家。玩家等级达到任务等级后才会看到该任务。

等级顺序：

```text
F -> E -> D -> C -> B -> A -> S
```

当前冒险经验门槛：

| rank | 需要总冒险经验 |
| --- | --- |
| F | `0`起 |
| E | `101`起 |
| D | `301`起 |
| C | `501`起 |
| B | `701`起 |
| A | `1001`起 |
| S | `2001`起 |

委托栏刷新时，每个等级池会随机抽取一定数量：

| rank | 每次刷新数量 |
| --- | --- |
| F | `4..9` |
| E | `3..8` |
| D | `3..8` |
| C | `3..7` |
| B | `2..5` |
| A | `2..5` |
| S | `1..3` |

`refresh_chance`会影响任务进入候选池的概率：

```json
{
  "refresh_chance": 0.35
}
```

常用建议：

- 普通任务：不写，默认`1.0`。
- 稀有任务：`0.35`或更低。
- 需要常出现的变体：`0.85`。
- 测试任务：先不写，方便刷新到。

## 限时

`time_limit_ticks`单位是tick：

```text
20tick = 1秒
1200tick = 1分钟
72000tick = 60分钟
28800tick = 1个委托日
288000tick = 10个委托日
```

例子：

```json
{
  "time_limit_ticks": 36000
}
```

建议：

- 明确想要限时，就写`time_limit_ticks`。
- 想要长时间制作任务，可用`288000`。
- 想要短时间追踪讨伐，可用`36000`。
- 不建议依赖默认值，尤其是提交物品类任务。

## 依赖mod任务

如果任务目标来自可选mod，写`required_mod`：

```json
{
  "title": "task.tensura_guild.craft_1_giant_spirit_pill_s.title",
  "description": "task.tensura_guild.craft_1_giant_spirit_pill_s.description",
  "rank": "S",
  "required_item": "mortal_cultivation:giant_spirit_pill",
  "required_mod": "mortal_cultivation",
  "amount": 1,
  "reward_item": "tensura:gold_coin",
  "reward_count": 15,
  "experience": 50,
  "time_limit_ticks": 288000
}
```

如果`mortal_cultivation`没加载，这个任务会在数据加载时被跳过，避免缺少物品或实体导致问题。

## 常见模板

### 收集任务模板

```json
{
  "title": "task.tensura_guild.<task_id>.title",
  "description": "task.tensura_guild.<task_id>.description",
  "rank": "F",
  "required_item": "namespace:item_id",
  "amount": 1,
  "reward_item": "tensura:bronze_coin",
  "reward_count": 6,
  "experience": 5
}
```

### 讨伐任务模板

```json
{
  "title": "task.tensura_guild.<task_id>.title",
  "description": "task.tensura_guild.<task_id>.description",
  "rank": "F",
  "target": "namespace:entity_id",
  "amount": 1,
  "reward_item": "tensura:bronze_coin",
  "reward_count": 6,
  "experience": 5
}
```

### 定位刷新讨伐模板

```json
{
  "title": "task.tensura_guild.<task_id>.title",
  "description": "task.tensura_guild.<task_id>.description",
  "rank": "C",
  "target": "namespace:entity_id",
  "amount": 1,
  "reward_item": "tensura:gold_coin",
  "reward_count": 1,
  "experience": 25,
  "time_limit_ticks": 36000,
  "spawn_target": true,
  "spawn_radius": 3000,
  "spawn_min_distance": 500,
  "spawn_trigger_distance": 100,
  "spawn_biomes": [
    "minecraft:plains"
  ],
  "refresh_chance": 0.85
}
```

### 小队Boss任务模板

```json
{
  "title": "task.tensura_guild.<task_id>.title",
  "description": "task.tensura_guild.<task_id>.description",
  "rank": "B",
  "target": "namespace:boss_entity",
  "amount": 1,
  "reward_item": "tensura:gold_coin",
  "reward_count": 2,
  "experience": 30,
  "party_only": true,
  "reward_per_member": true,
  "experience_per_member": true,
  "time_limit_ticks": 72000
}
```

## 命名建议

任务文件名和任务key建议保持一致：

```text
kill_5_slimes.json
task.tensura_guild.kill_5_slimes.title
task.tensura_guild.kill_5_slimes.description
```

常用前缀：

- `kill_`：讨伐任务。
- `collect_`：收集或提交物品任务。
- `craft_`：制作后提交物品任务。
- `party_`：强制小队任务。
- `find_`：寻找并提交稀有物品任务。

描述文本建议写清楚：

- 目标是什么。
- 数量是多少。
- 是否需要去指定坐标。
- 是否需要小队。
- 是否有时间限制。
- 是否需要返回公会提交。

## 测试流程

新增或修改任务后：

1. 确认JSON没有注释、尾逗号和拼写错误。
2. 确认`target`、`required_item`、`reward_item`等资源ID真实存在。
3. 确认`title`和`description`在`zh_cn.json`、`en_us.json`里有翻译。
4. 进游戏执行`/reload`重新加载数据。
5. 用命令手动加入任务池测试：

```mcfunction
/tensuraguild task add tensura_guild:<task_id>
```

6. 或刷新整个委托栏：

```mcfunction
/tensuraguild task refresh
```

7. 如果任务等级太高，可临时给自己冒险经验：

```mcfunction
/tensuraguild guild experience add @s 1000
```

8. 接取任务，检查任务纸、坐标、进度、提交、奖励和冒险经验是否正确。

如果任务没有加载，先看日志里有没有类似：

```text
Failed to parse guild task <id>: <error>
```

## 常见错误

- 忘记写`amount`、`reward_item`或`reward_count`，任务会解析失败。
- `reward_count`、`amount`写成0，任务会解析失败或被修正，不建议这样写。
- `target`实体ID写错，讨伐不会计数，定位刷新任务可能失败。
- `required_item`物品ID写错，玩家永远无法提交。
- `required_item_tag`没有对应标签文件，玩家无法提交匹配物品。
- `structure_tag`写了但没有结构标签文件，结构范围讨伐不会正常计数。
- `spawn_target:true`但`spawn_radius`或`spawn_trigger_distance`是0，定位刷新不会生效。
- `spawn_biomes`写得太窄，玩家附近找不到目标生物群系时任务不会显示或无法接取。
- 忘记语言文件，游戏里会显示`task.tensura_guild.xxx.title`这种key。

## 快速检查清单

提交新任务前确认：

- JSON文件在`data/<namespace>/guild_tasks/`下。
- 文件名和语言key里的`task_id`一致。
- `rank`符合任务难度。
- 任务类型只选一种主逻辑：`target`或`required_item`/`required_item_tag`。
- 数量、奖励、经验符合当前等级。
- 可选mod内容写了`required_mod`。
- 定位刷新任务写了`spawn_target`、`spawn_radius`、`spawn_trigger_distance`。
- 小队任务确认了`party_only`、`reward_per_member`、`experience_per_member`。
- `zh_cn.json`和`en_us.json`都补了标题和描述。
- 进游戏`/reload`后能被`/tensuraguild task add`或`/tensuraguild task refresh`测试到。
