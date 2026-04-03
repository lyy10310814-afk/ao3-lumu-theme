# 橹穆 AO3 主题皮肤 (Lumu AO3 Theme)

一款为 AO3 设计的**橹穆（王橹杰×穆祉丞）**专属主题皮肤，采用应援色樱花粉与淡天蓝的渐变配色，适配全站样式，阅读舒适，氛围感拉满。

## ✨ 皮肤特色
- 🔹 **专属应援色**：正文文字采用橹穆应援色蓝粉渐变，CP感拉满
- 📖 **舒适阅读体验**：正文宋体、17px 黄金字号、1.8 行高，久看不累
- 🎯 **精准样式隔离**：仅单篇作品正文生效，列表页、导航栏、按钮完全清晰，不糊屏
- 📱 **全设备适配**：电脑/手机端完美兼容，样式统一
- 🎨 **柔和背景**：浅蓝粉渐变背景，呼应应援色，不抢文字，氛围感十足

## 📦 安装指南 (Installation)
### 方法一：直接复制代码安装（推荐）
1.  登录你的 AO3 账号
2.  进入 Dashboard（个人主页），点击侧边栏的 **Skins**
3.  点击 **Create Site Skin**（创建站点皮肤）
4.  给皮肤命名（例如：`Lumu Theme` / 橹穆主题）
5.  把下方的完整 CSS 代码**全选复制**，粘贴到代码框中
6.  点击 **Create** 保存，即可在任意作品/页面应用该皮肤

### 方法二：通过皮肤文件安装
1.  下载仓库中的 `site-skin code Lumu Theme` 文件
2.  登录 AO3，进入 Skins 页面，点击 **Create Site Skin**
3.  点击 **Choose File**，选择下载的文件，上传后保存即可

## 🎨 样式说明
- **正文样式**：蓝粉渐变文字、宋体、17px 字号、1.8 行高、0.6px 字间距
- **生效范围**：仅在「单篇作品正文页（.work-show）」生效，列表页、标签页、导航栏完全保留 AO3 原生样式
- **背景样式**：浅蓝粉渐变背景，正文区域纯白底，保证文字高对比度
- **链接样式**：正文内链接蓝粉渐变，hover 时加深渐变，交互友好

## 📝 自定义调整
你可以根据需求修改 CSS 中的以下参数：
- 渐变颜色：修改 `#FFB7DD`（粉）/ `#99CCFF`（蓝）的色号
- 字号大小：修改 `font-size` 数值（正文 17px，标题 22px）
- 行高/字间距：修改 `line-height` / `letter-spacing` 数值
- 背景色：修改 `body` 中的 `linear-gradient` 色值

## 📄 完整 CSS 代码
```css
/* ==============================================
   橹穆 AO3 主题皮肤 (Lumu AO3 Theme)
   作者：豆包AI助手
   适配：AO3 全站，仅正文生效，列表页/导航栏完全清晰
   配色：樱花粉 #FFB7DD / 淡天蓝 #99CCFF（橹穆应援色）
   ============================================== */

/* 🔴 核心：仅在【单篇作品正文】生效，列表页/预览页不生效 */
.work-show .userstuff p, 
.work-show .userstuff h1, 
.work-show .userstuff h2, 
.work-show .userstuff h3, 
.work-show .userstuff h4 {
  /* 蓝粉渐变文字（橹穆应援色） */
  background-clip: text !important;
  -webkit-background-clip: text !important;
  color: transparent !important;
  background-image: linear-gradient(90deg, #FFB7DD 0%, #99CCFF 50%, #FFB7DD 100%) !important;
  
  /* 宋体 + 舒适阅读字号 */
  font-family: "SimSun", "宋体", serif !important;
  font-size: 17px !important;
  
  /* 行间距、字间距、段间距优化 */
  line-height: 1.8 !important;
  letter-spacing: 0.6px !important;
}

/* 标题单独放大，更醒目 */
.work-show .userstuff h1, 
.work-show .userstuff h2, 
.work-show .userstuff h3, 
.work-show .userstuff h4 {
  font-size: 22px !important;
  line-height: 1.6 !important;
  letter-spacing: 1px !important;
  margin: 1.5em 0 0.8em 0 !important;
}

/* 段落间距优化，阅读更舒适 */
.work-show .userstuff p {
  margin-bottom: 1.2em !important;
  text-align: justify !important;
}

/* 🔴 正文内链接样式（仅正文生效） */
.work-show .userstuff a {
  background-image: linear-gradient(90deg, #FFB7DD 0%, #99CCFF 50%, #FFB7DD 100%) !important;
  background-clip: text !important;
  -webkit-background-clip: text !important;
  color: transparent !important;
  text-decoration: underline !important;
}
.work-show .userstuff a:hover {
  background-image: linear-gradient(90deg, #FF99CC 0%, #6699FF 50%, #FF99CC 100%) !important;
  transition: all 0.3s ease !important;
}

/* 🟢 页面其他所有元素（列表页、导航栏、按钮、侧边栏等）完全恢复正常 */
*:not(.work-show .userstuff p):not(.work-show .userstuff h1):not(.work-show .userstuff h2):not(.work-show .userstuff h3):not(.work-show .userstuff h4):not(.work-show .userstuff a) {
  color: #333333 !important;
  background: none !important;
  background-clip: initial !important;
  -webkit-background-clip: initial !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

/* 🟢 页面背景优化（柔和不抢字，呼应应援色） */
body {
  background: linear-gradient(180deg, #F8F0FF 0%, #F0F8FF 100%) !important;
  background-attachment: fixed !important;
}

/* 🟢 正文区域纯白底，保证文字高对比度，彻底解决看不清 */
.work-show .userstuff {
  background: #ffffff !important;
  padding: 30px !important;
  border-radius: 12px !important;
  box-shadow: 0 2px 10px rgba(153, 204, 255, 0.15) !important;
  border: 1px solid rgba(255, 183, 221, 0.2) !important;
}
