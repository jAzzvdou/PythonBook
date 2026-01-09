# 💻 os

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo os?

O módulo **os** fornece uma interface para interagir com o sistema operacional. Permite manipular arquivos, diretórios, variáveis de ambiente e executar comandos do sistema.

### Importação

```python
import os
```

---

## 1. Informações do Sistema

```python
import os

# Nome do sistema operacional
print(os.name)  # 'nt' (Windows) ou 'posix' (Linux/Mac)

# Informações detalhadas (Linux/Mac)
if hasattr(os, 'uname'):
    print(os.uname())

# Variáveis de ambiente
print(os.environ)  # dicionário com todas as variáveis
print(os.environ.get("PATH"))
print(os.getenv("HOME", "default"))  # com valor padrão

# Definir variável de ambiente
os.environ["MINHA_VAR"] = "valor"

# Usuário atual
print(os.getlogin())

# ID do processo atual
print(os.getpid())
```

---

## 2. Diretórios

### 2.1 Navegação

```python
import os

# Diretório atual
print(os.getcwd())  # /home/user/projeto

# Mudar diretório
os.chdir("/home/user/outro")
print(os.getcwd())  # /home/user/outro

# Diretório home do usuário
print(os.path.expanduser("~"))  # /home/user
```

### 2.2 Criar e Remover

```python
import os

# Criar diretório
os.mkdir("nova_pasta")

# Criar diretórios aninhados
os.makedirs("pasta1/pasta2/pasta3", exist_ok=True)

# Remover diretório vazio
os.rmdir("nova_pasta")

# Remover diretórios aninhados vazios
os.removedirs("pasta1/pasta2/pasta3")

# Remover diretório com conteúdo (use shutil)
import shutil
shutil.rmtree("pasta_com_arquivos")
```

### 2.3 Listar Conteúdo

```python
import os

# Listar diretório
contents = os.listdir(".")
for item in contents:
    print(item)

# Listar com caminhos completos
folder = "/home/user"
for item in os.listdir(folder):
    full_path = os.path.join(folder, item)
    if os.path.isfile(full_path):
        print(f"Arquivo: {item}")
    elif os.path.isdir(full_path):
        print(f"Pasta: {item}")
```

### 2.4 Percorrer Árvore (walk)

```python
import os

# Percorrer todos os diretórios e arquivos
for root, dirs, files in os.walk("."):
    print(f"\nDiretório: {root}")
    print(f"  Subpastas: {dirs}")
    print(f"  Arquivos: {files}")

# Exemplo prático: encontrar todos os arquivos .py
for root, dirs, files in os.walk("."):
    for file in files:
        if file.endswith(".py"):
            print(os.path.join(root, file))
```

---

## 3. Arquivos

### 3.1 Operações Básicas

```python
import os

# Renomear arquivo/pasta
os.rename("antigo.txt", "novo.txt")

# Mover arquivo (renomeando caminho)
os.rename("arquivo.txt", "pasta/arquivo.txt")

# Remover arquivo
os.remove("arquivo.txt")

# Verificar se existe
print(os.path.exists("arquivo.txt"))

# Copiar arquivo (use shutil)
import shutil
shutil.copy("origem.txt", "destino.txt")
shutil.copy2("origem.txt", "destino.txt")  # preserva metadados
```

### 3.2 Informações do Arquivo

```python
import os
from datetime import datetime

path = "arquivo.txt"

# Tamanho em bytes
size = os.path.getsize(path)
print(f"Tamanho: {size} bytes")

# Data de modificação
mtime = os.path.getmtime(path)
print(f"Modificado: {datetime.fromtimestamp(mtime)}")

# Data de acesso
atime = os.path.getatime(path)
print(f"Acessado: {datetime.fromtimestamp(atime)}")

# Estatísticas completas
stat = os.stat(path)
print(f"Tamanho: {stat.st_size}")
print(f"Modificado: {stat.st_mtime}")
print(f"Criado: {stat.st_ctime}")
```

---

## 4. Caminhos (os.path)

