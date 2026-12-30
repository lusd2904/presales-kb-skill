# Word 母版使用说明

本目录提供两套已完成底层 OOXML 深度净化的标准 Word 母版（`2026-12-25` 程序化重建），均已通过 ZIP 完整性校验、ECMA-376 XSD 子元素顺序校验、LibreOffice 无头 PDF 渲染校验以及 `check_doc_quality.py` 全项自检（可选本地扩展脚本；纯文档使用时由 AI 按本规范清单人工逐项核查）。

## 母版规格对比

| 文件名 | 适用场景 | 底层 OOXML 净化实测规格 | 排版结构实测规格 |
| --- | --- | --- | --- |
| [暗标纯黑白母版.docx](<暗标纯黑白母版.docx>) | 政府采购、工程招投标**暗标**（匿名技术标） | 全包 XML 零非黑白 RGB（仅保留 `000000`/`FFFFFF`/`auto`）、零 `*Theme`/`themeColor`/`themeFill`/`themeTint`/`themeShade` 属性、零 `F2F2F2` 等灰底纹（表头设 `clear`+`auto` 纯白无底纹）、`theme1.xml` 色板全量纯黑白；已物理删除 `docProps/thumbnail.*`、`customXml/*` 并清理全部悬空关系；清空 `core.xml` 作者字段并删除静态时间戳、清空 `app.xml` 公司应用指纹；零 `w:rsid*`/`<w:rsids>`/`docId`/`paraId`/`<w:savePreviewPicture/>`；语言全量设 `zh-CN`（零 `ja-JP`）；`fontTable.xml` 仅保留 `宋体`、`黑体`、`仿宋_GB2312`、`Times New Roman`（零 `Calibri`/`Arial`/`Courier`/`ＭＳ`）；全包零斜体（`<w:i>`/`<w:iCs>`） | 空白页眉、居中纯数字页脚（零缩进）；正文小四号宋体 22 磅固定行距、首行缩进两字符；`Heading1`–`Heading9` 黑体零缩进且全部启用 `keepNext`/`keepLines`；`Header`/`Footer`/`Title`/`Subtitle`/`Caption`/`TOCHeading` 显式归零缩进；显式定义纯黑无下划线 `Hyperlink`/`FollowedHyperlink` 样式；示例表采用四列固定列宽（总宽 9072 dxa）、纯黑外粗内细框线、仅第 0 行设 `tblHeader`、全行设 `cantSplit` |
| [通用方案可研母版.docx](<通用方案可研母版.docx>) | **明标**建设方案、可行性研究报告、初步设计、汇报材料 | 同等完成 `thumbnail.*`、`customXml/*`、`w:rsid*`/`<w:rsids>`、`docId`/`paraId`、`<w:savePreviewPicture/>`、静态时间戳、`Macintosh Word` 指纹、`ja-JP`、`*Theme` 属性、禁用字体（`Calibri`/`Arial`/`Courier`/`ＭＳ`）、斜体节点清零以及 ECMA-376 XSD 子元素顺序合规；`theme1.xml` 色板对齐政务深蓝 `#1F4E79` 色系、`fontTable.xml` 仅保留四类规范字体；`settings.xml` 启用 `<w:updateFields w:val="true"/>` | 封面、目录、正文采用独立分节符三节物理隔离（封面无页眉页码，目录无页眉、罗马数字页码 `I` 起算，正文独立页眉且页码从 `1` 重新编号）；封面主标题采用 `Title` 样式（政务深蓝 `#1F4E79` 黑体 24pt 居中），目录标题采用 `TOCHeading` 样式（`outlineLvl=9` 避免收录进目录），`TOC` 复合域内置标准示例预览条目（打开后自动提示更新，亦可按 `F9` 刷新）；正文小四号宋体 22 磅固定行距；示例表优化四列固定列宽杜绝孤字换行，深蓝白字表头仅第 0 行设 `tblHeader`、全行设 `cantSplit` |

## 大文本多级标题编号规范

- 方案、投标文件、可研、初设等大文本采用工程多级数字编号：`Heading 1`（`1` / `第1章` / `一、`）→ `Heading 2`（`1.1`）→ `Heading 3`（`1.1.1`）→ `Heading 4`（`1.1.1.1`）。
- **严禁将大文本四级标题（`Heading 4` / `####`）写成 `(1)` 或 `（1）`**；全角 `（1）` 仅用于正文段落内部子条目或短公文体系，且禁止使用半角 `(1)`。

## 配套工具（仅在知识库主仓 `scripts/` 下运行）

- 排版修复：`python3 scripts/fix_docx_format.py "待处理.docx" --blind -o "输出.docx"`（默认生成新文件，保留原件；支持 `--dry-run` 预览）（可选本地扩展脚本；纯文档使用时由 AI 按本规范清单人工逐项核查）
- 全项体检：`python3 scripts/check_doc_quality.py "待检查.docx" --blind`（可选本地扩展脚本；纯文档使用时由 AI 按本规范清单人工逐项核查）
- 交付前净化：`python3 scripts/clean_delivery_pack.py "待处理.xlsx" --dry-run`（可选本地扩展脚本；纯文档使用时由 AI 按本规范清单人工逐项核查）

> 说明：如在无可执行脚本的纯文档技能包副本下阅读本文件，请在本地知识库主仓根目录执行上述命令，或按母版规格逐项核验。
