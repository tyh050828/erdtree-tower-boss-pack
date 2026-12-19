# 27 Boss 扩展合集（ERTE + TheAgeOfNight · v146 完整原生版 · 已兼容 v146）

<p align="center">
  <img src="icon.png" alt="27 Boss 扩展合集图标 / 27 Boss Expansion Pack Emblem" width="320">
</p>

> **重要提示：创意工坊暂时玩不了本扩展，请在本页下载完整版补丁！**  
> 全部 27 组新增 Boss 包含超过 `1.2 GB` 的模型（`chr`）、动作、地图事件、特效与音效（`ERSoundBankLoader`）资源，且需要替换主程序 `erdtree_tower_preview_v146.dll` 并写入 `scene-assets/`。由于启动器创意工坊出于安全与体积限制**仅允许往 `plugins/` 目录写入 256 MB 以内的轻量插件**，无法在工坊直装，请直接下载下方完整原生补丁包一键安装。

> **适配版本**：黄金树爬塔 `2.6.1 正式版`（`v146` / 加载 `erdtree_tower_preview_v146.dll`）｜艾尔登法环本体 `2.6.x / 2.7.0 / 2.7.1 / 2.7.2.0` + 黄金树幽影（SOTE）DLC。  
> **职业基底**：纯原版 7 职业（保留原生死瞳 DeadEye），不捆绑额外职业，可自由搭配工坊里的「赌徒」「调香师」「弱点侦测 & DPS」「只狼弹刀」等轻量插件使用！

基于 tamikip 的黄金树爬塔（Erdtree Tower）：https://github.com/tamikip/erdtree-tower

---

## 下载完整原生补丁包

