# 📄 python-docx

[← Voltar ao Índice](PythonBook.md)

---

## O que é o python-docx?

**python-docx** é uma biblioteca para criar e manipular documentos Microsoft Word (.docx). Permite criar documentos do zero, modificar existentes, adicionar parágrafos, tabelas, imagens e formatação.

### Instalação

```bash
pip install python-docx
```

### Importação

```python
from docx import Document
from docx.shared import Inches, Pt, Cm, Rgb
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.style import WD_STYLE_TYPE
```

---

## 1. Criando Documento

```python
from docx import Document

# Criar documento vazio
doc = Document()

# Adicionar parágrafo
doc.add_paragraph("Olá, mundo!")

# Salvar
doc.save("meu_documento.docx")

# Abrir documento existente
doc = Document("documento_existente.docx")
```

---

## 2. Parágrafos e Texto

### 2.1 Adicionando Parágrafos

```python
from docx import Document

doc = Document()

# Parágrafo simples
doc.add_paragraph("Este é um parágrafo simples.")

# Parágrafo com estilo
doc.add_paragraph("Texto em destaque", style="Intense Quote")

# Múltiplos parágrafos
paragraphs = [
    "Primeiro parágrafo.",
    "Segundo parágrafo.",
    "Terceiro parágrafo."
]
for text in paragraphs:
    doc.add_paragraph(text)

doc.save("paragrafos.docx")
```

### 2.2 Formatação de Texto

```python
from docx import Document
from docx.shared import Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()

# Parágrafo com formatação
para = doc.add_paragraph()

# Adicionar runs (trechos de texto)
run1 = para.add_run("Texto normal, ")
run2 = para.add_run("texto em negrito, ")
run2.bold = True
run3 = para.add_run("texto em itálico, ")
run3.italic = True
run4 = para.add_run("texto sublinhado.")
run4.underline = True

# Tamanho da fonte
para2 = doc.add_paragraph()
run = para2.add_run("Texto grande")
run.font.size = Pt(24)

# Cor do texto
run.font.color.rgb = RGBColor(255, 0, 0)  # Vermelho

# Fonte específica
run.font.name = "Arial"

# Alinhamento do parágrafo
para3 = doc.add_paragraph("Texto centralizado")
para3.alignment = WD_ALIGN_PARAGRAPH.CENTER

# Outros alinhamentos:
# WD_ALIGN_PARAGRAPH.LEFT
# WD_ALIGN_PARAGRAPH.RIGHT
# WD_ALIGN_PARAGRAPH.JUSTIFY

doc.save("formatacao.docx")
```

### 2.3 Listas

```python
from docx import Document

doc = Document()

# Lista com marcadores (bullet)
doc.add_paragraph("Item 1", style="List Bullet")
doc.add_paragraph("Item 2", style="List Bullet")
doc.add_paragraph("Item 3", style="List Bullet")

# Lista numerada
doc.add_paragraph("Primeiro", style="List Number")
doc.add_paragraph("Segundo", style="List Number")
doc.add_paragraph("Terceiro", style="List Number")

doc.save("listas.docx")
```

---

## 3. Cabeçalhos

```python
from docx import Document

doc = Document()

# Cabeçalhos de diferentes níveis
doc.add_heading("Título Principal", level=0)
doc.add_heading("Capítulo 1", level=1)
doc.add_paragraph("Conteúdo do capítulo 1...")

doc.add_heading("Seção 1.1", level=2)
doc.add_paragraph("Conteúdo da seção...")

doc.add_heading("Subseção 1.1.1", level=3)
doc.add_paragraph("Conteúdo da subseção...")

doc.add_heading("Capítulo 2", level=1)
doc.add_paragraph("Conteúdo do capítulo 2...")

doc.save("cabecalhos.docx")
```

---

## 4. Tabelas

### 4.1 Criando Tabelas

