# 📕 PyPDF2

[← Voltar ao Índice](PythonBook.md)

---

## O que é o PyPDF2?

**PyPDF2** é uma biblioteca para manipulação de arquivos PDF. Permite ler, dividir, mesclar, rotacionar páginas, extrair texto e metadados, adicionar marcas d'água e criptografar PDFs.

### Instalação

```bash
pip install pypdf2
```

### Importação

```python
from PyPDF2 import PdfReader, PdfWriter, PdfMerger
```

---

## 1. Lendo PDFs

### 1.1 Informações Básicas

```python
from PyPDF2 import PdfReader

# Abrir PDF
reader = PdfReader("documento.pdf")

# Número de páginas
num_pages = len(reader.pages)
print(f"Páginas: {num_pages}")

# Metadados
metadata = reader.metadata
print(f"Título: {metadata.title}")
print(f"Autor: {metadata.author}")
print(f"Criador: {metadata.creator}")
print(f"Produtor: {metadata.producer}")
```

### 1.2 Extraindo Texto

```python
from PyPDF2 import PdfReader

reader = PdfReader("documento.pdf")

# Texto de uma página específica
page = reader.pages[0]  # primeira página
text = page.extract_text()
print(text)

# Texto de todas as páginas
full_text = ""
for page in reader.pages:
    full_text += page.extract_text() + "\n"

print(full_text)

# Função auxiliar
def extract_all_text(pdf_path: str) -> str:
    """Extract all text from a PDF."""
    reader = PdfReader(pdf_path)
    text = ""
    for page in reader.pages:
        text += page.extract_text() + "\n"
    return text
```

---

## 2. Criando e Modificando PDFs

### 2.1 Copiando Páginas

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("original.pdf")
writer = PdfWriter()

# Copiar todas as páginas
for page in reader.pages:
    writer.add_page(page)

# Salvar
with open("copia.pdf", "wb") as output:
    writer.write(output)
```

### 2.2 Extraindo Páginas Específicas

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("documento.pdf")
writer = PdfWriter()

# Extrair páginas 1, 3 e 5 (índices 0, 2, 4)
pages_to_extract = [0, 2, 4]

for page_num in pages_to_extract:
    writer.add_page(reader.pages[page_num])

with open("paginas_selecionadas.pdf", "wb") as output:
    writer.write(output)
```

### 2.3 Dividindo PDF

```python
from PyPDF2 import PdfReader, PdfWriter

def split_pdf(input_path: str, output_prefix: str) -> list:
    """Split PDF into individual pages."""
    reader = PdfReader(input_path)
    output_files = []
    
    for i, page in enumerate(reader.pages):
        writer = PdfWriter()
        writer.add_page(page)
        
        output_path = f"{output_prefix}_pagina_{i+1}.pdf"
        with open(output_path, "wb") as output:
            writer.write(output)
        
        output_files.append(output_path)
        print(f"Criado: {output_path}")
    
    return output_files

# Uso
split_pdf("documento.pdf", "documento")
```

---

## 3. Mesclando PDFs

### 3.1 Mesclar Dois PDFs

```python
from PyPDF2 import PdfMerger

merger = PdfMerger()

# Adicionar PDFs
merger.append("documento1.pdf")
merger.append("documento2.pdf")

# Salvar resultado
merger.write("mesclado.pdf")
merger.close()
```

### 3.2 Mesclar Múltiplos PDFs

```python
from PyPDF2 import PdfMerger
from pathlib import Path

def merge_pdfs(pdf_list: list, output_path: str) -> None:
    """Merge multiple PDFs into one."""
    merger = PdfMerger()
    
    for pdf in pdf_list:
        merger.append(pdf)
        print(f"Adicionado: {pdf}")
    
    merger.write(output_path)
    merger.close()
    print(f"Resultado: {output_path}")

# Uso
pdfs = ["parte1.pdf", "parte2.pdf", "parte3.pdf"]
merge_pdfs(pdfs, "completo.pdf")

# Mesclar todos os PDFs de uma pasta
def merge_folder(folder: str, output: str) -> None:
    """Merge all PDFs in a folder."""
    pdfs = sorted(Path(folder).glob("*.pdf"))
    merge_pdfs([str(p) for p in pdfs], output)
```

