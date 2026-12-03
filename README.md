# 天宫生成器

「天宫生成器」是一项 Codex Skill，用于为中式神话天宫、浮空宫阙和神兽奇观编写生图提示词。它从七组样本中提炼出玄幻设定、超常尺度、景物细节和光色的写法。需要表现人物时，也会按镜头距离安排神态、视线和面部受光。

## 场景展示

### 云极天都

![云极天都。城门、广场与主殿沿浮岛中轴抬升，左侧桃林与右侧青晶水庭各有石桥接入，一道瀑布从主殿后的云海逆流而上。](showcase/city-at-the-cloud-zenith-fantasy.png)

长桥将城门、中央广场和最高处的主殿连成一条中轴。左侧桃林的珍珠色水池沿山势逐层下落，右侧青晶水庭泛着冷光。主殿后方，瀑布从云底逆流而上，汇入高处的悬空岩拱。

<details>
<summary>查看实际使用的英文提示词</summary>

参考图为[云极天都构图稿](showcase/city-at-the-cloud-zenith.png)。

```text
Create a richly varied 16:9 cinematic fantasy panorama of the City at the Cloud Zenith. Use the reference for the legible city plan and immense scale. Pull back to a distant, slightly oblique aerial view with sky and cloud around the islands. The continuous main route is visible from a vermilion five-bay gate across a long ivory causeway, through the open central court, and up to the jade-roofed summit palace. Keep the court and all bridge landings readable. Give the two side islands distinct landscapes. The left island is an uneven mountain garden of pale pink peach trees, winding gold-roofed pavilions, and terraced pearl-colored pools fed by ordinary falling water. The right island is an indigo and jade water garden, with turquoise bamboo, dark rock needles, and translucent blue crystal ribs rising from a deep pool. Connect each garden to the court by one anchored stone bridge. Beyond the palace, a broad inverted waterfall visibly rises from the cloud abyss in curling blue-white water, spills into a hanging rock arch, and breaks into silver droplets high above the roofline. Far islands recede into violet mist under a faint iridescent aurora. Let pale coral dawn gild the main roofs and left gardens while cool light illuminates the right island and ascending water. Tiny processions and cranes show the immense scale. Photorealistic wet stone, jade glaze, carved timber and water, with luminous effects concentrated on the supernatural features. Full-bleed, no overlay text, borders or watermark.
```

</details>

### 云渊听钟台全景版

![云渊听钟台全景。晨光照亮跨越浮崖的石桥和青瓦宫殿，左侧钟亭藏在檐影下。](showcase/cloud-abyss-bell-terrace-panorama.png)

晨光沿跨崖石桥铺向主殿。崖上的松根和飞瀑延伸到云海中，铜钟隐在左侧钟亭的檐影里。

<details>
<summary>查看实际使用的英文提示词</summary>

参考图为[第一版云渊听钟台](showcase/cloud-abyss-bell-terrace.png)。

```text
Create a new wide 16:9 cinematic landscape of the same Chinese celestial realm shown in the reference. Preserve its sunrise atmosphere, jade-glazed roofs, dark timber dougong brackets, floating cliffs, layered silver-blue clouds, and ink-blue Hanfu. Recompose it from a much more distant, slightly elevated viewpoint. The primary focal point is the vast, multi-tiered celestial palace and the long arc of stone bridges linking two distinct floating cliffs across the central cloud abyss. Show their exposed undercut rock faces, hanging pine roots, and waterfalls cascading into the open layers of cloud. In the far distance, smaller rooflines and floating peaks fade into cool haze. The bronze bell is a small architectural detail tucked inside a secondary pavilion at the left side of the frame, in partial eave shadow, about five percent of the image width. Concentrate the broadest and brightest dawn highlights along the palace roofs, bridge parapets, and falling water. At the lower right, a small foreground section of wet lotus-carved balustrade and one adult immortal in ink-blue Hanfu frame the view. Her three-quarter profile catches a soft reflected light as she looks across the palace complex. Leave generous open space around the islands so the cloud sea and the whole architecture read at a glance. Monumental scale, richly carved wood and stone, natural skin texture, photorealistic cinematic rendering, full-bleed, no title text or watermark.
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