```python
import os

path = "/home/user/documentos/arquivo.txt"

# Juntar caminhos (multiplataforma)
full_path = os.path.join("pasta", "subpasta", "arquivo.txt")
print(full_path)  # pasta/subpasta/arquivo.txt

# Separar diretório e arquivo
dirname = os.path.dirname(path)   # /home/user/documentos
basename = os.path.basename(path)  # arquivo.txt
print(dirname, basename)

# Separar nome e extensão
name, ext = os.path.splitext("arquivo.txt")
print(name, ext)  # arquivo .txt

# Caminho absoluto
abs_path = os.path.abspath("arquivo.txt")
print(abs_path)

# Verificações
print(os.path.exists(path))    # existe?
print(os.path.isfile(path))    # é arquivo?
print(os.path.isdir(path))     # é diretório?
print(os.path.isabs(path))     # é absoluto?

# Normalizar caminho
messy = "pasta//subpasta/../arquivo.txt"
clean = os.path.normpath(messy)
print(clean)  # pasta/arquivo.txt

# Caminho relativo
rel = os.path.relpath("/home/user/docs", "/home/user")
print(rel)  # docs
```

---

## 5. Executando Comandos

```python
import os
import subprocess

# Executar comando simples (retorna código de saída)
exit_code = os.system("dir" if os.name == "nt" else "ls")

# Usar subprocess (recomendado)
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
print(result.returncode)

# Executar e capturar saída
result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True
)
print(result.stdout.strip())
```

---

## 6. Exemplos Práticos

### 6.1 Organizar Arquivos por Extensão

```python
import os
import shutil

def organize_by_extension(folder: str) -> None:
    """Organize files into folders by extension."""
    for filename in os.listdir(folder):
        filepath = os.path.join(folder, filename)
        
        if os.path.isfile(filepath):
            _, ext = os.path.splitext(filename)
            ext = ext.lower().strip(".") or "no_extension"
            
            ext_folder = os.path.join(folder, ext)
            os.makedirs(ext_folder, exist_ok=True)
            
            dest = os.path.join(ext_folder, filename)
            shutil.move(filepath, dest)
            print(f"Movido: {filename} -> {ext}/")

# Uso
organize_by_extension("downloads")
```

### 6.2 Encontrar Arquivos Grandes

```python
import os

def find_large_files(folder: str, min_size_mb: float = 100) -> list:
    """Find files larger than min_size_mb."""
    min_bytes = min_size_mb * 1024 * 1024
    large_files = []
    
    for root, dirs, files in os.walk(folder):
        for filename in files:
            filepath = os.path.join(root, filename)
            try:
                size = os.path.getsize(filepath)
                if size >= min_bytes:
                    large_files.append((filepath, size / (1024 * 1024)))
            except (OSError, PermissionError):
                pass
    
    return sorted(large_files, key=lambda x: x[1], reverse=True)

# Uso
for path, size_mb in find_large_files(".", min_size_mb=10):
    print(f"{size_mb:.1f} MB - {path}")
```

### 6.3 Limpar Arquivos Temporários

```python
import os
import time

def clean_old_files(folder: str, days: int = 30) -> int:
    """Remove files older than X days."""
    cutoff = time.time() - (days * 24 * 60 * 60)
    removed = 0
    
    for root, dirs, files in os.walk(folder):
        for filename in files:
            filepath = os.path.join(root, filename)
            try:
                if os.path.getmtime(filepath) < cutoff:
                    os.remove(filepath)
                    removed += 1
                    print(f"Removido: {filepath}")
            except (OSError, PermissionError):
                pass
    
    return removed

# Uso
count = clean_old_files("temp", days=7)
print(f"Total removido: {count} arquivos")
```

---

## 7. Referência Rápida

| Função | Descrição |
|--------|-----------|
| `os.getcwd()` | Diretório atual |
| `os.chdir(path)` | Mudar diretório |
| `os.listdir(path)` | Listar conteúdo |
| `os.mkdir(path)` | Criar diretório |
| `os.makedirs(path)` | Criar diretórios aninhados |
| `os.remove(path)` | Remover arquivo |
| `os.rmdir(path)` | Remover diretório vazio |
| `os.rename(old, new)` | Renomear/mover |
| `os.walk(path)` | Percorrer árvore |
| `os.path.join()` | Juntar caminhos |
| `os.path.exists()` | Verificar existência |
| `os.path.isfile()` | É arquivo? |
| `os.path.isdir()` | É diretório? |
| `os.getenv(var)` | Variável de ambiente |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/os.html)
- [os.path](https://docs.python.org/3/library/os.path.html)

---

[← SciPy](SciPy.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: sys →](sys.md)