### 3.3 Inserir Páginas em Posição Específica

```python
from PyPDF2 import PdfMerger

merger = PdfMerger()

merger.append("documento_principal.pdf")
merger.merge(2, "pagina_extra.pdf")  # inserir na posição 2

merger.write("resultado.pdf")
merger.close()
```

---

## 4. Rotacionando Páginas

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("documento.pdf")
writer = PdfWriter()

for page in reader.pages:
    # Rotacionar 90 graus no sentido horário
    page.rotate(90)
    writer.add_page(page)

# Outras rotações:
# page.rotate(180)  # 180 graus
# page.rotate(270)  # 270 graus (ou -90)

with open("rotacionado.pdf", "wb") as output:
    writer.write(output)
```

---

## 5. Marca d'água

```python
from PyPDF2 import PdfReader, PdfWriter

def add_watermark(input_pdf: str, watermark_pdf: str, output_pdf: str) -> None:
    """Add watermark to all pages of a PDF."""
    reader = PdfReader(input_pdf)
    watermark = PdfReader(watermark_pdf)
    watermark_page = watermark.pages[0]
    
    writer = PdfWriter()
    
    for page in reader.pages:
        page.merge_page(watermark_page)
        writer.add_page(page)
    
    with open(output_pdf, "wb") as output:
        writer.write(output)

# Uso
# Primeiro crie um PDF com a marca d'água (texto diagonal, logo, etc.)
add_watermark("documento.pdf", "watermark.pdf", "documento_com_marca.pdf")
```

---

## 6. Criptografia e Senhas

### 6.1 Adicionar Senha

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("documento.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

# Adicionar senha
writer.encrypt(
    user_password="senha_leitura",    # senha para abrir
    owner_password="senha_edicao",     # senha para editar
    permissions_flag=0                  # sem permissões extras
)

with open("protegido.pdf", "wb") as output:
    writer.write(output)
```

### 6.2 Remover Senha

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("protegido.pdf")

# Verificar se está criptografado
if reader.is_encrypted:
    reader.decrypt("senha")

writer = PdfWriter()
for page in reader.pages:
    writer.add_page(page)

with open("sem_senha.pdf", "wb") as output:
    writer.write(output)
```

---

## 7. Metadados

### 7.1 Adicionar Metadados

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("documento.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

# Adicionar metadados
writer.add_metadata({
    "/Title": "Meu Documento",
    "/Author": "João Silva",
    "/Subject": "Relatório Anual",
    "/Keywords": "relatório, anual, 2024",
    "/Creator": "Python PyPDF2"
})

with open("com_metadados.pdf", "wb") as output:
    writer.write(output)
```

---

## 8. Exemplos Práticos

### 8.1 Organizador de PDFs

```python
from PyPDF2 import PdfReader, PdfWriter, PdfMerger
from pathlib import Path

class PDFOrganizer:
    """Organize and manipulate PDF files."""
    
    @staticmethod
    def extract_pages(input_pdf: str, pages: list, output_pdf: str) -> None:
        """Extract specific pages from a PDF."""
        reader = PdfReader(input_pdf)
        writer = PdfWriter()
        
        for page_num in pages:
            if 0 <= page_num < len(reader.pages):
                writer.add_page(reader.pages[page_num])
        
        with open(output_pdf, "wb") as f:
            writer.write(f)
    
    @staticmethod
    def merge_pdfs(pdf_list: list, output_pdf: str) -> None:
        """Merge multiple PDFs."""
        merger = PdfMerger()
        for pdf in pdf_list:
            merger.append(pdf)
        merger.write(output_pdf)
        merger.close()
    
    @staticmethod
    def split_by_range(input_pdf: str, ranges: list, output_prefix: str) -> list:
        """Split PDF by page ranges."""
        reader = PdfReader(input_pdf)
        outputs = []
        
        for i, (start, end) in enumerate(ranges):
            writer = PdfWriter()
            for page_num in range(start - 1, min(end, len(reader.pages))):
                writer.add_page(reader.pages[page_num])
            
            output = f"{output_prefix}_{i+1}.pdf"
            with open(output, "wb") as f:
                writer.write(f)
            outputs.append(output)
        
        return outputs
    
    @staticmethod
    def get_info(pdf_path: str) -> dict:
        """Get PDF information."""
        reader = PdfReader(pdf_path)
        return {
            "pages": len(reader.pages),
            "encrypted": reader.is_encrypted,
            "metadata": dict(reader.metadata) if reader.metadata else {}
        }

# Uso
org = PDFOrganizer()

# Extrair páginas 1, 3, 5
org.extract_pages("documento.pdf", [0, 2, 4], "selecionadas.pdf")

# Dividir em partes
org.split_by_range("documento.pdf", [(1, 5), (6, 10), (11, 15)], "parte")

# Informações
info = org.get_info("documento.pdf")
print(info)
```

