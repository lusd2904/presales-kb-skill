# Word 母版使用说明

本目录提供两套已完成底层 OOXML 净化的标准 Word 母版（`2026-12-24` 重建）：

| 文件名 | 适用场景 | 核心排版与净化规格 |
| --- | --- | --- |
| [暗标纯黑白母版.docx](<暗标纯黑白母版.docx>) | 政府采购与工程招投标**暗标/匿名技术标** | 全量纯黑白（含 `theme1.xml`、`styles.xml`、`stylesWithEffects.xml` 零彩色残留）；清零 `core.xml`、`app.xml`、`w:rsids`、`w14:docId`、`people.xml` 与缩略图；剥离 `rFonts` `*Theme` 属性杜绝 `Calibri`/日文字体回退；空页眉、居中纯数字页脚（首行缩进归零）；表头仅第 0 行设 `tblHeader` |
| [通用方案可研母版.docx](<通用方案可研母版.docx>) | **明标**建设方案、可研报告、初步设计及汇报文档 | 政务深蓝 `#1F4E79` 一级标题/表头配色、封面分页与自动目录域（打开后全选按 `F9` 更新目录）；小四宋体 22 磅固定行距、黑体零缩进标题；已清空默认作者与公司元数据 |

## 配套工具（仅在知识库主仓 `scripts/` 下运行）

- 排版修复与暗标清零：`python3 scripts/fix_docx_format.py "待处理.docx" --blind -o "输出.docx"`（默认生成新文件，不覆写原件；支持 `--dry-run` 预览）
- 全项体检：`python3 scripts/check_doc_quality.py "待检查.docx" --blind`
- 交付前 Excel/PPT 净化：`python3 scripts/clean_delivery_pack.py "待处理.xlsx" --dry-run`

> 注意：如在 AI 技能包副本下阅读本说明，请回到本地知识库根目录执行上述脚本。
