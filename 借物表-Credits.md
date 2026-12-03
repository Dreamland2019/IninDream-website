# 借物表 / Credits · 素材与代码来源

> 本项目是**个人非商业性质**的明日方舟主题个人网站。
> 所有游戏素材版权归 **上海鹰角网络科技有限公司（Hypergryph）** 所有。
> 本项目**不开源游戏素材**，仅作个人展示用途。

---

## 一、游戏素材（模型 / 贴图 / 数据）

### 1.1 宿舍家具模型与贴图

| 项目 | 说明 |
|---|---|
| 来源 | 本机安装的《明日方舟》客户端，自行解包 |
| 游戏路径 | `Arknights_Data\StreamingAssets\AB\Windows\` |
| 涉及内容 | 家具 3D 模型（`.obj`）、家具图集贴图（`.png`）、房间模板、墙纸/地板贴图 |
| 解包后位置 | `building\diy\prefabs\furnitures\`、`building\diy\materials\`、`building\diy\arts\models\room\` |
| 用途 | 在 Blender 中重建宿舍场景，导出 GLB 供网页第一人称漫游 |
| 版权 | © 上海鹰角网络科技有限公司（Hypergryph） |

### 1.2 基建走廊素材

| 项目 | 说明 |
|---|---|
| 来源 | 同上，解包自本机游戏客户端 |
| 解包后位置 | `building\vault\[uc]arts\`、`building\vault\[uc]rooms\`、`building\[pack]room\` |
| 用到的贴图 | `TX_room_door_01.png`（金属门）、`TX_corridor_room_01.png`（走廊配色参考）、`TX_room_corridor_2x2_01.png`（走廊布局参考） |
| ★ 说明 | **走廊的 3D 几何体在解包数据中不完整**（`room_inner_2x2x2_corridor_01.obj` 只是个小配件），因此走廊是由本项目**参照游戏截图和美工配色、用 Blender 自行搭建**的，只使用了游戏的原贴图（门）与原配色 |
| 版权 | © 上海鹰角网络科技有限公司（Hypergryph） |

### 1.3 家具预设布局数据

| 项目 | 说明 |
|---|---|
| 数据文件 | `building_data.json`（5.0 MB） |
| 来源仓库 | **[Kengxxiao/ArknightsGameData](https://github.com/Kengxxiao/ArknightsGameData)** |
| 具体路径 | `zh_CN/gamedata/excel/building_data.json` |
| 用途 | 读取 **138 套家具主题的官方预设摆放坐标**（`customData.themes.<id>.quickSetup`），实现"一键还原游戏内布局" |
| 引用方式 | 原始 JSON 未修改，仅提取坐标后转换为 Blender 世界坐标 |
| 致谢 | 感谢该仓库维护者长期同步游戏数据 |

### 1.4 Spine 骨骼动画（手部光标）

| 项目 | 说明 |
|---|---|
| 文件 | `enemy_10072_mpprhd.skel` / `.atlas` / `.png` |
| 来源 | `PRTS鼠标指针-Windows-1.1.4`（第三方明日方舟主题鼠标指针包） |
| 该包内 `Credits.txt` 原文 | *"非官方自用衍生工具。明日方舟及角色/界面素材归原权利人。迷迭香模型取自本机 ArkPets 已解包资源，行为为独立窗口适配实现，未运行 ArkPets 程序。Spine 运行库保留源码内许可证；WebView2 来自微软官方 NuGet 包。"* |
| 用途 | 网页中"悬停/按住可交互物件"时显示的手部光标 |
| 版权 | 素材 © Hypergryph；指针包为第三方非官方作品 |

### 1.5 其他游戏素材

| 项目 | 说明 |
|---|---|
| `anim_active_finger.png` | 游戏内"可点击"提示手指图标，来源 `building\[pack]room\` |
| 背景音乐 | `bgm.mp3`，来源游戏音乐（© Hypergryph / 作曲者） |
| 干员立绘/头像 | 用于彩蛋（博士），来源游戏素材（© Hypergryph） |

---

## 二、第三方代码与工具

### 2.1 运行时库

| 名称 | 版本 | 许可证 | 用途 | 链接 |
|---|---|---|---|---|
| **three.js** | 0.160.0 | MIT | 网页 3D 渲染 | https://threejs.org |
| **Spine Runtimes (spine-canvas.js)** | — | Spine Runtimes License | 渲染手部 Spine 动画 | http://esotericsoftware.com |
| **GLTFLoader** | 随 three.js | MIT | 加载 GLB 模型 | https://threejs.org |

### 2.2 参考的第三方代码

| 项目 | 说明 |
|---|---|
| `grab-cursor.js` | 来自 `PRTS鼠标指针-Windows-1.1.4` 包，是"手部光标随鼠标移动 + 悬停/按下/松开三态切换"的完整参考实现。本项目的网页光标逻辑**参考了它的状态机与动画调度思路**，并按其做法（`Grab_Begin` 定格 0.65 → `Grab_Loop` 循环 → `Grab_End`）实现 |
| `spine-canvas.js` | 同上包内附带的 Spine 运行时（Canvas 渲染器） |

### 2.3 制作工具

| 工具 | 版本 | 用途 |
|---|---|---|
| **Blender** | 4.5 | 3D 场景重建、材质制作、渲染出图、导出 GLB |
| **Python** | 3.12 | 数据解析（`building_data.json`）、图集分析（PIL）、批量脚本 |
| **PowerShell** | 5.1 / 7 | 自动化流程 |
| **ffmpeg** | 6.0 | 音视频处理 |

---

## 三、本项目自己写的部分

| 内容 | 说明 |
|---|---|
| **家具导入器** `import_theme_v4.py` | 把游戏 OBJ + 图集贴图按官方预设坐标导入 Blender；处理 7 种摆放类型（FLOOR/WALL/POSTER/CEILING/CARPET/CEILINGDECAL/NONE）、多分件材质、透明与发光材质 |
| **图集判定流程** | 自动识别不可靠（试过"透明占比""边缘密度"两种判据均失败），最终采用"渲染对比图 → 人工判读 → 覆盖表"的流程 |
| **走廊 Hub** `build_corridor.py` | 参照游戏风格自行搭建的 6 门走廊 |
| **网页第一人称漫游** `walk.html` | three.js 实现，含移动/跳跃/信任度彩蛋等 |

---

## 四、免责声明

1. 本项目为**个人学习与非商业用途**，不对游戏素材主张任何权利。
2. 所有《明日方舟》相关的模型、贴图、音乐、角色形象等，版权归 **上海鹰角网络科技有限公司（Hypergryph）** 所有。
3. 本项目**不提供游戏素材的下载**，网站上的素材仅用于在线展示。
4. 若权利方认为本项目存在侵权，请联系删除。

---

*最后更新：2026-10-08*
