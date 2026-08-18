# 小林的摄影明信片

把用户上传的任意照片拆解为一个主视觉元素和最多两个辅助元素，再以克制的线稿、留白、纸张肌理和编辑排版，重构成一张完整的个性化明信片。

它不是一键素描滤镜，也不会默认把整张照片塞进明信片边框。Skill 会先判断照片的视觉层级，再选择适合的重构方向。

## 能做什么

- 从照片中提取最有辨识度的主体轮廓
- 根据题材自动选择七种明信片方向
- 保留真实的建筑、地貌、人物动作或物体比例
- 省略品牌、杂物和无关背景
- 直接调用可用的图像生成或图像编辑工具制作成品
- 检查文字、轮廓、边缘和版式后再交付

## 项目结构

```text
photo-postcard-editor/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── icon.svg
└── references/
    └── style-system.md
```

## 在 Codex 中安装

### 方法一：让 Codex 从 GitHub 安装

把本仓库的网址发给 Codex，并输入：

```text
请从这个 GitHub 仓库安装 photo-postcard-editor Skill：<仓库网址>
```

如果当前环境提供 `$skill-installer`，也可以让它从该仓库下载并安装。

### 方法二：手动安装到本机 Codex

1. 下载仓库 ZIP 并解压。
2. 将 `photo-postcard-editor` 整个文件夹复制到：

```text
$HOME/.agents/skills/photo-postcard-editor
```

3. 在 Codex 中输入 `$photo-postcard-editor`，或直接上传照片并要求制作明信片。

也可以把文件夹放入某个代码仓库的：

```text
.agents/skills/photo-postcard-editor
```

这样该 Skill 只在这个项目中生效。

## 使用示例

```text
使用 $photo-postcard-editor，把这张城市晚霞照片制作成横版明信片。不要保留完整照片，提取中央高楼、道路和晚霞的核心轮廓，标题写“暮色入城”。
```

```text
@小林的摄影明信片 请把这张咖啡馆随手拍做成克制的线稿明信片，保留电脑和饮料杯，省略品牌与背景杂物。
```

## 使用条件

这套 Skill 负责分析、设计决策和生成流程，本身不包含图像模型。运行环境需要提供图像生成或图像编辑能力，并允许把上传照片作为参考图。

独立 Skill 适合 Codex 桌面端、Codex CLI 和 IDE 扩展。若要让用户在 ChatGPT 网页端通过插件目录直接安装，需要再将 Skill 包装为 Plugin。

## 隐私

请只处理你有权使用的照片。不要把私人照片、账号信息、API 密钥或 Cookie 提交到公开仓库。

## 许可证

本项目使用 MIT License。你可以使用、修改和分发，但需保留许可证与版权声明。