```python
from docx import Document
from docx.shared import Inches, Cm

doc = Document()

# Criar tabela 3x3
table = doc.add_table(rows=3, cols=3)

# Preencher células
for i, row in enumerate(table.rows):
    for j, cell in enumerate(row.cells):
        cell.text = f"Linha {i+1}, Coluna {j+1}"

doc.save("tabela_simples.docx")
```

### 4.2 Tabela com Dados

```python
from docx import Document

doc = Document()

# Dados
headers = ["Nome", "Idade", "Cidade"]
data = [
    ["Ana", "25", "São Paulo"],
    ["Bob", "30", "Rio de Janeiro"],
    ["Carol", "28", "Belo Horizonte"]
]

# Criar tabela
table = doc.add_table(rows=1, cols=len(headers))
table.style = "Table Grid"

# Adicionar cabeçalho
header_row = table.rows[0]
for i, header in enumerate(headers):
    header_row.cells[i].text = header

# Adicionar dados
for row_data in data:
    row = table.add_row()
    for i, value in enumerate(row_data):
        row.cells[i].text = value

doc.save("tabela_dados.docx")
```

### 4.3 Formatação de Tabela

```python
from docx import Document
from docx.shared import Pt, Inches
from docx.enum.table import WD_TABLE_ALIGNMENT

doc = Document()

table = doc.add_table(rows=3, cols=3)
table.style = "Table Grid"

# Largura das colunas
for row in table.rows:
    row.cells[0].width = Inches(2)
    row.cells[1].width = Inches(1.5)
    row.cells[2].width = Inches(1.5)

# Alinhamento da tabela
table.alignment = WD_TABLE_ALIGNMENT.CENTER

# Formatação de célula específica
cell = table.cell(0, 0)
cell.text = "Célula formatada"
run = cell.paragraphs[0].runs[0]
run.bold = True
run.font.size = Pt(14)

doc.save("tabela_formatada.docx")
```

---

## 5. Imagens

```python
from docx import Document
from docx.shared import Inches, Cm

doc = Document()

# Adicionar imagem
doc.add_paragraph("Imagem abaixo:")
doc.add_picture("imagem.png", width=Inches(4))

# Imagem com altura específica
doc.add_picture("foto.jpg", height=Cm(5))

# Imagem centralizada
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc.add_paragraph("Imagem centralizada:")
para = doc.add_paragraph()
para.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = para.add_run()
run.add_picture("logo.png", width=Inches(2))

doc.save("com_imagens.docx")
```

---

## 6. Quebras de Página e Seção

```python
from docx import Document
from docx.enum.section import WD_ORIENT

doc = Document()

doc.add_heading("Página 1", level=1)
doc.add_paragraph("Conteúdo da página 1...")

# Quebra de página
doc.add_page_break()

doc.add_heading("Página 2", level=1)
doc.add_paragraph("Conteúdo da página 2...")

# Nova seção (com configurações diferentes)
new_section = doc.add_section()

# Orientação paisagem
new_section.orientation = WD_ORIENT.LANDSCAPE
new_section.page_width, new_section.page_height = new_section.page_height, new_section.page_width

doc.add_heading("Página em Paisagem", level=1)

doc.save("quebras.docx")
```

---

## 7. Cabeçalho e Rodapé

```python
from docx import Document
from docx.shared import Pt
from docx.enum.text import WD_ALIGN_PARAGRAPH

doc = Document()

# Acessar seção
section = doc.sections[0]

# Cabeçalho
header = section.header
header_para = header.paragraphs[0]
header_para.text = "Meu Documento - Cabeçalho"
header_para.alignment = WD_ALIGN_PARAGRAPH.CENTER

# Rodapé
footer = section.footer
footer_para = footer.paragraphs[0]
footer_para.text = "Página"
footer_para.alignment = WD_ALIGN_PARAGRAPH.CENTER

# Conteúdo
doc.add_heading("Título", level=1)
doc.add_paragraph("Conteúdo do documento...")

doc.save("cabecalho_rodape.docx")
```

---

## 8. Lendo Documentos

