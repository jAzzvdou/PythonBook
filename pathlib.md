# 📁 pathlib

[← Voltar ao Índice](PythonBook.md)

---

## O que é o pathlib?

**pathlib** é um módulo da biblioteca padrão do Python que oferece uma abordagem orientada a objetos para manipulação de caminhos de arquivos e diretórios. É mais moderno e elegante que o módulo `os.path`.

### Por que usar pathlib?

- **Orientado a objetos**: Caminhos são objetos com métodos
- **Multiplataforma**: Funciona em Windows, Linux e macOS
- **Operadores**: Use `/` para concatenar caminhos
- **Métodos intuitivos**: `.exists()`, `.is_file()`, `.read_text()`
- **Padrão**: Incluído no Python 3.4+

### Importação

```python
from pathlib import Path
```

---

## 1. Criando Objetos Path

```python
from pathlib import Path

# Caminho a partir de string
path = Path("minha_pasta/arquivo.txt")

# Caminho absoluto
path = Path("/home/user/documentos")
path = Path("C:/Users/User/Documents")  # Windows

# Diretório atual
current = Path(".")
current = Path.cwd()

# Diretório home do usuário
home = Path.home()
print(home)  # /home/username ou C:\Users\Username

# Concatenar caminhos com /
path = Path.home() / "documentos" / "arquivo.txt"
print(path)  # /home/username/documentos/arquivo.txt
```

---

## 2. Componentes do Caminho

```python
from pathlib import Path

path = Path("/home/user/documentos/relatorio.pdf")

# Nome do arquivo
print(path.name)       # relatorio.pdf

# Nome sem extensão
print(path.stem)       # relatorio

# Extensão
print(path.suffix)     # .pdf

# Todas as extensões (ex: arquivo.tar.gz)
path2 = Path("arquivo.tar.gz")
print(path2.suffixes)  # ['.tar', '.gz']

# Diretório pai
print(path.parent)     # /home/user/documentos

# Todos os pais
for parent in path.parents:
    print(parent)
# /home/user/documentos
# /home/user
# /home
# /

# Partes do caminho
print(path.parts)      # ('/', 'home', 'user', 'documentos', 'relatorio.pdf')

# Âncora (raiz)
print(path.anchor)     # /

# Drive (Windows)
win_path = Path("C:/Users/User/file.txt")
print(win_path.drive)  # C:
```

---

## 3. Modificando Caminhos

```python
from pathlib import Path

path = Path("/home/user/docs/report.txt")

# Trocar nome
new_path = path.with_name("novo_arquivo.txt")
print(new_path)  # /home/user/docs/novo_arquivo.txt

# Trocar extensão
new_path = path.with_suffix(".pdf")
print(new_path)  # /home/user/docs/report.pdf

# Trocar stem (nome sem extensão)
new_path = path.with_stem("relatorio")
print(new_path)  # /home/user/docs/relatorio.txt

# Caminho absoluto
rel_path = Path("arquivo.txt")
abs_path = rel_path.resolve()
print(abs_path)  # /current/working/directory/arquivo.txt

# Caminho relativo
path1 = Path("/home/user/docs")
path2 = Path("/home/user/images")
rel = path2.relative_to(Path("/home/user"))
print(rel)  # images
```

---

## 4. Verificações

```python
from pathlib import Path

path = Path("meu_arquivo.txt")

# Existe?
print(path.exists())      # True/False

# É arquivo?
print(path.is_file())     # True/False

# É diretório?
print(path.is_dir())      # True/False

# É link simbólico?
print(path.is_symlink())  # True/False

# É absoluto?
print(path.is_absolute()) # True/False

# É relativo?
print(not path.is_absolute())  # True/False

# Tem permissão de leitura/escrita/execução?
# (use os.access para verificações mais detalhadas)
```

---

## 5. Listando Diretórios

```python
from pathlib import Path

folder = Path(".")

# Listar conteúdo (não recursivo)
for item in folder.iterdir():
    print(item)

# Apenas arquivos
for item in folder.iterdir():
    if item.is_file():
        print(f"Arquivo: {item.name}")

# Apenas diretórios
for item in folder.iterdir():
    if item.is_dir():
        print(f"Pasta: {item.name}")

# Glob - buscar por padrão
# Todos os arquivos .txt
for txt_file in folder.glob("*.txt"):
    print(txt_file)

# Todos os arquivos Python
for py_file in folder.glob("*.py"):
    print(py_file)

# Glob recursivo (todas as subpastas)
for py_file in folder.glob("**/*.py"):
    print(py_file)

# Ou usar rglob (recursive glob)
for py_file in folder.rglob("*.py"):
    print(py_file)

# Padrões mais complexos
folder.glob("data_*.csv")         # data_2024.csv, data_backup.csv
folder.glob("[0-9]*.txt")         # arquivos começando com número
folder.glob("**/*.{jpg,png}")     # imagens em subpastas
```

