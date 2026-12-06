# JEI Structures

JEI Structures lets you inspect every structure's **generation biomes & dimensions**, **mobs & bosses (with drops)**, **special blocks**, **stored container items**, and **block loot tables** (with relative weights, probabilities, roll counts, enchanted books, potions, and item components/NBT) directly inside **JEI** — with optional **EMI** support on 1.20.1 / 1.21.1.

## Quick Start

### 1. Capture All Structures (Recommended)

Run in a separate test world with cheats enabled (enter twice to confirm the safety prompt):

```mcfunction
/jei_structures capture
```

(Equivalent to `/jei_structures capture all`)

`/jei_structures capture` reuses a small simulated arena per dimension to place structures, scan containers / spawners / vaults, and run local wake probing to detect delayed or proximity-triggered bosses. In a Minecraft 1.20.1 Forge environment, capturing 500 structures takes only about 4 minutes. When finished or stopped, it **automatically merges all batches and exports** the compressed index to:

```text
config/jei_structures/structure_index.cache
```

And **hot-syncs directly into JEI without restarting the client** (if EMI does not immediately refresh, rejoin the world or restart).

Available subcommands:

```mcfunction
/jei_structures capture mod <modid>
/jei_structures capture structure <structure_id>
/jei_structures capture dimension <dimension_id>
/jei_structures capture remaining
/jei_structures capture status
/jei_structures capture stop
```

### 2. Manual / Datapack Refresh (`/jei_structures export`)

After modifying datapacks (loot tables, blacklists, special blocks, special entity/block info) or editing `config/jei_structures/exports/`, rebuild `config/jei_structures/structure_index.cache` live without re-capturing:

```mcfunction
/jei_structures export
```

- `/jei_structures export` always re-resolves loot tables live from the active server datapacks first (falling back to captured `exports/` snapshots only when a table is not present as a datapack resource).
- **Safeguard**: If no structure data has been captured yet, `/jei_structures export` automatically switches to `/jei_structures capture all` (`redirectExportToCaptureWhenUncaptured`, enabled by default).
- **Login Reminder**: Players entering an uncaptured modpack receive a clickable chat reminder (`hintUncapturedOnLogin`, enabled by default, no OP required).

### 3. Distributing with a Modpack

- **Normal players**: No manual file moving needed.
- **Modpack authors**: Simply include `config/jei_structures/structure_index.cache` in your modpack so players get the complete index immediately on launch.

## Datapack Extensions

### 1. Custom `exports/` Batch Files

Capture writes raw per-batch records directly into:

```text
config/jei_structures/exports/<run_id>/structure_to_mobs/
config/jei_structures/exports/<run_id>/structure_loot_bindings/
```

You can also place custom JSON files directly under `config/jei_structures/exports/structure_to_mobs/` or `config/jei_structures/exports/structure_loot_bindings/` and run `/jei_structures export`. Unrelated files such as `failed_structures.json` are ignored automatically.

### 2. Special Display Blocks

Add blocks to the special display block tag so they appear in the "Special Blocks" section:

- 1.20.1: `data/jei_structures/tags/blocks/special_display_blocks.json`
- 1.21.1+: `data/jei_structures/tags/block/special_display_blocks.json`

```json
{
  "replace": false,
  "values": [
    "minecraft:spawner",
    "minecraft:chest"
  ]
}
```

### 3. Special Entity Info

Path: `data/<namespace>/structure_special_entities/<file_name>.json` (supports a single object or an array of objects):

```json
[
  {
    "entity_id": "minecraft:warden",
    "translation_key": "jei_structures.special.minecraft.warden"
  }
]
```

### 4. Special Block Info

Path: `data/<namespace>/structure_special_blocks/<file_name>.json` (supports a single object or an array of objects):

```json
{
  "block_id": "minecraft:spawner",
  "translation_key": "jei_structures.special.minecraft.spawner"
}
```

### 5. Blacklists

Path: `data/<namespace>/structure_blacklists/<file_name>.json` (supports a single object or an array of objects; applied during `/jei_structures export`):

| Field | Description |
| --- | --- |
| `structure_id` | Applies to one structure |
| `structure_ids` | Applies to multiple structures |
| `all_structures` | Applies to all structures when `true` |
| `loot_tables` | Excludes specific loot tables and items originating from them |
| `blocks` | Excludes blocks from the Special Blocks section |
| `containers` | Excludes container records, stored items, and loot tables bound to those blocks |
| `entities` | Excludes structure mobs, spawner mobs, and their drops |

```json
{
  "structure_id": "minecraft:ancient_city",
  "loot_tables": ["minecraft:chests/ancient_city"],
  "containers": ["minecraft:chest"],
  "blocks": ["minecraft:reinforced_deepslate"],
  "entities": ["minecraft:warden"]
}
```

## Notes

- Run `/jei_structures capture` in a separate test world with cheats enabled rather than an important survival save.
- Player position, game mode, invulnerability, and Peaceful difficulty are automatically restored when capture finishes or stops.
- Re-capture is only needed when mods or structure generation configs change; datapack edits only need `/jei_structures export`.

---

# JEI Structures（JEI 结构索引）

