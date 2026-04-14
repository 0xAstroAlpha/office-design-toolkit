---
name: office-design-toolkit
description: |
  Creates, edits, and converts Office documents (DOCX, PPTX, XLSX, PDF) with professional design. Use when the user asks to create, edit, or convert Office documents, build Word documents, build PowerPoint presentations, analyze Excel spreadsheets, extract PDF content, or apply design themes and canvas layouts. Executes a strict Content→Structure→Design→QA workflow.
---

# Office Design Toolkit

Creates and edits DOCX, PPTX, XLSX, and PDF files using purpose-built libraries and a mandatory four-phase workflow. Also applies visual themes and produces canvas/poster designs.

## Mandatory Workflow (All Office Tasks)

Execute in this order. Do not skip phases unless the user explicitly asks to.

1. **Content** — Draft complete content first (objective, audience, key details, CTA/KPIs). Keep all style instructions internal.
2. **Structure** — Convert draft into information architecture: title, summary, main sections, action plan, appendix.
3. **Design** — Apply the approved style pack and typography hierarchy. Enforce spacing, alignment, and color consistency.
4. **QA** — Run all four QA checks (content, structure, design, technical) before delivery.

See full policy: [references/workflow-policy.md](references/workflow-policy.md)

---

## DOCX — Word Documents

**Tool:** `docx` npm package (`npm install -g docx`)

### Quick Reference

| Task | Approach |
|------|----------|
| Read/analyze | `pandoc --track-changes=all document.docx -o output.md` |
| Convert .doc → .docx | `python scripts/office/soffice.py --headless --convert-to docx file.doc` |
| Convert to PDF/images | soffice → PDF → `pdftoppm -jpeg -r 150` |
| Create new | docx-js (see setup below) |
| Edit existing | Unpack XML → edit → repack |

### Creating Documents (docx-js)

```javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell, ImageRun,
        Header, Footer, AlignmentType, PageOrientation, LevelFormat, ExternalHyperlink,
        InternalHyperlink, Bookmark, FootnoteReferenceRun,
        TabStopType, TabStopPosition, TableOfContents, HeadingLevel,
        BorderStyle, WidthType, ShadingType, PageNumber, PageBreak } = require('docx');

const doc = new Document({ sections: [{ children: [/* content */] }] });
Packer.toBuffer(doc).then(buffer => fs.writeFileSync("doc.docx", buffer));
```

**Page size** — defaults to A4; set US Letter explicitly:
```javascript
sections: [{
  properties: {
    page: { size: { width: 12240, height: 15840 }, margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } }
  },
  children: [/* content */]
}]
```

**Landscape:** pass portrait dimensions and set `orientation: PageOrientation.LANDSCAPE`.

**Lists** — never use unicode bullets; use `LevelFormat.BULLET`:
```javascript
const doc = new Document({
  numbering: {
    config: [
      { reference: "bullets", levels: [{ level: 0, format: LevelFormat.BULLET, text: "•",
          alignment: AlignmentType.LEFT, style: { paragraph: { indent: { left: 720, hanging: 360 } } } }] },
    ]
  },
  sections: [{ children: [
    new Paragraph({ numbering: { reference: "bullets", level: 0 }, children: [new TextRun("Item")] })
  ]}]
});
```

**Tables** — always use dual widths (`columnWidths` on table AND `width` on each cell):
```javascript
new Table({
  width: { size: 9360, type: WidthType.DXA },
  columnWidths: [4680, 4680],
  rows: [new TableRow({ children: [
    new TableCell({
      borders: { top: border, bottom: border, left: border, right: border },
      width: { size: 4680, type: WidthType.DXA },
      shading: { fill: "D5E8F0", type: ShadingType.CLEAR },
      margins: { top: 80, bottom: 80, left: 120, right: 120 },
      children: [new Paragraph({ children: [new TextRun("Cell")] })]
    })
  ]})]
})
```

**Tracked changes (XML editing):**
```xml
<w:ins w:id="1" w:author="Claude" w:date="2025-01-01T00:00:00Z">
  <w:r><w:t>inserted text</w:t></w:r>
</w:ins>
<w:del w:id="2" w:author="Claude" w:date="2025-01-01T00:00:00Z">
  <w:r><w:delText>deleted text</w:delText></w:r>
</w:del>
```

### Editing Existing Documents
1. Unpack: `python scripts/office/unpack.py document.docx unpacked/`
2. Edit XML (use "Claude" as tracked-changes author; smart quotes: `&#x2019;` `&#x201C;` `&#x201D;`)
3. Pack: `python scripts/office/pack.py unpacked/ output.docx --original document.docx`
4. Validate: `python scripts/office/validate.py doc.docx`