---

## 6. Operações com Arquivos

### 6.1 Leitura e Escrita

```python
from pathlib import Path

path = Path("arquivo.txt")

# Escrever texto
path.write_text("Conteúdo do arquivo", encoding="utf-8")

# Ler texto
content = path.read_text(encoding="utf-8")
print(content)

# Escrever bytes
path.write_bytes(b"Dados binarios")

# Ler bytes
data = path.read_bytes()

# Append (adicionar ao final)
with path.open("a", encoding="utf-8") as f:
    f.write("\nNova linha")

# Ler linhas
lines = path.read_text().splitlines()
for line in lines:
    print(line)
```

### 6.2 Criar e Remover

```python
from pathlib import Path

# Criar arquivo vazio
path = Path("novo_arquivo.txt")
path.touch()  # cria se não existir

# Criar diretório
folder = Path("nova_pasta")
folder.mkdir()  # erro se já existir

# Criar diretório (sem erro se existir)
folder.mkdir(exist_ok=True)

# Criar diretórios aninhados
nested = Path("pasta1/pasta2/pasta3")
nested.mkdir(parents=True, exist_ok=True)

# Remover arquivo
path.unlink()  # erro se não existir
path.unlink(missing_ok=True)  # sem erro

# Remover diretório vazio
folder.rmdir()

# Remover diretório com conteúdo (use shutil)
import shutil
shutil.rmtree(folder)
```

### 6.3 Copiar e Mover

```python
from pathlib import Path
import shutil

source = Path("origem.txt")
dest = Path("destino.txt")

# Copiar arquivo
shutil.copy(source, dest)

# Copiar preservando metadados
shutil.copy2(source, dest)

# Copiar diretório
shutil.copytree(Path("pasta_origem"), Path("pasta_destino"))

# Mover/Renomear
source.rename(dest)

# Mover para outro diretório
source.rename(Path("outra_pasta") / source.name)

# Usar shutil.move para mover entre filesystems
shutil.move(str(source), str(dest))
```

---

## 7. Informações do Arquivo

```python
from pathlib import Path
from datetime import datetime

path = Path("arquivo.txt")

# Estatísticas do arquivo
stat = path.stat()

# Tamanho em bytes
print(f"Tamanho: {stat.st_size} bytes")

# Data de modificação
mtime = datetime.fromtimestamp(stat.st_mtime)
print(f"Modificado em: {mtime}")

# Data de acesso
atime = datetime.fromtimestamp(stat.st_atime)
print(f"Acessado em: {atime}")

# Data de criação (Windows) / mudança de metadados (Unix)
ctime = datetime.fromtimestamp(stat.st_ctime)
print(f"Criado em: {ctime}")

# Função auxiliar para tamanho legível
def format_size(size: int) -> str:
    """Format file size in human readable format."""
    for unit in ["B", "KB", "MB", "GB", "TB"]:
        if size < 1024:
            return f"{size:.1f} {unit}"
        size /= 1024
    return f"{size:.1f} PB"

print(format_size(path.stat().st_size))
```

---

## 8. Exemplos Práticos

### 8.1 Organizar Arquivos por Extensão

```python
from pathlib import Path
from collections import defaultdict

def organize_by_extension(folder: Path) -> None:
    """Organize files into subfolders by extension."""
    if not folder.is_dir():
        raise ValueError(f"{folder} is not a directory")
    
    for file in folder.iterdir():
        if file.is_file():
            ext = file.suffix.lower() or "no_extension"
            ext_folder = folder / ext.lstrip(".")
            ext_folder.mkdir(exist_ok=True)
            
            dest = ext_folder / file.name
            file.rename(dest)
            print(f"Moved: {file.name} -> {ext_folder.name}/")

# Uso
organize_by_extension(Path("downloads"))
```

### 8.2 Buscar Arquivos Grandes

