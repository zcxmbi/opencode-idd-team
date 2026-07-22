---
name: pixel-art-prompts
description: >
  情绪工厂（Emotion-Factory）像素美术 AI 提示词工程指南。
  当需要为游戏生成风格统一的像素美术资源时使用——包含统一风格体系、
  各分类提示词模板、已定稿资源的最终提示词和迭代记录。
  适用于 Midjourney / DALL-E / Stable Diffusion 等文生图工具。
---

# 情绪工厂 像素美术提示词工程

## 项目美术概况

| 项目 | 内容 |
|------|------|
| 引擎 | Godot 4.7 |
| 视角 | 俯视 2D（Top-down） |
| 美术目标 | 精美像素（从 MVP 几何图形升级） |
| 生成工具 | AI 文生图（Midjourney / DALL-E / SD） |
| 参考风格 | Stardew Valley × Factorio 科幻基地建设 |
| 调色板 | **暖色调为主**：橙/铜/金/奶油色 + 科技冷灰点缀 |

### 已有资源规格

| 类别 | 尺寸 | 用途 |
|------|:----:|------|
| 角色精灵 | 128×128 | 俯视行走角色（Sprite2D 直接使用） |
| 建筑精灵 | 192×192 | 建筑主体 |
| 飞船装饰 | 256×256 | 地图中央静态装饰 |
| 情绪图标 | 32×32 | UI 图标 |
| 事件图标 | 32×32 | UI 图标 |
| 地面瓦片 | 128×128 | 地图平铺 |
| UI 元素 | 不等 | 面板/按钮/边框 |

---

## 一、核心风格体系

### 世界观 → 视觉关键词

```
人类流浪舰队 → 陌生星球 → 唯一苏醒的指挥官
→ 情绪工厂 → 培育机器人 → 修建飞船
```

| 调性 | 提取要素 |
|------|---------|
| 🌍 **外星荒芜感** | 温暖沙漠色调（赭石、土黄、dusty 橙），异星点缀 |
| 🔧 **科幻金属感** | 冷灰/钢蓝的飞船与建筑框架，几何结构 |
| 💜 **情绪能量感** | 发光光晕 + 高饱和度核心色，视觉焦点 |
| 🤝 **温暖人情味** | 机器人设计带圆润感，与冷硬飞船对比 |

### 统一约束前缀（所有提示词通用）

```text
Pixel art, top-down 2D game asset, [具体内容].
Style: Stardew Valley meets Factorio sci-fi base building.
Palette: warm copper sci-fi — burnt orange, warm brass, dark copper, soft cream body panels, with cool steel-gray structural accents. Emotional cores glow in saturated accent colors (amber, emerald green, sapphire blue), varying by character or building type.
Perspective: top-down / birds-eye view, subject facing slightly downward toward camera.
Lighting: warm key light from top-left, soft drop shadow to the southeast. Emotional cores and energy elements emit a soft glow. Characters and buildings receive subtle rim lighting on upper edges for metallic depth.
Outlines: crisp pixel art with clean outlines, no anti-aliasing.
Resolution: [尺寸]px canvas, centered in frame, isolated on transparent background.
```

### 通用设计规则

1. **双足**：所有机器人默认双足人形，除非特别要求
2. **双眼**：所有机器人默认双眼设计（大小随角色成熟度变化）
3. **情感核心**：胸口玻璃罩内的发光核心——所有角色的标志性设计（颜色随角色变化）
4. **铆钉/螺栓**：深铜色，增强"手工打造"的粗糙感
5. **暖色统一**：整体橙色系，避免冷色入侵
6. **风格一致**：光影方向、像素精度、轮廓粗细跨角色统一

---

## 二、角色设计语言系统

### 机器人三形态设计矩阵

| 角色 | 体型 | 主色调 | 情感核心色 | 眼睛特征 | 标识特征 |
|:----:|:----:|:------:|:---------:|:--------:|:--------:|
| **宝宝** | 圆润矮小 | 橙铜+奶油白 | 暖琥珀橙 | 大而圆的双眼（占面部大部分） | 触角天线 |
| 农民 | 方实稳重 | 土黄+铁灰 | 大地绿 | 中等大小，沉稳 | 草帽/工具 |
| 老师 | 修长优雅 | 银白+蓝铜 | 智慧蓝 | 细长有神 | 眼镜/书本 |

### 指挥官设计方向

| 要素 | 说明 |
|------|------|
| 角色定位 | 飞船上唯一醒来的船员（人类） |
| 服装 | 宇航服/飞行服风格，温暖色系 |
| 区别于机器人 | 有肤色、人类面部特征、非机械外形 |

---

## 三、已定稿提示词

### 宝宝机器人（Baby Robot）✅ V5（简版，适配 AI 工具）

工具设置：
- 游戏类型：RPG
- 尺寸：128×128
- 美术风格：像素风
- 视角：俯视
- 背景：透明背景

