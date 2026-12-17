# Word 母版与格式修复脚本

- `通用方案可研母版.docx`：用于方案、可研、初设等明标材料，预置 A4 页面、页眉页脚、正文与四级标题样式、题注样式和两张示范表格。
- `暗标纯黑白母版.docx`：不含身份页眉、采用黑白灰配色，表头为浅灰，并仅保留居中页码。
- `../scripts/fix_docx_format.py`：规范已有 DOCX 的字体、颜色、段落与表格格式，并清理属性元数据、修订和批注。源文件保持不变，结果另存为新文件。

```bash
python3 ../scripts/fix_docx_format.py input.docx -o output.docx
python3 ../scripts/fix_docx_format.py input.docx -o blind.docx --blind --unmerge-long-vmerge --clean-empty-lines
```

可选参数：`--body-font 宋体|仿宋_GB2312`、`--body-size 12`、`--line-pt 22`、`--clean-empty-lines`、`--unmerge-long-vmerge`。检测到 10 行及以上长表纵向合并时，脚本会提示并自动拆平、向下填入大类名称；指定拆平选项后，也会处理较短表格的纵向合并。建议修复后使用 `scripts/check_doc_quality.py` 复检。
