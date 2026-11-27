# Darian-NPC 简体中文汉化优化说明

本次在现有简体中文翻译基础上就地审校，未改动英文原文、剧情结构或 WeiDU 安装逻辑，未提交、未推送。

## 修改概况

- 核对英中 TRA：10 对，共 2,361 个条目。
- 优化既有中文条目：129 个。
- 统一名词：151 处。
- 修正明确误译或不自然表达：8 处。
- 修复 action 147 签名：2 处。
- 实际修改：7 份中文 TRA，以及 `darian/lib/ids.tph`。

## 主要名词统一

依据本地《BG MODS名词更新记录汇总.xlsx》逐条结合英文语境审校，例如：

- `Seldarine`：希达林；`Corellon`：柯瑞隆；`Rillifane`：瑞里芬。
- `Hanali Celanil`：哈娜莉·瑟拉妮尔；`Labelas Enoreth`：拉贝拉斯·恩诺瑞思。
- `Fenmarel Mestarine`：费马罗·莫斯德林；`Arvoreen`：阿尔孚琳。
- `Amelyssan`：阿美丽珊；`Irenicus`：艾瑞尼卡斯；`Sarevok`：沙洛佛克。
- `Anomen`：阿诺门；`Keldorn`：凯东；`Yoshimo`：善最；`Korgan`：寇根。
- `Suldanessellar`：索丹尼斯拉；`Saradush`：萨拉都什；`Tethyr`：泰斯尔。
- `Baldur's Gate`：博德之门；`Arvandor`：阿梵多；`Pocket Plane`：袖珍位面。
- `Cowled Wizards`：蒙面法师；`Red Wizard(s)`：红袍巫师。
- `Waukeen's Promenade`：渥金商场；`SoA`：安姆阴影；`Ao`：艾欧。

普通词义和特殊语境未机械套用名词表，例如 `Will`、`Blood`、`Turn`、`Thief`、`Stalker`、`wyrm` 及精灵语称谓 `melamin`。

## 语境修订

包括：

- 将“人形难民”修正为“人类难民家庭”。
- 补出 `human child` 中遗漏的“人类”。
- 将职业语境的 `bard` 统一为“吟游诗人”。
- 调整“贼中无荣誉”“死者会得到复仇”等生硬表达。
- 顺写涉及艾瑞尼卡斯、博德之门的相关句子。

## 玩家占位符

`bt1dar.tra @46`、`bt1dar25.tra @113/@115` 的英文 `<PRO_HIMHER>` 在中文中均已按最新规则使用 `<PRO_HESHE>`，本次保持不变。中文没有 `<PRO_HIMHER>` 或 `<POR_HIMHER>` 残留。

## action 147

`darian/lib/ids.tph` 两处声明已由：

```text
147 RemoveSpellRES(S:Spell*)
```

改为：

```text
147 RemoveSpellRES(S:RES*)
```

用于识别旧签名的 `UNLESS ~147 RemoveSpellRES(S:Spell\*)~` 检测保持不变。

## 验证

- 2,361 对英中条目 ID、出现次数及换行全部一致。
- 占位符归一化检查通过，玩家宾格优先使用 `<PRO_HESHE>`。
- 全部 TRA 保持 UTF-8 编码。
- 无整段未翻译、低中文比例或明显英文残留候选。
- D/J、BAF 和 TP2 未发现需要补译的直接玩家可见英文。
- 写回文件、修改条目数及名词替换数均与预演报告一致。
- 本地名词工作簿只读且哈希未变。
- `git diff --check` 通过。
