# ⚙️ sys

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo sys?

O módulo **sys** fornece acesso a variáveis e funções específicas do interpretador Python. Permite acessar argumentos de linha de comando, caminhos de módulos, informações do sistema e controlar a execução do programa.

### Importação

```python
import sys
```

---

## 1. Informações do Sistema

```python
import sys

# Versão do Python
print(sys.version)         # '3.11.0 (main, Oct 24 2022, ...'
print(sys.version_info)    # sys.version_info(major=3, minor=11, ...)

# Verificar versão
if sys.version_info >= (3, 10):
    print("Python 3.10 ou superior")

# Plataforma
print(sys.platform)  # 'win32', 'linux', 'darwin'

# Executável Python
print(sys.executable)  # /usr/bin/python3

# Prefixo de instalação
print(sys.prefix)      # /usr

# Tamanho máximo de inteiros
print(sys.maxsize)     # 9223372036854775807

# Encoding padrão
print(sys.getdefaultencoding())  # utf-8

# Byte order
print(sys.byteorder)   # 'little' ou 'big'
```

---

## 2. Argumentos de Linha de Comando

```python
import sys

# sys.argv é uma lista com os argumentos
# sys.argv[0] é o nome do script

print(f"Script: {sys.argv[0]}")
print(f"Argumentos: {sys.argv[1:]}")
print(f"Total: {len(sys.argv)} argumentos")

# Exemplo: python script.py arg1 arg2 arg3
# sys.argv = ['script.py', 'arg1', 'arg2', 'arg3']
```

### Exemplo Prático

```python
# salve como cli_example.py
import sys

def main():
    if len(sys.argv) < 2:
        print("Uso: python cli_example.py <comando> [opções]")
        print("Comandos: hello, sum, help")
        sys.exit(1)
    
    command = sys.argv[1]
    
    if command == "hello":
        name = sys.argv[2] if len(sys.argv) > 2 else "Mundo"
        print(f"Olá, {name}!")
    
    elif command == "sum":
        numbers = [int(x) for x in sys.argv[2:]]
        print(f"Soma: {sum(numbers)}")
    
    elif command == "help":
        print("Comandos disponíveis:")
        print("  hello [nome] - Saudação")
        print("  sum n1 n2... - Soma números")
    
    else:
        print(f"Comando desconhecido: {command}")
        sys.exit(1)

if __name__ == "__main__":
    main()

# Uso:
# python cli_example.py hello João
# python cli_example.py sum 1 2 3 4 5
```

---

## 3. Caminhos de Módulos (sys.path)

```python
import sys

# Lista de diretórios onde Python busca módulos
for path in sys.path:
    print(path)

# Adicionar diretório ao path
sys.path.append("/meu/diretorio/modulos")

# Inserir no início (prioridade)
sys.path.insert(0, "/meu/diretorio/prioritario")

# Agora pode importar módulos desses diretórios
```

---

## 4. Entrada e Saída Padrão

```python
import sys

# Streams padrão
# sys.stdin  - entrada padrão (teclado)
# sys.stdout - saída padrão (tela)
# sys.stderr - saída de erros

# Escrever na saída padrão
sys.stdout.write("Mensagem normal\n")

# Escrever na saída de erros
sys.stderr.write("Mensagem de erro\n")

# Ler da entrada padrão
# line = sys.stdin.readline()

# Redirecionar saída para arquivo
original_stdout = sys.stdout
with open("output.txt", "w") as f:
    sys.stdout = f
    print("Isso vai para o arquivo")
sys.stdout = original_stdout
print("Isso vai para a tela")
```

---

## 5. Controle de Execução

### 5.1 Encerrar Programa

```python
import sys

# Encerrar com código de saída
# 0 = sucesso, != 0 = erro

def main():
    try:
        # código...
        result = process_data()
        if not result:
            sys.exit(1)  # erro
        sys.exit(0)  # sucesso
    except Exception as e:
        print(f"Erro: {e}", file=sys.stderr)
        sys.exit(2)

# Ou simplesmente
# sys.exit("Mensagem de erro")  # imprime e sai com código 1
```

### 5.2 Hooks de Exceção

```python
import sys

def custom_exception_handler(exc_type, exc_value, exc_traceback):
    """Handler personalizado para exceções não tratadas."""
    print(f"Erro não tratado: {exc_type.__name__}: {exc_value}")
    # Logar erro, enviar notificação, etc.

# Definir handler
sys.excepthook = custom_exception_handler

# Agora exceções não tratadas passam pelo handler
# raise ValueError("Teste")
```

