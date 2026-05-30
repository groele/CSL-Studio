<div align="center">

# CSL Studio

**面向 CSL 引用样式的可视化编辑器原型**  
*Prototype workspace for visual editing, validating, and managing Citation Style Language styles.*

![Type](https://img.shields.io/badge/type-Web%20App%20Prototype-blue?style=flat-square)
![Domain](https://img.shields.io/badge/domain-CSL%20%2F%20citation%20style-green?style=flat-square)
![Status](https://img.shields.io/badge/status-prototype-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-visual%20editor-purple?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

Part of **ResearchFlow Lab** — a local-first research productivity ecosystem for literature, manuscripts, data, and scientific visualization.

</div>

---

## 01. Overview

**CSL Studio** is a planned visual editor for Citation Style Language styles. It is intended to help researchers, students, journal editors, and reference-management users inspect, edit, validate, preview, and maintain CSL styles without manually navigating large XML files.

**CSL Studio** 是一个面向 CSL 引用样式的可视化编辑器原型项目。它的目标是降低 CSL XML 样式文件的编辑门槛，使用户可以通过模块化界面调整参考文献格式、引文格式、期刊样式和输出预览。

Current status: **prototype repository**. This README defines the intended product direction and documentation style before full implementation.

---

## 02. Why this project exists

CSL is powerful but difficult to edit manually. Small changes in citation layout, author formatting, journal abbreviations, punctuation, date format, or bibliography order often require understanding XML structure and CSL rules. CSL Studio aims to make style editing visual, testable, and reusable.

核心目标：

- Provide a visual interface for CSL style editing.
- Separate citation, bibliography, author, date, title, journal, and punctuation modules.
- Preview style output using sample references.
- Validate style syntax and common formatting issues.
- Export clean `.csl` files for Zotero, Mendeley, Papers, and other tools.

---

## 03. Planned features

| Module | What it does | 中文说明 |
|---|---|---|
| Style Import | Imports existing `.csl` files for visual inspection | 导入现有 `.csl` 样式文件并解析结构 |
| Citation Editor | Edits in-text citation layout, numbering, brackets, and author-year rules | 编辑正文引用格式、编号、括号和作者-年份规则 |
| Bibliography Editor | Edits reference-list order, punctuation, indentation, and field display | 编辑参考文献列表顺序、标点、缩进和字段显示 |
| Author Rules | Configures author name order, initials, et al., delimiters, and name particles | 配置作者名顺序、缩写、et al.、分隔符等 |
| Date Rules | Controls year, month, day, access date, and localization | 配置年份、月份、日期、访问日期和本地化规则 |
| Journal Rules | Manages journal title, abbreviation, volume, issue, pages, and DOI display | 管理期刊名、缩写、卷期页码和 DOI 显示 |
| Live Preview | Renders sample references while editing style modules | 修改样式时实时预览输出效果 |
| Validation | Detects structural errors and common CSL formatting risks | 检查结构错误和常见 CSL 格式风险 |
| Export | Exports validated CSL files | 导出可用于 Zotero 等软件的 CSL 文件 |

---

## 04. Product philosophy

CSL Studio follows four design principles:

1. **Visual first** — users should edit citation rules through meaningful controls, not raw XML only.
2. **Validation-driven** — every change should be checked against syntax and formatting constraints.
3. **Preview-centered** — output examples should update as the style changes.
4. **Reference-manager compatible** — exported files should remain compatible with standard CSL workflows.

---

## 05. Architecture direction

```text
CSL Studio
├── Import Layer
│   ├── CSL XML parser
│   ├── style metadata reader
│   └── locale resolver
├── Visual Editor Layer
│   ├── citation editor
│   ├── bibliography editor
│   ├── author/date/title rules
│   └── journal/DOI/page rules
├── Preview Layer
│   ├── sample references
│   ├── live rendering
│   └── style comparison
├── Validation Layer
│   ├── schema checks
│   ├── rule consistency checks
│   └── formatting warnings
└── Export Layer
    ├── .csl export
    ├── backup snapshots
    └── reference-manager handoff
```

---

## 06. Quick start

This repository is currently a prototype. Development instructions will be added when the implementation scaffold is available.

Expected future workflow:

```bash
git clone https://github.com/groele/CSL-Studio.git
cd CSL-Studio
npm install
npm run dev
```

---

## 07. Recommended workflow

```text
Import CSL file → Inspect style metadata
                → Edit citation / bibliography modules
                → Preview with sample references
                → Validate style
                → Export .csl file
                → Test in Zotero or another reference manager
```

Typical use cases:

- Modify a journal CSL style for manuscript submission.
- Build a custom citation style for a research group.
- Inspect why a Zotero style outputs incorrect punctuation.
- Compare two CSL styles visually.

---

## 08. Roadmap

- [ ] Build initial web-app scaffold
- [ ] Add CSL XML import and parsing
- [ ] Add style metadata viewer
- [ ] Add bibliography visual editor
- [ ] Add citation visual editor
- [ ] Add live preview with sample references
- [ ] Add CSL validation and export
- [ ] Add Zotero-oriented usage guide

---

## 09. Privacy and data ownership

CSL Studio is intended to be local-first. Imported CSL files and sample references should remain in the browser unless the user explicitly exports or shares them.

---

## 10. Related projects

- **ResearchFlow Companion** — research workflow operating system
- **PaperPilot Pro** — academic search and publisher-page enhancement
- **ClipNote** — browser-native quick notes and Markdown capture
- **ManuGuide** — Microsoft Word manuscript formatting and style checker
- **Scientific Color Lab** — scientific color and visualization workspace

---

## 11. License

MIT License.

Developed by **Shikun Hou / groele**.