```text
Small bipedal baby robot. Round warm orange metal body with steel-gray joints. Two huge glowing golden eyes. Glass-domed amber chest core, copper rivets, antenna with glowing tip. Soft rim light on edges.
```

### 宝宝机器人迭代记录

| 轮次 | 改动 | 结论 |
|:----:|------|:----:|
| V1 | 独眼 + 双轮 + 奶油白冷色 | ❌ 双轮被拒，独眼被拒 |
| V2 | 双足 + 独眼（风格退化） | ❌ 风格不如V1，独眼仍被拒 |
| V3 | 双足 + 双眼大比例 + 暖橙整体 + 铆钉 | ✅ **选定** |
| V4 | 同步新风格约束：+steel-gray关节、+rim lighting、+格式对齐 | ✅ 已定稿 |
| V5 | 简版，适配 AI 工具（通用约束由工具自动处理），尺寸升至 128×128 | ✅ 当前版本 |

### 后续生成注意事项

- 宝宝机器人定稿后，**农民/老师机器人必须在同一风格体系下生成**
- 用"样式参考"方式：生成时引用宝宝机器人的风格特征（暖金属、铆钉、情感核心、双眼）
- 农民和老师共享：相同的光影方向、像素精度、轮廓粗细、金属质感

---

## 四、分类提示词模板

### 4.1 建筑类模板

```
Pixel art, top-down 2D game building sprite, [建筑名].
Top-down view of a sci-fi building on an alien planet.
[建筑形状和特征描述].
The building has a metallic structure with warm orange-toned panels and riveted joints.
A glowing emotional energy core visible somewhere on the structure.
Surrounded by a small shadow on the ground, alien planet surface.
Color palette: warm desert tones — [主色], with glowing [情绪色] accents.
Soft warm lighting from top-left.
Resolution: 192x192px canvas, crisp pixel art with clean outlines, no anti-aliasing.
Isolated on transparent background, centered in frame.
```

### 4.2 情绪图标模板

```
Pixel art, game icon, [情绪名] emotion.
A floating orb of pure emotional energy, [形状/质感描述].
Glowing softly with [颜色] light, small sparkles around it.
Simple but expressive, fits a fantasy sci-fi setting.
Color palette: vibrant [主色] (#HEX) with warm white core.
Resolution: 32x32px canvas, crisp pixel art, no anti-aliasing.
Isolated on transparent background, centered.
```

### 4.3 事件图标模板

```
Pixel art, game icon, [事件名] event.
Small simple icon representing [事件动作].
[具体视觉描述 — 避免复杂场景，32px 需高度概括].
Warm color palette matching the game's orange-toned style.
Resolution: 32x32px canvas, crisp pixel art with clean outlines, no anti-aliasing.
Isolated on transparent background, centered.
```

### 4.4 地面瓦片模板

```
Pixel art, top-down ground tile, alien planet wasteland.
[地面类型描述].
Repeating tile pattern, seamless edges.
Color palette: warm desert tones — [主色].
Resolution: 128x128px canvas, crisp pixel art.
No transparent background (full coverage tile).
```

---

## 五、工作流程

```
用户指定要画的资源类别
  → 从本技能提取对应模板
  → 填充具体描述（保持与已定稿资源风格一致）
  → 生成提示词交给用户
  → 根据用户反馈微调（迭代记录写入本技能）
  → 定稿后更新 MEMORY.md
```

### 迭代原则

1. **一次改一个方向**：每次只改一类问题（如只改"轮子→腿"或只改"单眼→双眼"）
2. **保留好的部分**：用户说"第一次的更好"时，回溯到那个版本再修改
3. **风格走偏时回退**：如果某次生成整体不如前次，先回到上次的提示词再调整
4. **记录"被拒"原因**：避免反复犯同一个错
5. **暖色优先**：怀疑配色时优先选择暖色系

---

## 六、已定稿资源清单

| 资源 | 状态 | 尺寸 | 备注 |
|:----:|:----:|:----:|------|
| 宝宝机器人 | ✅ **定稿** | 128×128 | 双足/双眼/暖橙/铆钉 |
| 农民机器人 | ❌ 待生成 | 128×128 | 需保持风格一致 |
| 老师机器人 | ❌ 待生成 | 128×128 | 需保持风格一致 |
| 指挥官 | ❌ 待生成 | 128×128 | 人类角色，设计思路另议 |
| 农场 | ❌ 待重绘 | 192×192 | 现有为几何图形 |
| 育儿园 | ❌ 待重绘 | 192×192 | 现有为几何图形 |
| 飞船 | ❌ 待重绘 | 256×256 | 现有为几何图形 |
| 情绪图标 ×6 | ❌ 待重绘 | 32×32 | 好奇/期待/恐惧/喜悦/悲伤/情绪点 |
| 事件图标 ×4 | ❌ 待重绘 | 32×32 | 四处爬/做游戏/耕地/施肥 |
| 荒地瓦片 | ❌ 待重绘 | 64×64 | 地图地面 |
| UI 元素 | ❌ 待重绘 | 不等 | 面板/按钮/边框/选择环 |
