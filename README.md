# 3D 互动贺卡 · 我们的小屋

基于 **Three.js** 的 Web 3D 生日贺卡：在可交互的小屋场景中完成回忆闯关，解锁生日礼物（扭蛋机 3D 模型）。

![Three.js](https://img.shields.io/badge/Three.js-r160-blue)
![License](https://img.shields.io/badge/license-personal-pink)

## 功能概览

- **3D 房间探索**：旋转、缩放查看完整小屋（`card.glb`）
- **分步引导**：左下角步骤提示，点击高亮物体推进剧情
- **答题互动**：图片题、密码、冰箱贴选择、仿电脑桌面搜歌播放
- **通关奖励**：完成后弹出扭蛋机 3D 模型（`candy.glb`），可拖动旋转
- **全景回顾**：关闭礼物弹窗后镜头自动拉高，俯瞰整个房间

## 探索流程（6 步）

| 步骤 | 内容 | 说明 |
|------|------|------|
| 1 | 电竞桌 · 左屏 | 点击左电脑，答拍摄地点（察尔汗盐湖） |
| 2 | 电视柜 · 相框 | 点击相框，答「在一起第几天」（86） |
| 3 | 冰箱贴 | 依次点击左右两枚白色建筑冰箱贴 |
| 4 | 打开电脑 | 密码 `001129` |
| 5 | 播放音乐 | 仿桌面搜索歌名 **牵丝戏** 并播放 |
| 6 | 探索完成 | 扭蛋机礼物 → 自由回顾房间 |

## 技术栈

- [Three.js](https://threejs.org/) r160（ES Module + import map）
- `GLTFLoader` + `MeshoptDecoder`（压缩模型解码）
- `OrbitControls` 镜头控制
- 纯静态页面，无需构建工具

## 项目结构

```
贺卡/
├── index.html              # 主页面（入口）
├── card.glb                # 小屋场景（约 10MB，已压缩）
├── candy.glb               # 扭蛋机礼物（约 3MB，已压缩）
├── hu.jpg                  # 左电脑题目图片
├── zp.png                  # 相框题目图片
├── qiansixi.mp3            # 《牵丝戏》音频（需自行放入，可选）
├── card-original.glb       # 房间原始模型备份（不参与加载）
├── candy machine 3d model.glb  # 扭蛋机原始模型备份（不参与加载）
└── README.md
```

## 快速开始

> **不要**直接双击打开 HTML。请用本地 HTTP 服务，否则模型无法加载。

```bash
cd 贺卡
python -m http.server 8080
```

浏览器访问：<http://localhost:8080/index.html>

也可用 VS Code **Live Server** 等工具，原则相同：通过 `http://` 访问。

## 资源说明

### 页面实际加载的模型（2 个）

| 文件 | 用途 |
|------|------|
| `card.glb` | 主场景：房间、电竞桌、电视柜、冰箱、相框等 |
| `candy.glb` | 通关后礼物弹窗中的扭蛋机 |

### 音乐文件

将 MP3 命名为 **`qiansixi.mp3`** 放在项目根目录。密码解锁后会进入仿 Windows 桌面，在搜索框输入 **牵丝戏** 并播放。若无音频文件，界面仍可操作，并显示「暂无音频，点此继续」。

## 开发者工具（URL 参数）

| 参数 | 作用 |
|------|------|
| `?edit=1` | 右侧滑块调节各物体在场景中的位置（`ITEM_LAYOUT`） |
| `?calibrate=fridge` | 校准冰箱贴点击位置，保存到 `localStorage` |
| `?calibrate=gaming` | 校准电竞桌左/右电脑屏幕热点 |

示例：

```
http://localhost:8080/index.html?calibrate=gaming
```

## 模型压缩（可选）

原始模型体积较大，已用 [@gltf-transform/cli](https://gltf-transform.dev/) 压缩：

```bash
# 房间（示例）
npx @gltf-transform/cli optimize card-original.glb card.glb --texture-compress webp

# 扭蛋机（示例）
npx @gltf-transform/cli optimize "candy machine 3d model.glb" candy.glb --texture-compress webp --texture-size 1024
```

## 自定义修改

主要配置在 `index.html` 内：

- **`QUEST_STEPS`**：步骤、题目、答案、密码、热点
- **`ITEM_LAYOUT`**：各家具节点名与位置偏移
- **`focusRoomOverview()`**：通关后俯瞰房间的镜头高度

## 注意事项

- 背景音乐涉及版权，请仅用于个人礼物等非商用场景。
- 大模型文件建议使用 Git LFS，或发布时只上传 `card.glb` / `candy.glb`。
- 首次加载约 10MB+ 场景，建议在 Wi-Fi 环境下打开。

## License

个人礼物项目，代码可自由 fork 修改；模型与音乐版权归原作者所有。