JEI Structures 可直接在 **JEI** 中查询每个结构的**生成群系与维度**、**结构生物与 Boss（含掉落物）**、**特殊方块**、**容器内存储物品**及**方块战利品表**（完整展示相对权重、随机概率、抽取次数、附魔书、药水与组件/NBT 数据）；1.20.1 与 1.21.1 同时支持可选 **EMI** 兼容。

## 快速上手

### 1. 一键模拟采集（推荐）

在单独新建的开启作弊测试存档中执行（首次会弹出安全确认提示，再次输入即可开始）：

```mcfunction
/jei_structures capture
```

（等价于 `/jei_structures capture all`）

`/jei_structures capture` 会在每个维度复用小型模拟试验场完成结构放置、容器 / 刷怪笼 / 宝库扫描与局部唤醒探测（支持延迟或靠近触发的 Boss）；在 Minecraft 1.20.1 Forge 环境下，采集 500 个结构信息仅需约 4 分钟。完成或停止后会**自动合并所有批次并导出**最终压缩缓存：

```text
config/jei_structures/structure_index.cache
```

并且**无需重启客户端即可实时热同步至 JEI**（若 EMI 未即时刷新，重进存档或重启客户端即可）。

可用子命令：

```mcfunction
/jei_structures capture mod <模组ID>
/jei_structures capture structure <结构ID>
/jei_structures capture dimension <维度ID>
/jei_structures capture remaining
/jei_structures capture status
/jei_structures capture stop
```

### 2. 数据包刷新与手动导出（`/jei_structures export`）

修改数据包（战利品表、黑名单、特殊方块、特殊说明）或编辑 `config/jei_structures/exports/` 后，无需重新采集，直接实时重新生成缓存：

```mcfunction
/jei_structures export
```

- `/jei_structures export` 会优先根据当前服务端数据包实时重解析战利品表（仅当动态表不存在对应数据包资源时才回退旧采集快照）。
- **防呆开关**：若当前尚未采集结构信息，执行 `/jei_structures export` 默认自动切换为 `/jei_structures capture all`（可在配置 `redirectExportToCaptureWhenUncaptured` 中关闭）。
- **未采集提醒**：玩家进入尚未采集过信息的整合包时，会收到带可点击指令的聊天提醒（`hintUncapturedOnLogin`，默认开启、不限权限）。

### 3. 整合包分发

- **普通玩家**：无需复制或移动任何文件。
- **整合包作者**：只需随包附带 `config/jei_structures/structure_index.cache` 这一个文件，玩家即可开箱即用。

## 数据包扩展

### 1. 自定义 `exports/` 导入目录

模拟采集会直接把原始批次写入：

```text
config/jei_structures/exports/<run_id>/structure_to_mobs/
config/jei_structures/exports/<run_id>/structure_loot_bindings/
```

也支持直接将 JSON 放在 `config/jei_structures/exports/structure_to_mobs/` 或 `config/jei_structures/exports/structure_loot_bindings/` 下并运行 `/jei_structures export`；`failed_structures.json` 等无关文件会被自动忽略。

### 2. 特殊方块优先显示

将需要展示在“特殊方块”区域的方块加入以下标签：

- 1.20.1：`data/jei_structures/tags/blocks/special_display_blocks.json`
- 1.21.1+：`data/jei_structures/tags/block/special_display_blocks.json`

```json
{
  "replace": false,
  "values": [
    "minecraft:spawner",
    "minecraft:chest"
  ]
}
```

### 3. 特殊生物说明

路径：`data/<namespace>/structure_special_entities/<file_name>.json`（支持单个对象或对象数组）：

```json
[
  {
    "entity_id": "minecraft:warden",
    "translation_key": "jei_structures.special.minecraft.warden"
  }
]
```

### 4. 特殊方块说明

路径：`data/<namespace>/structure_special_blocks/<file_name>.json`（支持单个对象或对象数组）：

```json
{
  "block_id": "minecraft:spawner",
  "translation_key": "jei_structures.special.minecraft.spawner"
}
```

### 5. 黑名单

路径：`data/<namespace>/structure_blacklists/<file_name>.json`（支持单个对象或对象数组，在 `/jei_structures export` 时生效）：

| 字段 | 说明 |
| --- | --- |
| `structure_id` | 只影响一个结构 |
| `structure_ids` | 影响多个结构 |
| `all_structures` | 为 `true` 时影响所有结构 |
| `loot_tables` | 排除指定战利品表及该表带来的物品 |
| `blocks` | 排除“特殊方块”展示 |
| `containers` | 排除指定方块对应的容器记录、容器存储物与容器战利品表 |
| `entities` | 排除指定结构生物、刷怪笼生物和对应生物掉落物 |

```json
{
  "structure_id": "minecraft:ancient_city",
  "loot_tables": ["minecraft:chests/ancient_city"],
  "containers": ["minecraft:chest"],
  "blocks": ["minecraft:reinforced_deepslate"],
  "entities": ["minecraft:warden"]
}
```

## 注意事项

- 建议在单独新建的开启作弊测试存档中执行 `/jei_structures capture`，不建议在重要游玩存档中直接运行。
- 采集完成或停止后会自动恢复玩家原坐标、原游戏模式、无敌状态与和平难度。
- 仅在增删模组或改动结构生成配置后才需重新采集；修改数据包战利品表或特殊说明后直接执行 `/jei_structures export` 即可生效。