```python
from docx import Document

# Abrir documento
doc = Document("documento.docx")

# Ler parágrafos
for para in doc.paragraphs:
    print(para.text)

# Ler tabelas
for table in doc.tables:
    for row in table.rows:
        for cell in row.cells:
            print(cell.text, end=" | ")
        print()

# Contar elementos
print(f"Parágrafos: {len(doc.paragraphs)}")
print(f"Tabelas: {len(doc.tables)}")
print(f"Seções: {len(doc.sections)}")
```

---

## 9. Exemplo Completo: Relatório

```python
from docx import Document
from docx.shared import Inches, Pt, Cm
from docx.enum.text import WD_ALIGN_PARAGRAPH
from datetime import datetime

def create_report(title: str, data: list, filename: str) -> None:
    """Create a formatted report document."""
    doc = Document()
    
    # Título
    heading = doc.add_heading(title, level=0)
    heading.alignment = WD_ALIGN_PARAGRAPH.CENTER
    
    # Data
    date_para = doc.add_paragraph()
    date_para.alignment = WD_ALIGN_PARAGRAPH.CENTER
    run = date_para.add_run(f"Gerado em: {datetime.now().strftime('%d/%m/%Y %H:%M')}")
    run.font.size = Pt(10)
    run.italic = True
    
    doc.add_paragraph()  # Espaço
    
    # Introdução
    doc.add_heading("Introdução", level=1)
    doc.add_paragraph(
        "Este relatório apresenta os dados coletados durante o período de análise. "
        "Os resultados estão organizados em tabelas para facilitar a visualização."
    )
    
    # Tabela de dados
    doc.add_heading("Dados", level=1)
    
    if data:
        headers = list(data[0].keys())
        table = doc.add_table(rows=1, cols=len(headers))
        table.style = "Table Grid"
        
        # Cabeçalho
        header_row = table.rows[0]
        for i, header in enumerate(headers):
            cell = header_row.cells[i]
            cell.text = header
            run = cell.paragraphs[0].runs[0]
            run.bold = True
        
        # Dados
        for row_data in data:
            row = table.add_row()
            for i, header in enumerate(headers):
                row.cells[i].text = str(row_data[header])
    
    # Conclusão
    doc.add_heading("Conclusão", level=1)
    doc.add_paragraph(
        "Os dados apresentados demonstram os resultados obtidos. "
        "Para mais informações, consulte os anexos."
    )
    
    # Rodapé
    section = doc.sections[0]
    footer = section.footer
    footer_para = footer.paragraphs[0]
    footer_para.text = "Documento confidencial"
    footer_para.alignment = WD_ALIGN_PARAGRAPH.CENTER
    
    doc.save(filename)
    print(f"Relatório salvo: {filename}")

# Uso
data = [
    {"Nome": "Produto A", "Vendas": 150, "Receita": "R$ 15.000"},
    {"Nome": "Produto B", "Vendas": 200, "Receita": "R$ 30.000"},
    {"Nome": "Produto C", "Vendas": 100, "Receita": "R$ 8.000"},
]

create_report("Relatório de Vendas", data, "relatorio.docx")
```

---

## 10. Referência Rápida

| Operação | Código |
|----------|--------|
| Criar documento | `Document()` |
| Abrir documento | `Document("arquivo.docx")` |
| Salvar | `doc.save("arquivo.docx")` |
| Adicionar parágrafo | `doc.add_paragraph("texto")` |
| Adicionar cabeçalho | `doc.add_heading("título", level=1)` |
| Adicionar tabela | `doc.add_table(rows=3, cols=3)` |
| Adicionar imagem | `doc.add_picture("img.png")` |
| Quebra de página | `doc.add_page_break()` |
| Negrito | `run.bold = True` |
| Itálico | `run.italic = True` |
| Tamanho fonte | `run.font.size = Pt(12)` |

---

## Referências

- [Documentação Oficial](https://python-docx.readthedocs.io/)

---

[← pathlib](pathlib.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: docxtpl →](docxtpl.md)

