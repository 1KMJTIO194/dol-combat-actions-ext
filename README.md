# DoL 战斗动作扩展 CombatActionsExt

《Degrees of Lewdity》**ModLoader 模组**：在战斗动作列表里增加性行为动作与脱衣动作。
**不修改任何游戏文件**，全部通过 ModLoader 的段落替换（TweeReplacer）与脚本注入实现。

> 当前版本：**v0.9.7** · 适配 **DoL 0.5.12.13**（0.5.11.9 的补丁锚点同样兼容）
> 语言：中文 · 许可：MIT（代码）
> ⚠️ **NSFW**：本模组包含成人向文本内容，仅限成年玩家使用。

## 功能

| 动作 | 部位 | 出现条件 |
|---|---|---|
| 咬 | 敌人（人类/野兽） | 嘴自由且没被捂住/塞住 |
| 脱掉上衣 / 脱掉下衣 | 对方衣物 | 同原版 Undress：`chest/penis/vagina is "clothed"` |
| 揉捏胸部 | 对方胸部 | 上身裸露 |
| 手指插入小穴 → 继续指奸（小穴）→ 拳交（小穴）→ 继续拳交（小穴） | 对方小穴 | `vagina is 0`（小穴已露且空着） |
| 手指插入肛门 → 继续指奸（肛门）→ 拳交（肛门）→ 继续拳交（肛门） | 对方肛门 | 下衣已脱；入口未被别的东西占用 |
| 脚揉胸部 → 继续揉胸 | 对方胸部 | 赤脚（`$worn.feet.type` 含 `naked`）+ 上身裸露 |
| 脚趾插入 → 继续踩弄 | 对方肛门 | 赤脚 + 下衣已脱；入口未占用 |
| 继续缠着 / 结束战斗 | — | 敌人被逼到高潮后出现（手臂被抓住/绑住时也能选） |

## 行为细节

- **动作名与文案写明部位**：左右手 / 两根手指 / 整只手 / 拳头 + 小穴 / 肛门，不用「体内」「那里」等模糊说法
- **每回合状态行**：如「现在：左手的拳头插在对方小穴里；右手的两根手指插在对方肛门里。」
- **插入状态**：入口占用判定、手指阶段被夹出、换动作自动退出、战斗结束清空，全部按原版语义
- **拳交不可被对方挤出**（v0.9.6 起）：判定失败只是这一下没抽动，拳头仍牢牢卡住；
  只有玩家自己换动作 / 结束战斗才会退出（换动作有明确抽出提示）
- **敌人高潮选择**（v0.9.7 起）：不再要求「本场用过 mod 动作」，手臂被占住（`grappled`/`bound`）时也会显示；
  选「继续缠着」继续战斗，选「结束战斗」直接结束
- 脱衣使用原版 `npcUndressText` / `npcRevealText` / `npcGenitalReaction` / `namedNpcReaction` 与衣物耐久判定
- 动作分类：咬=反抗(def)、脱衣=brat、性行为=sub（写入原版 `combatActionColours`）
- 自检探针：控制台执行 `CombatActionsExtProbe()` 检查加载与 7 条补丁

## 安装

1. ModLoader → 添加 zip → 选 `CombatActionsExt_v0.9.7.zip`
2. 刷新页面
3. 前置：ModLoader + TweeReplacer

## 构建

```powershell
powershell -ExecutionPolicy Bypass -File .\build-actions.ps1
# 指定游戏目录：
powershell -ExecutionPolicy Bypass -File .\build-actions.ps1 -GameDirOverride '<游戏目录>' -OutDir '<输出目录>'
```

## 目录

```
CombatActionsExt/
  boot.json
  twee/CombatActionsExt.tw
  dist/js/probe.js           加载/补丁自检探针
  dist/js/actionColours.js   动作分类着色
build-actions.ps1            构建脚本（7 条 TweeReplacer 补丁）
```

## 声明

- 非官方模组，《Degrees of Lewdity》版权归 **Vrelnir** 所有，请支持正版
- 本 mod 只含自写代码与文本，不含任何游戏资源；免费发布、禁止商用