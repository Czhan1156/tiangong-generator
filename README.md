# 天宫生成器

「天宫生成器」是一项 Codex Skill，用于为中式神话天宫、浮空宫阙和神兽奇观编写生图提示词。它从七组样本中提炼出玄幻设定、超常尺度、景物细节和光色的写法。需要表现人物时，也会按镜头距离安排神态、视线和面部受光。

## 云渊听钟台

![云渊听钟台。青铜巨钟悬在浮崖宫殿之间，钟下云海泛开，右侧仙人凭栏望向巨钟。](showcase/cloud-abyss-bell-terrace.png)

青铜巨钟悬在两座浮崖之间。钟声推开云海，露出崖底的悬根与飞瀑。钟口下方的重檐门楼衬出巨钟的尺度，晨光照亮钟身纹饰与凭栏仙人的侧脸。

<details>
<summary>查看实际使用的英文提示词</summary>

```text
Create a 16:9, full-bleed cinematic landscape of the Cloud Abyss Bell Terrace, a Chinese celestial palace at sunrise. From a carved stone veranda, look across the gap at a colossal bronze bell suspended in the open central bay of a multi-tiered hall spanning two floating cliffs. The bell is the clear visual center. A tiny three-roof gatehouse below its rim shows the scale. Beneath the open bell mouth, the strike parts the cloud sea into two immense concentric troughs, revealing the undersides of the cliffs, hanging roots, and waterfalls falling through the openings. Jade-glazed eaves and dark timber dougong brackets frame the bell. Morning light catches raised thunder-scroll patterns, traces of blue-green patina, and the tiled roof ridges. At the far right foreground, a single adult immortal in ink-blue Hanfu watches the bell in three-quarter profile, with a small catchlight in her eye and a softly tensed brow. Keep her small in the frame. Let gold sunlight spill across the middle ground while the cloud troughs remain cool silver-blue. Photorealistic bronze, glazed ceramic, wet stone, natural skin texture, and layered aerial perspective. No text, border, or watermark.
```

</details>

## 在 Codex 中使用

1. 下载或克隆本仓库。
2. 把 `skills/tiangong-generator` 文件夹完整复制到 Codex 的个人技能目录 `~/.agents/skills/`。
3. 在 Codex 对话中输入 `$tiangong-generator`，再描述想要的画面。

```text
$tiangong-generator 写一条云海茶寮的生图提示词，清晨薄雾，横幅，以建筑为主。
```

默认输出英文提示词。你也可以指定语言、画幅、风格、人物数量，或者要求为同一座天宫连续设计多个镜头。

## 可以怎么用

- **从零写场景**。给一个地点和氛围，例如「雨后薄暮的天空藏书阁」。
- **同框表现巨构和人物**。例如月色云海楼阁为主景，一名仙人立在近处侧望水幕，让月光照到眉眼。
- **让神兽占据画面中心**。例如镜头拉远拍完整巨龟，五名小小的仙人各骑一只白鹤从旁经过。
- **保留场景，改变画风**。例如将临云长廊改成无人、冷月光下的 9:16 水墨竖图。
- **组织同一世界的系列图**。让瀑布大厅和天空藏书阁沿用青玉色屋瓦、深色木梁和薄暮光线，各自采用适合场景的机位。

## 写法来自哪里

七组样本涵盖悬空花园、云宫瀑布大厅、天空藏书阁、湖心庭院、云端匠作坊、天塔棋台和临云长廊。每条提示词都可以从一个看得见的关系展开，例如一枚柱上云纹与人物等高，或者水流越过露台边缘，落入建筑下方的云海。这样的细节同时交代了建筑尺度和悬空位置。

- [技能规则](skills/tiangong-generator/SKILL.md)
- [七组样本拆解](skills/tiangong-generator/references/seven-scene-analysis.md)
- [成品提示词示例](skills/tiangong-generator/references/examples.md)
