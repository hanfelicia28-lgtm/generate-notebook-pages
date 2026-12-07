# generate-notebook-pages · 生成内页

根据参考图片设计可书写的笔记本内页，并导出 Goodnotes PDF 模板的 Codex Skill。

## 文件

- `SKILL.md`：技能指令。
- `agents/openai.yaml`：展示名称与触发配置。
- `references/design-and-export.md`：设计与导出约定。
- `scripts/build_notebook.py`：PDF 与预览生成脚本。
- `assets/icon.svg`：技能图标。
- [原始技能包](packages/generate-notebook-pages.zip)：用户提供的原始 ZIP，内容保持不变。

技能正文默认根据一张参考图生成一个花色的横线页与分区页，实际执行遵循用户要求及可用工具。图片背景生成需要支持参考图输入的图像工具，PDF 导出依赖技能文档所述的 Python 库；仅下载仓库不会自动调用这些工具。

## 使用

将技能安装到支持 `SKILL.md` 的环境后，输入“使用 $generate-notebook-pages，根据这张参考图生成内页”，并提供参考图片。

PDF 背景固定；常用纸张模板可使用导出的单页 PDF 分别导入 Goodnotes。具体操作与边界见技能和参考文档。