### Critical Rules
- Set page size explicitly (default is A4)
- Never use `\n` — use separate `Paragraph` elements
- Never use unicode bullets — use `LevelFormat.BULLET`
- `PageBreak` must be inside a `Paragraph`
- `ImageRun` requires `type` property
- Tables: always DXA widths, dual width strategy, add cell margins
- Use `ShadingType.CLEAR` (never SOLID)
- Never use tables as dividers/rules
- Override built-in heading styles with exact IDs: `"Heading1"`, `"Heading2"` + include `outlineLevel`
- Do NOT inject internal style/theme guidance text into the document body

### Default DOCX Style System

See full token definitions and brand palette: [references/design-system-docx.md](references/design-system-docx.md)

**Typography:** Calibri body (11pt), H1 18pt bold, H2 14pt bold, H3 12pt bold
**Color tokens:** Primary `1A2332`, Accent `2D8B8B`, Text `1F2937`, Border `CBD5E1`, Zebra row `F4F8FA`
**Page:** US Letter (`12240×15840` DXA), margins `1080` DXA (~0.75")
**Tables:** header row dark fill + white bold text; zebra body rows; left-align descriptive text

---

## PPTX — PowerPoint Presentations

**Tool:** PptxGenJS (`npm install -g pptxgenjs`)

### Quick Reference

| Task | Approach |
|------|----------|
| Read content | `python -m markitdown presentation.pptx` |
| Thumbnail grid | `python scripts/thumbnail.py presentation.pptx` |
| Create from scratch | PptxGenJS (see below) |
| Edit from template | Unpack → edit XML → repack |

### Creating Presentations (PptxGenJS)

```javascript
const pptxgen = require("pptxgenjs");
let pres = new pptxgen();
pres.layout = 'LAYOUT_16x9';  // 10" × 5.625"

let slide = pres.addSlide();
slide.addText("Title", { x: 0.5, y: 0.5, fontSize: 36, color: "363636" });
pres.writeFile({ fileName: "Presentation.pptx" });
```

**Bullets** — never use unicode; use `bullet: true`:
```javascript
slide.addText([
  { text: "First item", options: { bullet: true, breakLine: true } },
  { text: "Second item", options: { bullet: true } }
], { x: 0.5, y: 0.5, w: 8, h: 3 });
```

**Charts:**
```javascript
slide.addChart(pres.charts.BAR, [{ name: "Sales", labels: ["Q1","Q2","Q3","Q4"], values: [4500,5500,6200,7100] }],
  { x: 0.5, y: 0.6, w: 6, h: 3, barDir: 'col', showTitle: true, title: 'Quarterly Sales',
    chartColors: ["0D9488","14B8A6","5EEAD4"] });
```

**Icons (react-icons → PNG):** render SVG via `ReactDOMServer.renderToStaticMarkup`, convert with `sharp`.

### PptxGenJS Critical Rules
- **NEVER use "#" with hex colors** — causes file corruption
- **NEVER encode opacity in hex string** — use the `opacity` property
- **NEVER reuse option objects** — PptxGenJS mutates them
- Use `breakLine: true` between bullet items
- Do not use `ROUNDED_RECTANGLE` with accent borders

### Editing Existing Presentations
1. Analyze: `python scripts/thumbnail.py template.pptx`
2. Plan slide mapping (use VARIED layouts)
3. Unpack: `python scripts/office/unpack.py template.pptx unpacked/`
4. Build: delete/duplicate/reorder slides, edit XML content
5. Clean: `python scripts/clean.py unpacked/`
6. Pack: `python scripts/office/pack.py unpacked/ output.pptx --original template.pptx`

### Design Guidance

See full color palettes, typography scale, and layout rules: [references/pptx-design-guide.md](references/pptx-design-guide.md)

**Key principles:** Commit to one bold color palette. Every slide needs a visual element (image, chart, icon, or shape). Use varied layouts. Never use accent lines under titles.

### QA (Required)
```bash
python -m markitdown output.pptx          # Content QA
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
pdftoppm -jpeg -r 150 output.pdf slide    # Visual QA
```

---

## XLSX — Excel Spreadsheets

**Tools:** `openpyxl` (formatting/formulas), `pandas` (data analysis)

### Quick Reference

| Tool | Use For |
|------|---------|
| openpyxl | Formulas, formatting, complex layouts |
| pandas | Data analysis, bulk operations |

### Critical: Use Formulas, Not Hardcoded Values
```python
# WRONG
sheet['B10'] = df['Sales'].sum()

# CORRECT
sheet['B10'] = '=SUM(B2:B9)'
sheet['C5'] = '=(C4-C2)/C2'
```

### Workflow
1. Create or load workbook with openpyxl/pandas
2. Modify data and apply formatting
3. Save
4. **Recalculate formulas (mandatory):** `python scripts/recalc.py output.xlsx`
5. Verify and fix any errors

### Number Formatting Standards
- Years: text strings ("2024" not "2,024")
- Currency: `$#,##0`; specify units in column headers
- Zeros: `-` format
- Percentages: `0.0%`
- Negatives: parentheses `(123)` not `-123`

### Financial Model Color Coding
- **Blue text** `(0,0,255)`: Hardcoded inputs
- **Black text** `(0,0,0)`: All formulas
- **Green text** `(0,128,0)`: Links from other worksheets
- **Red text** `(255,0,0)`: External links
- **Yellow background** `(255,255,0)`: Key assumptions

### Key Rules
- Professional fonts only (Arial, Times New Roman)
- Zero formula errors
- Preserve existing templates; use `data_only=True` only for reading (saving loses formulas)
- Cell indices are 1-based in openpyxl

---

## PDF — PDF Processing

**Tools:** pypdf, pdfplumber, reportlab, pytesseract

### Quick Reference

| Task | Tool |
|------|------|
| Read text | pypdf or `pdftotext` |
| Extract tables | pdfplumber |
| Merge/split/rotate | pypdf or `qpdf` |
| Create PDFs | reportlab |
| OCR scanned pages | pytesseract + pdf2image |
| Fill forms | pdf-lib or pypdf |

### Common Operations

**Read text:**
```python
from pypdf import PdfReader
reader = PdfReader("document.pdf")
text = "".join(page.extract_text() for page in reader.pages)
```

**Merge:**
```python
from pypdf import PdfWriter, PdfReader
writer = PdfWriter()
for f in ["doc1.pdf", "doc2.pdf"]:
    for page in PdfReader(f).pages:
        writer.add_page(page)
with open("merged.pdf", "wb") as out:
    writer.write(out)
```

**Create (reportlab):**
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph
from reportlab.lib.styles import getSampleStyleSheet
doc = SimpleDocTemplate("report.pdf", pagesize=letter)
styles = getSampleStyleSheet()
doc.build([Paragraph("Title", styles['Title']), Paragraph("Body text.", styles['Normal'])])
```

**Command-line tools:**
```bash
pdftotext -layout input.pdf output.txt
qpdf --empty --pages file1.pdf file2.pdf -- merged.pdf
qpdf input.pdf --pages . 1-5 -- pages1-5.pdf
qpdf input.pdf output.pdf --rotate=+90:1
```

**Subscripts/superscripts** — never use Unicode; use reportlab tags:
```python
Paragraph("H<sub>2</sub>O and x<super>2</super>", styles['Normal'])
```

---

## Design Skills — Themes & Canvas

### Theme Factory
Applies one of 10 pre-set visual themes (Ocean Depths, Sunset Boulevard, Forest Canopy, Modern Minimalist, Golden Hour, Arctic Frost, Desert Rose, Tech Innovation, Botanical Garden, Midnight Galaxy) or creates custom themes on the fly.

See full theme palettes and font pairings: [references/design-skills-reference.md](references/design-skills-reference.md)

**Workflow:** Show `theme-showcase.pdf` → user picks theme → read from `themes/` directory → apply colors and fonts consistently.

### Canvas Design
Two-step process: (1) create a Design Philosophy `.md` file naming the movement and articulating the aesthetic, then (2) produce a museum/magazine-quality `.pdf` or `.png` on canvas.

Available fonts, philosophy archetypes, and frontend design guidelines: [references/design-skills-reference.md](references/design-skills-reference.md)

---

## File Type Quick Map

| Need | Tool | Key Dependency |
|------|------|----------------|
| Create .docx | docx-js | `npm install -g docx` |
| Edit .docx | Unpack XML | LibreOffice |
| Create .pptx | PptxGenJS | `npm install -g pptxgenjs` |
| Edit .pptx | Unpack XML | LibreOffice |
| Create .xlsx | openpyxl | Python |
| Analyze .xlsx | pandas | Python |
| Create .pdf | reportlab | Python |
| Process .pdf | pypdf / pdfplumber | Python |
| Apply themes | Theme Factory | 10 presets |
| Art/poster | Canvas Design | reportlab + fonts |

## QA Checklists

See full checklists: [references/qa-checklists.md](references/qa-checklists.md)

**Content:** objective explicit, recommendations actionable, no missing sections.
**Structure:** heading levels consistent, no unbroken text blocks, lists/tables where useful.
**Design:** color and typography consistent, contrast readable, table hierarchy clear.
**Technical:** file opens without corruption, layout stable in common viewers, no placeholder or internal guidance text in output.