---

## 6. Módulos Carregados

```python
import sys

# Dicionário de módulos carregados
print(sys.modules.keys())

# Verificar se módulo está carregado
if "os" in sys.modules:
    print("os está carregado")

# Recarregar módulo
import importlib
import meu_modulo
importlib.reload(meu_modulo)
```

---

## 7. Informações de Memória

```python
import sys

# Tamanho de um objeto em bytes
x = [1, 2, 3, 4, 5]
print(f"Tamanho da lista: {sys.getsizeof(x)} bytes")

# Tamanho de diferentes tipos
print(f"int: {sys.getsizeof(1)} bytes")
print(f"float: {sys.getsizeof(1.0)} bytes")
print(f"str vazia: {sys.getsizeof('')} bytes")
print(f"str 'hello': {sys.getsizeof('hello')} bytes")
print(f"list vazia: {sys.getsizeof([])} bytes")
print(f"dict vazio: {sys.getsizeof({})} bytes")

# Contagem de referências
a = [1, 2, 3]
b = a
print(f"Referências: {sys.getrefcount(a)}")  # 3 (a, b, e argumento da função)
```

---

## 8. Recursão

```python
import sys

# Limite de recursão
print(f"Limite atual: {sys.getrecursionlimit()}")  # 1000 por padrão

# Aumentar limite (cuidado!)
sys.setrecursionlimit(2000)

# Função recursiva
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(100))
```

---

## 9. Exemplos Práticos

### 9.1 Script com Argumentos

```python
#!/usr/bin/env python3
"""Script de exemplo com argumentos."""
import sys

def show_help():
    print("""
Uso: python script.py [opções] <arquivo>

Opções:
    -h, --help      Mostra esta ajuda
    -v, --verbose   Modo verboso
    -o <arquivo>    Arquivo de saída
    
Exemplos:
    python script.py input.txt
    python script.py -v -o output.txt input.txt
""")

def main():
    args = sys.argv[1:]
    
    if not args or "-h" in args or "--help" in args:
        show_help()
        sys.exit(0)
    
    verbose = "-v" in args or "--verbose" in args
    output_file = None
    input_file = None
    
    i = 0
    while i < len(args):
        if args[i] == "-o" and i + 1 < len(args):
            output_file = args[i + 1]
            i += 2
        elif not args[i].startswith("-"):
            input_file = args[i]
            i += 1
        else:
            i += 1
    
    if not input_file:
        print("Erro: arquivo de entrada não especificado", file=sys.stderr)
        sys.exit(1)
    
    if verbose:
        print(f"Processando: {input_file}")
        if output_file:
            print(f"Saída: {output_file}")
    
    # Processar arquivo...
    print("Processamento concluído!")

if __name__ == "__main__":
    main()
```

### 9.2 Verificar Versão do Python

```python
import sys

def check_python_version(min_version: tuple) -> None:
    """Check if Python version meets requirements."""
    if sys.version_info < min_version:
        version_str = ".".join(map(str, min_version))
        print(f"Erro: Python {version_str}+ é necessário")
        print(f"Versão atual: {sys.version}")
        sys.exit(1)

# No início do script
check_python_version((3, 8))
```

### 9.3 Redirecionar Logs

```python
import sys
from datetime import datetime

class Logger:
    """Simple logger that writes to file and console."""
    
    def __init__(self, filename: str):
        self.terminal = sys.stdout
        self.log = open(filename, "a")
    
    def write(self, message: str):
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        if message.strip():
            self.terminal.write(message)
            self.log.write(f"[{timestamp}] {message}")
    
    def flush(self):
        self.terminal.flush()
        self.log.flush()

# Uso
sys.stdout = Logger("app.log")
print("Esta mensagem vai para tela e arquivo")
```

---

## 10. Referência Rápida

| Atributo/Função | Descrição |
|-----------------|-----------|
| `sys.argv` | Lista de argumentos |
| `sys.path` | Caminhos de módulos |
| `sys.version` | Versão do Python |
| `sys.platform` | Plataforma (win32, linux) |
| `sys.executable` | Caminho do executável Python |
| `sys.stdin` | Entrada padrão |
| `sys.stdout` | Saída padrão |
| `sys.stderr` | Saída de erros |
| `sys.exit(code)` | Encerrar programa |
| `sys.getsizeof(obj)` | Tamanho em bytes |
| `sys.modules` | Módulos carregados |
| `sys.getrecursionlimit()` | Limite de recursão |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/sys.html)

---

[← os](os.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: re →](re.md)

