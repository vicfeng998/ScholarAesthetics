# Academic Blue · 蓝白学术 PPT 视觉风格

![FRL-Set 高级人工智能课程汇报封面，左侧为中英文标题，右侧为蓝色组织结构插图](examples/frl-set-cover.png)

*封面实例 · 冯钤《FRL-Set》课程汇报。左侧用深蓝衬线标题建立层级，右侧让组织结构插图自然过渡到白底。校徽与署名仅用于展示原作。*

用于 Codex 的 PowerPoint 视觉设计 Skill。把同一套视觉语言应用到不同课题，覆盖封面、章节导航、图表、论文流程图、数学公式和收束页。可单独给现有 PPT 换风格。

**[查看视觉样张源文件](academic-blue-ppt/assets/gallery.html)** · [设计参数](academic-blue-ppt/assets/theme.json) · [排版规范](academic-blue-ppt/SKILL.md)

下载后在浏览器打开 `academic-blue-ppt/assets/gallery.html`，即可离线浏览样张。样张使用虚构的教学内容，机构位置留给实际标识。此仓库提供视觉规范和参考样张，生成或编辑 PPTX 时仍需演示文稿工具。

## 安装

把内层 `academic-blue-ppt` 文件夹放进 `$CODEX_HOME/skills/`，默认路径为 `~/.codex/skills/`。重启 Codex 后尝试以下请求。

> 使用 $academic-blue-ppt 给现有汇报统一视觉风格。保留所有数据、公式和讲稿，重点优化双栏图文、表格和模型流程图。

> 用 $academic-blue-ppt 的蓝白学术风制作一套材料科学组会 PPT，使用我提供的院徽，图表与文字可编辑。
