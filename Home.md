# JEI Structures

JEI Structures 用于在 JEI 中查看结构包含的方块、生物、战利品表、容器物品和特殊信息。

JEI Structures lets you view blocks, mobs, loot tables, container items, and special information contained in structures directly in JEI.

## 快速结论 / Quick Summary

`/jei_structures export` 适合普通玩家和整合包使用者。它会根据当前配置和数据包里的绑定信息生成 JEI 实际读取的索引文件，但无法完整识别硬编码生成的生物、战利品等内容。

`/jei_structures export` is suitable for normal players and modpack users. It generates the JEI index file from the current configs and data pack bindings, but it cannot fully detect hardcoded mobs or loot.

`/jei_structures debug_capture_quick` 适合整合包作者和开发者。它会实际定位结构、逐个传送采集信息，因此几乎可以搜集所有生物和战利品信息，但耗时较长。之所以要这样做，是因为我的世界原版和很多模组里有太多硬编码生成的生物、随机生成方块调用的战利品表，其中大部分还是 BOSS 这类重要生物，单靠静态导出很难完整识别。

`/jei_structures debug_capture_quick` is for modpack authors and developers. It actually locates structures and collects information one by one, so it can capture almost all mobs and loot information, but it takes a long time. This is necessary because vanilla Minecraft and many mods contain too many hardcoded mobs and loot tables called by randomly generated blocks, and many of them are important boss mobs that cannot be fully detected by static export alone.

## 推荐流程 / Recommended Workflow

### 1. 普通使用 / Normal Use

直接执行：

Run:

```mcfunction
/jei_structures export
```

生成的文件为：

Generated file:

```text
config/jei_structures/structure_index.json
```

这个文件就是 JEI 实际读取的结构索引。普通玩家通常只需要它。

This file is the actual structure index read by JEI. Normal players usually only need this file.

### 2. 完整收集 / Full Collection

先执行收集：

Run the collector first:

```mcfunction
/jei_structures debug_capture_quick all
```

可用子命令：

Available subcommands:

```mcfunction
/jei_structures debug_capture_quick mod cataclysm
/jei_structures debug_capture_quick structure minecraft:village_plains
/jei_structures debug_capture_quick dimension minecraft:overworld
/jei_structures debug_capture_quick remaining
/jei_structures debug_capture_quick status
/jei_structures debug_capture_quick stop
```

收集完成后，再执行：

After collection finishes, run:

```mcfunction
/jei_structures export
```

这样会生成更完整的 `structure_index.json`。

This will generate a more complete `structure_index.json`.

## 收集结果位置 / Collection Output

`debug_capture_quick` 的原始结果保存在：

The raw output of `debug_capture_quick` is saved in:

```text
config/jei_structures/reports/
```

这里面的内容只是原始收集结果，不会直接参与最终导出。

These files are only raw collection results and are not used directly in the final export.

如果要让收集结果生效，需要把对应批次复制到数据包中：

If you want the collection results to take effect, copy the corresponding batch into a data pack:

```text
data/<namespace>/reports/<run_id>/structure_to_mobs/
data/<namespace>/reports/<run_id>/structure_loot_bindings/
```

`<namespace>` 可以换成你自己的数据包命名空间，`<run_id>` 可以保留 quick 自动生成的名字，也可以改成任意合法文件夹名，例如 `cataclysm_capture`。

`<namespace>` can be your own data pack namespace, and `<run_id>` can keep the quick-generated name or be renamed to any valid folder name, such as `cataclysm_capture`.

## 特殊信息 / Special Information

### 特殊方块 / Special Blocks

如果想让某些方块优先显示为“特殊方块”，把它们加入：

To make some blocks appear first as special blocks, add them to:

```text
data/jei_structures/tags/blocks/special_display_blocks.json
```

示例 / Example:

```json
{
  "replace": false,
  "values": [
    "minecraft:spawner",
    "minecraft:chest"
  ]
}
```

### 特殊生物介绍 / Special Entity Info

路径 / Path:

```text
data/<namespace>/structure_special_entities/<file_name>.json
```

示例 / Example:

```json
{
  "entity_id": "minecraft:warden",
  "translation_key": "jei_structures.special.minecraft.warden"
}
```

### 特殊方块介绍 / Special Block Info

路径 / Path:

```text
data/<namespace>/structure_special_blocks/<file_name>.json
```

示例 / Example:

```json
{
  "block_id": "minecraft:spawner",
  "translation_key": "jei_structures.special.minecraft.spawner"
}
```

这两类特殊介绍文件都支持单个对象或对象数组。

Both kinds of special info files support either a single object or an array of objects.

## 注意事项 / Notes

`debug_capture_quick` 可能会花费很长时间，具体取决于结构数量、维度数量、世界生成速度和电脑性能。

`debug_capture_quick` may take a long time depending on the number of structures, dimensions, world generation speed, and hardware performance.

建议在测试世界或备份世界中执行，不建议在重要存档中直接运行。

It is recommended to run it in a test world or backup world, not directly in an important save.

收集过程中玩家会被传送，区块会被加载，游戏可能出现明显卡顿。

During collection, the player will be teleported, chunks will be loaded, and the game may lag noticeably.

信息收集通常只需要执行一次。只有在模组列表、结构生成、数据包、配置或战利品表发生变化后，才需要重新收集并重新导出。

Information collection usually only needs to be done once. Re-collect and re-export only after the mod list, structure generation, data packs, configs, or loot tables change.
