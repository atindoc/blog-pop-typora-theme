# Blog Pop for Typora

Blog Pop 是一款为 Typora 设计的明亮手账风主题：奶油纸背景、粗黑描边、马克笔色块，以及醒目的代码块和引用样式。它与 Blog Pop 博客工作台的文章预览保持相近的排版观感。

## 效果预览

![Blog Pop Typora 主题：标题、重点、引用、列表与代码块](docs/screenshots/typora-theme.png)

主题使用奶油纸底、马克笔笔触和粗黑边框建立清楚的内容层级。标题采用黄色手绘高亮，重点文字、引用、列表、代码块和侧边栏分别通过不同笔触与色彩区分，同时针对中英文混排的字体、字号和间距进行了调整。

## 特点

- 奶油色纸张背景和高对比度黑色正文
- 黄、青、绿、粉等马克笔式重点色
- 标题、列表、引用、表格、任务列表和脚注的完整样式
- 行内代码与代码块的粗描边设计
- 适配 Typora 的文件树、大纲、搜索、提示框和数学公式界面
- 针对中文与拉丁字符混排做了字体和字高调整

## 安装

### 使用安装脚本（Linux）

```bash
git clone https://github.com/atindoc/blog-pop-typora-theme.git
cd blog-pop-typora-theme
./sh/install-typora-theme.sh
```

重启 Typora，然后选择 **主题 → Blog Pop**。

脚本默认安装到：

```text
${XDG_CONFIG_HOME:-$HOME/.config}/Typora/themes/blog-pop.css
```

### 手动安装

1. 在 Typora 中打开 **偏好设置 → 外观**。
2. 点击 **打开主题文件夹**。
3. 将 `typora-themes/blog-pop.css` 复制到该目录。
4. 重启 Typora，在 **主题** 菜单中选择 **Blog Pop**。

Typora 在 macOS、Windows 或部分 Linux 安装方式下的主题目录可能不同，因此这些平台推荐使用手动安装。

## 字体

主题会依次尝试以下常见字体，并在缺失时回退到系统字体：

- 正文：Inter、Arial Black、Helvetica、Noto Sans CJK SC / Noto Sans SC
- 代码：Cascadia Code、CaskaydiaCove Nerd Font、JetBrains Mono、Consolas、Liberation Mono、Menlo

字体不是使用主题的硬性要求，但安装 Inter、Noto Sans CJK SC 和 Cascadia Code 后，效果会更接近设计稿。

## 自定义

主要颜色集中在 `blog-pop.css` 开头的 `:root` 中：

```css
:root {
  --bp-paper: #fdf6e3;
  --bp-ink: #000;
  --bp-marker-yellow: #feca57;
  --bp-marker-cyan: #48dbfb;
  --bp-marker-green: #7bed9f;
  --bp-marker-pink: #ff9ff3;
}
```

建议复制主题并改名后再定制，避免后续更新覆盖自己的修改。

## 更新与卸载

更新时重新拉取仓库并执行安装脚本：

```bash
git pull
./sh/install-typora-theme.sh
```

卸载时从 Typora 的主题文件夹中删除 `blog-pop.css`，然后重启 Typora。

## 文件结构

```text
docs/screenshots/typora-theme.png  主题效果预览
typora-themes/blog-pop.css         主题文件
sh/install-typora-theme.sh         Linux 安装脚本
```

## 兼容性说明

主题依赖 Typora 的界面选择器。Typora 升级后，如果某些非编辑区界面样式失效，通常需要跟随新版 DOM 或类名更新 CSS；Markdown 正文样式一般不受影响。

## 许可证

当前仓库尚未声明开源许可证。未经许可，不代表获得复制、修改或再发布主题的授权。