👉 [**点击下载 `ErdtreeTower-2.6.1-v146-BossPack-27Bosses.zip`**](https://github.com/tyh050828/erdtree-tower-boss-pack/releases/download/full-patch-2.6.1-v146/ErdtreeTower-2.6.1-v146-BossPack-27Bosses.zip)

> 还在用 v145 的点这里下载旧版：[ErdtreeTower-2.6.0-v145-BossPack-27Bosses.zip](https://github.com/tyh050828/erdtree-tower-boss-pack/releases/download/full-patch-2.6.0-v145/ErdtreeTower-2.6.0-v145-BossPack-27Bosses.zip)

---

## 一键安装与卸载教程

1. **完全关闭《艾尔登法环》与爬塔启动器**，解压 `ErdtreeTower-2.6.1-v146-BossPack-27Bosses.zip`。
2. 打开解压后的 `boss-pack-2.6.1-v146-patch` 文件夹（推荐整个放到你的爬塔 `2.6.1 正式版` 模组目录下），双击运行 **`一键安装.cmd`**：
   - 脚本会自动定位含 `erdtree_tower_preview_v146.dll` 的目录（如未自动定位，按提示拖入模组根目录路径即可）；
   - 自动将所有将被覆盖的原版文件备份到 `backup-boss-pack-orig/`，并记录新增文件清单；
   - 自动部署 `erdtree_tower_preview_v146.dll`、`scene-assets/` 增量资源、`ERSoundBankLoader/`，并自动保留你原有的 `plugins/natives.toml` 配置，仅追加启用 `er_sound_bank_loader`。
3. **卸载还原**：关闭游戏后双击 **`一键卸载.cmd`**，即可自动删去新增 Boss 资源、从备份还原原版文件，并仅移除本补丁写入的音效加载器条目。
4. **注意事项**：
   - 联机游玩时，**房主与全部队友都必须安装同一份完整补丁**（27 组 Boss 均已接入完整联机实体槽位同步）。
   - 使用完整原生版期间，**请勿在启动器中点击「更新」**，否则修改后的主程序 DLL 会被官方版本覆盖。

---

## 收录 Boss 清单（共 27 组）

### `[ERTE]` 黑暗之魂经典 Boss（13 只 · 来自 ERTE）

| 幕数 | 模型 | Boss 名称 | 调试菜单标签 |
|---|---|---|---|
| 第 1 幕 | `c7710` | 百足恶魔 | `[ERTE] 百足恶魔` |
| 第 1 幕 | `c9370` | 咒蚀大树 | `[ERTE] 咒蚀大树` |
| 第 1 幕 | `c8640` | 冷冽谷的外征骑士 | `[ERTE] 冷冽谷的外征骑士` |
| 第 1 幕 | `c8660` | 幽邃诅咒蜘蛛 | `[ERTE] 幽邃诅咒蜘蛛` |
| 第 1 幕 | `c8700` | 结晶大蜥蜴 | `[ERTE] 结晶大蜥蜴` |
| 第 1 幕 | `c8650` | 冷冽谷的玻尔多 | `[ERTE] 冷冽谷的玻尔多` |
| 第 1 幕 | `c8500` | 深渊监视者 | `[ERTE] 深渊监视者` |
| 第 2 幕 | `c8690` | 老恶魔王 | `[ERTE] 老恶魔王` |
| 第 2 幕 | `c8600` | 巨人尤姆 | `[ERTE] 巨人尤姆` |
| 第 2 幕 | `c8580` | 猎龙铠甲 | `[ERTE] 猎龙铠甲` |
| 第 2 幕 | `c9780` | 妖王欧斯罗艾斯 | `[ERTE] 妖王欧斯罗艾斯` |
| 第 2 幕 | `c9350` | 英雄古达 | `[ERTE] 英雄古达` |
| 第 3 幕 | `c8670` | 奴隶骑士盖尔（初战） | `[ERTE] 奴隶骑士盖尔（初战）` |

### `[TheAgeOfNight]` 黑夜君临 Boss（14 组 · 来自 The Age of Night）

| 幕数 | 模型 | Boss 名称 | 调试菜单标签 |
|---|---|---|---|
| 第 1 幕 | `c7800` | 公爵的亲爱弗雷亚 | `[TheAgeOfNight] 公爵的亲爱弗雷亚` |
| 第 1 幕 | `c7700` | 贪食魔龙 | `[TheAgeOfNight] 贪食魔龙` |
| 第 1 幕 | `c7820` | 熔铁恶魔 | `[TheAgeOfNight] 熔铁恶魔` |
| 第 1 幕 | `c7920` | 冷冽谷的舞娘 | `[TheAgeOfNight] 冷冽谷的舞娘` |
| 第 1 幕 | `c7720` | 骑士亚尔特留斯 | `[TheAgeOfNight] 骑士亚尔特留斯` |
| 第 2 幕 | `c7930` | 双恶魔（负伤恶魔＋洞底恶魔）×2 | `[TheAgeOfNight] 双恶魔（负伤恶魔＋洞底恶魔）` |
| 第 2 幕 | `c7910` | 风暴之王 | `[TheAgeOfNight] 风暴之王` |
| 第 2 幕 | `c7500` | “黑夜野兽”格拉狄乌斯 | `[TheAgeOfNight] “黑夜野兽”格拉狄乌斯` |
| 第 3 幕 | `c7900` | 无名王者 | `[TheAgeOfNight] 无名王者` |
| 第 3 幕 | `c7510` | “黑夜之爵”艾德雷 | `[TheAgeOfNight] “黑夜之爵”艾德雷` |
| 第 3 幕 | `c7600` | “黑夜光骑士”弗格尔 | `[TheAgeOfNight] “黑夜光骑士”弗格尔` |
| 第 3 幕 | `c7610` | “废弃物之王”史柴格斯 | `[TheAgeOfNight] “废弃物之王”史柴格斯` |
| 第 3 幕 | `c4900` | “黑夜雾霾”卡莉果 | `[TheAgeOfNight] “黑夜雾霾”卡莉果` |
| 第 3 幕 | `c7580` | “黑夜王”布德奇冥 | `[TheAgeOfNight] “黑夜王”布德奇冥` |

---

## 致谢与许可

- 黄金树爬塔（Erdtree Tower）：https://github.com/tamikip/erdtree-tower（GPL-3.0-or-later）
- 收录 Boss 资产分别源自 **ERTE (Elden Ring Total Experience)** 与 **The Age of Night**，音效注入依赖 **ERSoundBankLoader**。
