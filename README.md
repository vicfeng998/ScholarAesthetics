<p align="center">
  <img src="examples/scholar-aesthetics.png" alt="ScholarAesthetics · 学术美学。让科学的严谨与视觉的优雅相遇。" width="100%">
</p>

<p align="center">
  <strong>学术美学 · 高级审美学术风 PPT</strong><br>
  用于科研组会、论文精读、课程汇报与学位答辩的 Codex 视觉设计 Skill
</p>

<p align="center">
  <a href="#install">安装</a>　·　<a href="#examples">样张</a>　·　<a href="#prompts">提示词</a>　·　<a href="scholar-aesthetics/SKILL.md">设计规范</a>　·　<a href="scholar-aesthetics/assets/theme.json">主题参数</a>
</p>

**ScholarAesthetics** 帮你把一篇论文里的研究对象、关键公式和实验结果放进同一套视觉语言里。封面提出问题，正文用图表和算例解释方法，尾页回到最初的研究对象。已有 PPT 也可以只改指定页面，保留数据、结论和讲稿。

<a id="examples"></a>
## 一场汇报，四幅画面

<table>
<tr>
<td width="50%"><img src="examples/opening.png" alt="单只企鹅引出目标计数问题"><br><strong>01　封面</strong> · 从一个清晰的研究对象开始</td>
<td width="50%"><img src="examples/method.png" alt="平均绝对误差公式与三线表并列"><br><strong>02　方法</strong> · 用三张图的计数解释一个公式</td>
</tr>
<tr>
<td><img src="examples/results.png" alt="用相同刻度比较两种方法的逐图误差"><br><strong>03　结果</strong> · 让读者看见平均数掩盖的差异</td>
<td><img src="examples/closing.png" alt="从一只企鹅过渡到群体计数"><br><strong>04　致谢</strong> · 左侧两行致谢，右侧渐隐科研插图</td>
</tr>
</table>

两种方法的平均绝对误差都是 1。方法 A 在三张图上分别错了 1、2、0 个，方法 B 每张都错 1 个。把公式、三线表和逐图对照放在一起，听众就能看出两种方法的差别。

以上数字为教学示例，企鹅插图由图像模型生成，仅用于概念展示。点击图片查看大图，或下载后打开 [离线画册](scholar-aesthetics/assets/gallery.html)。

<details>
<summary><strong>另一种题材 · FRL-Set 单细胞研究封面</strong></summary>

![FRL-Set 课程汇报，左侧为中英文标题，右侧为组织结构插图](examples/frl-set-cover.png)

组织结构图自然过渡到白底，左侧为英文题名、中文释义与汇报信息。校徽与署名仅展示原作，制作新稿时请使用自己的标识和署名。
</details>

### 让画面服从研究内容

| 设计对象 | 默认处理 |
| --- | --- |
| 科学插图 | 首尾两幅图保持对象、色温和材质一致，通过尺度、数量或观察角度的变化回应问题。在左右交界处应用透明度渐变，让插图衔接画布。实验页使用真实数据和可核验图件。 |
| 论文表格 | 默认使用可编辑三线表，统一单位、精度和数字对齐，区分指标最优与综合取舍。 |
| 数学公式 | 优先原生数学对象，支持 LaTeX 高清渲染。用一组可复算的数字贯穿多步推导。 |
| 自适应配色 | 默认蓝白。植物生理、森林生态等适合绿色的主题自动采用森林绿、叶绿与米白。有品牌规范或指定配色时按其执行。保留原始显微图、热图和科学色标。 |
| 中文致谢 | 默认使用「谢谢大家」「敬请各位老师、同学批评指正」，短横线下放课程与组别或汇报人。 |
| 投影可读性 | 去掉灰色小字说明，保留必要的单位、署名和引用。检查公式边缘、字体替换与放映画面。 |

<a id="install"></a>
## 安装

**通过 Codex 安装**　将这句话发给支持 Skill 安装的 Codex。

```text
使用 $skill-installer 从 https://github.com/vicfeng998/ScholarAesthetics/tree/main/scholar-aesthetics 安装此 Skill。
```

**手动安装**　[下载仓库 ZIP](https://github.com/vicfeng998/ScholarAesthetics/archive/refs/heads/main.zip)，解压后把含有 `SKILL.md` 的内层 `scholar-aesthetics` 文件夹复制到 `$CODEX_HOME/skills/`。默认安装路径为 `~/.codex/skills/scholar-aesthetics/`。

重启 Codex，在新会话中输入 `$scholar-aesthetics`。原 `academic-blue-ppt` 用户请先备份自定义修改，安装新版并确认可用后，将旧目录移出技能目录，避免重复加载。

<a id="prompts"></a>
## 三种常用请求

**把论文做成汇报**

```text
用 $scholar-aesthetics 将附件论文做成 5 分钟中文汇报。
保留英文原题。用两幅呼应的科学插图开场和收尾，
正文重点讲一个核心模块、一条公式和一组对照实验。
```

**只调整实验页**

```text
用 $scholar-aesthetics 只调整第 6 至 8 页。
把实验表改成可编辑三线表，标出精度最高和延迟最低的模型。
保留数据精度、原始图件、备注和页面顺序。
```

**沿用封面配色**

```text
用 $scholar-aesthetics 保留当前封面，提取深绿、米白和暖金。
统一正文、图表、公式和尾页的视觉层级，保持热图原色。
```

## 如何定制

- [SKILL.md](scholar-aesthetics/SKILL.md) 决定何时应用这些规范及如何验收。
- [主题参数](scholar-aesthetics/assets/theme.json) 定义色彩角色、字体、版心坐标、线宽与自适应配色示例。
- [图版构图](scholar-aesthetics/references/composition.md) 提供双栏、流程图、公式和实验对比的布局。
- [首尾插图与三线表](scholar-aesthetics/references/paper-visuals.md) 提供插图构思、提示词与表格核验方法。

本项目提供可复用的设计规范、参数和示例。生成和渲染 PPTX 需要当前环境提供演示文稿工具，生成新插图需要可用的图像模型。没有生图工具时可使用已有的授权素材。
