# 📑 docx2pdf

[← Voltar ao Índice](PythonBook.md)

---

## O que é o docx2pdf?

**docx2pdf** é uma biblioteca simples para converter documentos Word (.docx) para PDF. Utiliza o Microsoft Word (Windows) ou LibreOffice (macOS/Linux) para fazer a conversão.

### Requisitos

- **Windows**: Microsoft Word instalado
- **macOS**: Microsoft Word ou LibreOffice
- **Linux**: LibreOffice

### Instalação

```bash
pip install docx2pdf
```

---

## 1. Uso Básico

### 1.1 Converter um Arquivo

```python
from docx2pdf import convert

# Converter arquivo específico
convert("documento.docx")  # gera documento.pdf

# Especificar nome do output
convert("documento.docx", "saida.pdf")
```

### 1.2 Converter Pasta Inteira

```python
from docx2pdf import convert

# Converter todos os .docx de uma pasta
convert("pasta_origem/")  # PDFs na mesma pasta

# Especificar pasta de destino
convert("pasta_origem/", "pasta_destino/")
```

---

## 2. Uso via Linha de Comando

```bash
# Converter arquivo
docx2pdf documento.docx

# Converter com nome específico
docx2pdf documento.docx saida.pdf

# Converter pasta
docx2pdf pasta_origem/

# Converter pasta para outra pasta
docx2pdf pasta_origem/ pasta_destino/
```

---

## 3. Exemplos Práticos

### 3.1 Converter Múltiplos Arquivos

```python
from docx2pdf import convert
from pathlib import Path

def convert_all_docx(input_folder: str, output_folder: str = None) -> list:
    """Convert all .docx files in a folder to PDF."""
    input_path = Path(input_folder)
    output_path = Path(output_folder) if output_folder else input_path
    
    output_path.mkdir(parents=True, exist_ok=True)
    
    converted = []
    for docx_file in input_path.glob("*.docx"):
        pdf_file = output_path / f"{docx_file.stem}.pdf"
        convert(str(docx_file), str(pdf_file))
        converted.append(pdf_file)
        print(f"Convertido: {docx_file.name} -> {pdf_file.name}")
    
    return converted

# Uso
convert_all_docx("documentos/", "pdfs/")
```

### 3.2 Pipeline: Gerar Word e Converter para PDF

```python
from docxtpl import DocxTemplate
from docx2pdf import convert
from pathlib import Path
import os

def generate_and_convert(template: str, data: dict, output_name: str) -> str:
    """Generate Word from template and convert to PDF."""
    # Gerar Word
    doc = DocxTemplate(template)
    doc.render(data)
    
    docx_path = f"{output_name}.docx"
    pdf_path = f"{output_name}.pdf"
    
    doc.save(docx_path)
    print(f"Word gerado: {docx_path}")
    
    # Converter para PDF
    convert(docx_path, pdf_path)
    print(f"PDF gerado: {pdf_path}")
    
    # Opcional: remover o .docx
    # os.remove(docx_path)
    
    return pdf_path

# Uso
data = {
    "nome": "João Silva",
    "data": "15/01/2024",
    "valor": "R$ 1.500,00"
}

pdf = generate_and_convert("template.docx", data, "contrato_joao")
```

### 3.3 Conversão em Lote com Progresso

```python
from docx2pdf import convert
from pathlib import Path
from tqdm import tqdm  # pip install tqdm

def batch_convert_with_progress(input_folder: str, output_folder: str) -> None:
    """Convert all .docx files with progress bar."""
    input_path = Path(input_folder)
    output_path = Path(output_folder)
    output_path.mkdir(parents=True, exist_ok=True)
    
    docx_files = list(input_path.glob("*.docx"))
    
    for docx_file in tqdm(docx_files, desc="Convertendo"):
        pdf_file = output_path / f"{docx_file.stem}.pdf"
        try:
            convert(str(docx_file), str(pdf_file))
        except Exception as e:
            print(f"\nErro em {docx_file.name}: {e}")

# Uso
batch_convert_with_progress("documentos/", "pdfs/")
```

---

## 4. Tratamento de Erros

```python
from docx2pdf import convert
from pathlib import Path

def safe_convert(docx_path: str, pdf_path: str = None) -> bool:
    """Convert with error handling."""
    try:
        if not Path(docx_path).exists():
            print(f"Arquivo não encontrado: {docx_path}")
            return False
        
        convert(docx_path, pdf_path)
        return True
    
    except Exception as e:
        print(f"Erro na conversão: {e}")
        return False

# Uso
if safe_convert("documento.docx", "documento.pdf"):
    print("Conversão concluída!")
else:
    print("Falha na conversão")
```

---

## 5. Alternativa: LibreOffice (Multiplataforma)

Se precisar de uma solução que não dependa do Word:

```python
import subprocess
from pathlib import Path

def convert_with_libreoffice(docx_path: str, output_folder: str = ".") -> str:
    """Convert using LibreOffice (works on all platforms)."""
    # LibreOffice command
    # Windows: "C:/Program Files/LibreOffice/program/soffice.exe"
    # Linux/macOS: "libreoffice" ou "soffice"
    
    cmd = [
        "libreoffice",
        "--headless",
        "--convert-to", "pdf",
        "--outdir", output_folder,
        docx_path
    ]
    
    subprocess.run(cmd, check=True)
    
    pdf_name = Path(docx_path).stem + ".pdf"
    return str(Path(output_folder) / pdf_name)

# Uso
pdf = convert_with_libreoffice("documento.docx", "pdfs/")
```

---

## 6. Referência Rápida

| Operação | Código |
|----------|--------|
| Converter arquivo | `convert("doc.docx")` |
| Com nome específico | `convert("doc.docx", "out.pdf")` |
| Converter pasta | `convert("pasta/")` |
| Pasta para pasta | `convert("origem/", "destino/")` |
| CLI | `docx2pdf documento.docx` |

---

## Referências

- [GitHub - docx2pdf](https://github.com/AlJohri/docx2pdf)

---

[← docxtpl](docxtpl.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: pyPDF2 →](pyPDF2.md)