### 8.2 Processador em Lote

```python
from PyPDF2 import PdfReader, PdfWriter
from pathlib import Path
from typing import Callable

def batch_process(
    input_folder: str,
    output_folder: str,
    processor: Callable
) -> list:
    """Process all PDFs in a folder."""
    input_path = Path(input_folder)
    output_path = Path(output_folder)
    output_path.mkdir(parents=True, exist_ok=True)
    
    processed = []
    
    for pdf_file in input_path.glob("*.pdf"):
        output_file = output_path / pdf_file.name
        try:
            processor(str(pdf_file), str(output_file))
            processed.append(str(output_file))
            print(f"Processado: {pdf_file.name}")
        except Exception as e:
            print(f"Erro em {pdf_file.name}: {e}")
    
    return processed

# Processador: adicionar marca d'água
def add_watermark_processor(input_pdf: str, output_pdf: str) -> None:
    watermark = PdfReader("watermark.pdf").pages[0]
    reader = PdfReader(input_pdf)
    writer = PdfWriter()
    
    for page in reader.pages:
        page.merge_page(watermark)
        writer.add_page(page)
    
    with open(output_pdf, "wb") as f:
        writer.write(f)

# Uso
batch_process("documentos/", "documentos_processados/", add_watermark_processor)
```

### 8.3 Extrator de Texto

```python
from PyPDF2 import PdfReader
from pathlib import Path

def extract_text_from_pdfs(folder: str, output_file: str) -> None:
    """Extract text from all PDFs in a folder."""
    folder_path = Path(folder)
    
    with open(output_file, "w", encoding="utf-8") as out:
        for pdf_file in sorted(folder_path.glob("*.pdf")):
            out.write(f"\n{'='*50}\n")
            out.write(f"Arquivo: {pdf_file.name}\n")
            out.write(f"{'='*50}\n\n")
            
            try:
                reader = PdfReader(pdf_file)
                for i, page in enumerate(reader.pages):
                    out.write(f"--- Página {i+1} ---\n")
                    out.write(page.extract_text())
                    out.write("\n\n")
            except Exception as e:
                out.write(f"Erro: {e}\n")
    
    print(f"Texto extraído para: {output_file}")

# Uso
extract_text_from_pdfs("documentos/", "todos_textos.txt")
```

---

## 9. Referência Rápida

| Operação | Código |
|----------|--------|
| Ler PDF | `PdfReader("file.pdf")` |
| Criar writer | `PdfWriter()` |
| Número de páginas | `len(reader.pages)` |
| Extrair texto | `page.extract_text()` |
| Adicionar página | `writer.add_page(page)` |
| Salvar PDF | `writer.write(file)` |
| Mesclar PDFs | `PdfMerger().append()` |
| Rotacionar | `page.rotate(90)` |
| Criptografar | `writer.encrypt("senha")` |
| Metadados | `reader.metadata` |

---

## Referências

- [Documentação Oficial](https://pypdf2.readthedocs.io/)
- [GitHub PyPDF2](https://github.com/py-pdf/pypdf)

---

[← docx2pdf](docx2pdf.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: pywin32 →](pywin32.md)