```python
from pathlib import Path
from typing import List, Tuple

def find_large_files(
    folder: Path, 
    min_size_mb: float = 100
) -> List[Tuple[Path, float]]:
    """Find files larger than min_size_mb."""
    min_size_bytes = min_size_mb * 1024 * 1024
    large_files = []
    
    for file in folder.rglob("*"):
        if file.is_file():
            size = file.stat().st_size
            if size >= min_size_bytes:
                size_mb = size / (1024 * 1024)
                large_files.append((file, size_mb))
    
    return sorted(large_files, key=lambda x: x[1], reverse=True)

# Uso
large = find_large_files(Path.home() / "Downloads", min_size_mb=50)
for file, size in large[:10]:
    print(f"{file.name}: {size:.1f} MB")
```

### 8.3 Backup de Arquivos

```python
from pathlib import Path
from datetime import datetime
import shutil

def backup_folder(source: Path, backup_dir: Path) -> Path:
    """Create a timestamped backup of a folder."""
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_name = f"{source.name}_backup_{timestamp}"
    backup_path = backup_dir / backup_name
    
    shutil.copytree(source, backup_path)
    print(f"Backup created: {backup_path}")
    
    return backup_path

# Uso
backup_folder(
    Path("projeto"),
    Path("backups")
)
```

### 8.4 Listar Estrutura de Diretório

```python
from pathlib import Path

def print_tree(folder: Path, prefix: str = "") -> None:
    """Print directory tree structure."""
    items = sorted(folder.iterdir(), key=lambda x: (x.is_file(), x.name))
    
    for i, item in enumerate(items):
        is_last = i == len(items) - 1
        connector = "└── " if is_last else "├── "
        
        print(f"{prefix}{connector}{item.name}")
        
        if item.is_dir():
            extension = "    " if is_last else "│   "
            print_tree(item, prefix + extension)

# Uso
print_tree(Path("."))
```

### 8.5 Encontrar Arquivos Duplicados (por nome)

```python
from pathlib import Path
from collections import defaultdict
from typing import Dict, List

def find_duplicates(folder: Path) -> Dict[str, List[Path]]:
    """Find files with duplicate names."""
    files_by_name: Dict[str, List[Path]] = defaultdict(list)
    
    for file in folder.rglob("*"):
        if file.is_file():
            files_by_name[file.name].append(file)
    
    # Retornar apenas duplicados
    return {name: paths for name, paths in files_by_name.items() if len(paths) > 1}

# Uso
duplicates = find_duplicates(Path.home() / "Documents")
for name, paths in duplicates.items():
    print(f"\n{name}:")
    for path in paths:
        print(f"  - {path}")
```

---

## 9. Comparação: pathlib vs os.path

```python
# ========== os.path ==========
import os

# Concatenar
path = os.path.join("/home", "user", "file.txt")

# Nome do arquivo
name = os.path.basename("/home/user/file.txt")

# Diretório
dirname = os.path.dirname("/home/user/file.txt")

# Existe?
exists = os.path.exists("/home/user/file.txt")

# Absoluto
abs_path = os.path.abspath("file.txt")


# ========== pathlib ==========
from pathlib import Path

# Concatenar
path = Path("/home") / "user" / "file.txt"

# Nome do arquivo
name = Path("/home/user/file.txt").name

# Diretório
dirname = Path("/home/user/file.txt").parent

# Existe?
exists = Path("/home/user/file.txt").exists()

# Absoluto
abs_path = Path("file.txt").resolve()
```

---

## 10. Referência Rápida

| Operação | Código |
|----------|--------|
| Criar Path | `Path("caminho")` |
| Diretório atual | `Path.cwd()` |
| Home do usuário | `Path.home()` |
| Concatenar | `path / "subpasta"` |
| Nome do arquivo | `path.name` |
| Extensão | `path.suffix` |
| Diretório pai | `path.parent` |
| Existe? | `path.exists()` |
| É arquivo? | `path.is_file()` |
| É diretório? | `path.is_dir()` |
| Listar diretório | `path.iterdir()` |
| Buscar padrão | `path.glob("*.txt")` |
| Buscar recursivo | `path.rglob("*.txt")` |
| Ler texto | `path.read_text()` |
| Escrever texto | `path.write_text("...")` |
| Criar diretório | `path.mkdir()` |
| Remover arquivo | `path.unlink()` |
| Trocar extensão | `path.with_suffix(".pdf")` |
| Caminho absoluto | `path.resolve()` |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/pathlib.html)
- [PEP 428 - pathlib](https://peps.python.org/pep-0428/)

---

[← Arrow](Arrow.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: docx →](docx.md)

