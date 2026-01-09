# ⚙️ subprocess

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo subprocess?

O módulo **subprocess** permite executar processos externos, comandos do sistema e outros programas a partir do Python. É a forma recomendada de executar comandos shell, substituindo funções antigas como `os.system()` e `os.popen()`.

### Por que usar subprocess?

- **Captura de saída**: Obtém stdout e stderr
- **Controle de entrada**: Envia dados para stdin
- **Timeout**: Define limite de tempo de execução
- **Segurança**: Evita injeção de comandos
- **Flexibilidade**: Controle total sobre o processo

### subprocess vs os.system

| Característica | os.system | subprocess |
|----------------|-----------|------------|
| Capturar saída | ❌ | ✅ |
| Enviar entrada | ❌ | ✅ |
| Timeout | ❌ | ✅ |
| Segurança | Baixa | Alta |
| Recomendado | ❌ | ✅ |

### Importação

```python
import subprocess
```

---

## 1. Função run() - O Básico

```python
import subprocess

# Executar comando simples
result = subprocess.run(["ls", "-la"])
print(result.returncode)  # 0 = sucesso

# No Windows
result = subprocess.run(["dir"], shell=True)

# Verificar se executou com sucesso
result = subprocess.run(["python", "--version"])
if result.returncode == 0:
    print("Comando executou com sucesso")
```

---

## 2. Capturando Saída

```python
import subprocess

# Capturar stdout e stderr
result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True
)

print(result.stdout)      # saída padrão
print(result.stderr)      # saída de erro
print(result.returncode)  # código de retorno

# Alternativa mais antiga
result = subprocess.run(
    ["ls", "-la"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)
```

> 💡 **Dica**: Use `text=True` para obter strings em vez de bytes. Equivalente a `encoding='utf-8'`.

---

## 3. Enviando Entrada

```python
import subprocess

# Enviar dados para stdin
result = subprocess.run(
    ["python", "-c", "print(input().upper())"],
    input="hello world",
    capture_output=True,
    text=True
)
print(result.stdout)  # HELLO WORLD

# Exemplo com grep
result = subprocess.run(
    ["grep", "error"],
    input="line1\nerror found\nline3\n",
    capture_output=True,
    text=True
)
print(result.stdout)  # error found
```

---

## 4. Opções Importantes

### 4.1 Timeout

```python
import subprocess

# Limite de tempo
try:
    result = subprocess.run(
        ["sleep", "10"],
        timeout=5
    )
except subprocess.TimeoutExpired:
    print("Comando demorou demais!")
```

### 4.2 Check (Verificação de Erro)

```python
import subprocess

# Levantar exceção se falhar
try:
    result = subprocess.run(
        ["ls", "arquivo_inexistente"],
        check=True,
        capture_output=True,
        text=True
    )
except subprocess.CalledProcessError as e:
    print(f"Erro: {e}")
    print(f"Código: {e.returncode}")
    print(f"Stderr: {e.stderr}")
```

### 4.3 Shell

```python
import subprocess

# Executar via shell (permite pipes, redirecionamento, etc.)
result = subprocess.run(
    "echo $HOME",
    shell=True,
    capture_output=True,
    text=True
)
print(result.stdout)

# Pipeline via shell
result = subprocess.run(
    "ls -la | grep '.py'",
    shell=True,
    capture_output=True,
    text=True
)
```

> ⚠️ **Atenção**: Evite usar `shell=True` com entrada do usuário para prevenir vulnerabilidades de injeção de comandos.

### 4.4 Diretório de Trabalho

```python
import subprocess

# Mudar diretório de trabalho
result = subprocess.run(
    ["ls"],
    cwd="/tmp",
    capture_output=True,
    text=True
)
print(result.stdout)
```

### 4.5 Variáveis de Ambiente

```python
import subprocess
import os

# Definir variáveis de ambiente
my_env = os.environ.copy()
my_env["MY_VAR"] = "value"

result = subprocess.run(
    ["printenv", "MY_VAR"],
    env=my_env,
    capture_output=True,
    text=True
)
print(result.stdout)  # value
```

---

## 5. Classe Popen - Controle Avançado

### 5.1 Processo em Background

```python
import subprocess

# Iniciar processo sem bloquear
process = subprocess.Popen(
    ["python", "-c", "import time; time.sleep(5); print('done')"],
    stdout=subprocess.PIPE,
    text=True
)

# Verificar se ainda está rodando
if process.poll() is None:
    print("Processo ainda em execução")

# Esperar terminar e obter saída
stdout, stderr = process.communicate()
print(stdout)
```

### 5.2 Comunicação com Processo

```python
import subprocess

# Enviar entrada e obter saída
process = subprocess.Popen(
    ["python", "-c", "print(input() + ' world')"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    text=True
)

stdout, stderr = process.communicate(input="hello")
print(stdout)  # hello world
```

### 5.3 Leitura em Tempo Real

```python
import subprocess

# Ler saída linha por linha em tempo real
process = subprocess.Popen(
    ["ping", "-c", "4", "google.com"],
    stdout=subprocess.PIPE,
    text=True
)

for line in process.stdout:
    print(f">> {line.strip()}")

process.wait()
```

### 5.4 Timeout com Popen

```python
import subprocess

process = subprocess.Popen(["sleep", "100"])

try:
    process.wait(timeout=5)
except subprocess.TimeoutExpired:
    process.kill()  # ou process.terminate()
    print("Processo encerrado por timeout")
```

---

## 6. Pipes entre Processos

```python
import subprocess

# Equivalente a: ls -la | grep ".py"
ls_process = subprocess.Popen(
    ["ls", "-la"],
    stdout=subprocess.PIPE
)

grep_process = subprocess.Popen(
    ["grep", ".py"],
    stdin=ls_process.stdout,
    stdout=subprocess.PIPE,
    text=True
)

ls_process.stdout.close()  # permitir SIGPIPE
output, _ = grep_process.communicate()
print(output)

# Alternativa com shell (mais simples, menos seguro)
result = subprocess.run(
    "ls -la | grep '.py'",
    shell=True,
    capture_output=True,
    text=True
)
print(result.stdout)
```

---

## 7. Execução Assíncrona

```python
import subprocess
import asyncio

async def run_command(cmd: list) -> str:
    """Executa comando de forma assíncrona."""
    process = await asyncio.create_subprocess_exec(
        *cmd,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE
    )
    
    stdout, stderr = await process.communicate()
    return stdout.decode()

async def main():
    # Executar múltiplos comandos em paralelo
    results = await asyncio.gather(
        run_command(["echo", "primeiro"]),
        run_command(["echo", "segundo"]),
        run_command(["echo", "terceiro"])
    )
    
    for result in results:
        print(result.strip())

asyncio.run(main())
```

---

## 8. Exemplos Práticos

### 8.1 Executar Scripts Python

```python
import subprocess
import sys

def run_python_script(script_path: str, *args) -> tuple:
    """Executa script Python e retorna saída."""
    result = subprocess.run(
        [sys.executable, script_path, *args],
        capture_output=True,
        text=True
    )
    return result.stdout, result.stderr, result.returncode

# Uso
stdout, stderr, code = run_python_script("meu_script.py", "--verbose")
if code == 0:
    print(stdout)
else:
    print(f"Erro: {stderr}")
```

### 8.2 Comandos Git

```python
import subprocess

def git_status() -> str:
    """Retorna status do repositório git."""
    result = subprocess.run(
        ["git", "status", "--short"],
        capture_output=True,
        text=True
    )
    return result.stdout

def git_commit(message: str) -> bool:
    """Faz commit com mensagem."""
    subprocess.run(["git", "add", "."], check=True)
    result = subprocess.run(
        ["git", "commit", "-m", message],
        capture_output=True,
        text=True
    )
    return result.returncode == 0

def git_log(n: int = 5) -> list:
    """Retorna últimos n commits."""
    result = subprocess.run(
        ["git", "log", f"-{n}", "--oneline"],
        capture_output=True,
        text=True
    )
    return result.stdout.strip().split("\n")

# Uso
print(git_status())
print(git_log(3))
```

### 8.3 Executar com Retry

```python
import subprocess
import time

def run_with_retry(cmd: list, retries: int = 3, delay: float = 1.0):
    """Executa comando com tentativas em caso de falha."""
    last_error = None
    
    for attempt in range(retries):
        try:
            result = subprocess.run(
                cmd,
                capture_output=True,
                text=True,
                check=True,
                timeout=30
            )
            return result.stdout
        except (subprocess.CalledProcessError, 
                subprocess.TimeoutExpired) as e:
            last_error = e
            print(f"Tentativa {attempt + 1} falhou, tentando novamente...")
            time.sleep(delay)
    
    raise last_error

# Uso
try:
    output = run_with_retry(["curl", "https://api.example.com"])
    print(output)
except Exception as e:
    print(f"Todas as tentativas falharam: {e}")
```

### 8.4 Monitorar Processo

```python
import subprocess
import time

def run_with_progress(cmd: list) -> int:
    """Executa comando mostrando indicador de progresso."""
    process = subprocess.Popen(
        cmd,
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
        text=True
    )
    
    spinner = ['|', '/', '-', '\\']
    idx = 0
    
    while process.poll() is None:
        print(f"\rExecutando {spinner[idx]}", end="", flush=True)
        idx = (idx + 1) % len(spinner)
        time.sleep(0.1)
    
    print(f"\rConcluído! (código: {process.returncode})")
    return process.returncode

# Uso
run_with_progress(["sleep", "3"])
```

### 8.5 Verificar se Comando Existe

```python
import subprocess
import shutil

def command_exists(cmd: str) -> bool:
    """Verifica se comando está disponível."""
    return shutil.which(cmd) is not None

def run_if_available(cmd: list) -> str:
    """Executa comando apenas se disponível."""
    if not command_exists(cmd[0]):
        raise FileNotFoundError(f"Comando '{cmd[0]}' não encontrado")
    
    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout

# Uso
if command_exists("git"):
    print(run_if_available(["git", "--version"]))
else:
    print("Git não está instalado")
```

---

## 9. Compatibilidade Cross-Platform

```python
import subprocess
import sys

def run_command_crossplatform(windows_cmd: str, unix_cmd: str) -> str:
    """Executa comando apropriado para o sistema."""
    if sys.platform == "win32":
        cmd = windows_cmd
    else:
        cmd = unix_cmd
    
    result = subprocess.run(
        cmd,
        shell=True,
        capture_output=True,
        text=True
    )
    return result.stdout

# Listar arquivos
output = run_command_crossplatform("dir", "ls -la")
print(output)

# Limpar tela
def clear_screen():
    subprocess.run(
        "cls" if sys.platform == "win32" else "clear",
        shell=True
    )
```

---

## 10. Segurança

```python
import subprocess
import shlex

# ERRADO - vulnerável a injeção
user_input = "arquivo.txt; rm -rf /"
subprocess.run(f"cat {user_input}", shell=True)  # PERIGO!

# CORRETO - usar lista de argumentos
user_input = "arquivo.txt"
subprocess.run(["cat", user_input])  # seguro

# Se precisar usar shell, sanitize a entrada
user_input = "arquivo.txt"
safe_input = shlex.quote(user_input)
subprocess.run(f"cat {safe_input}", shell=True)

# Validar entrada
import os

def safe_read_file(filename: str) -> str:
    """Lê arquivo de forma segura."""
    # Validar que é um arquivo válido
    if not os.path.isfile(filename):
        raise ValueError("Arquivo inválido")
    if ".." in filename:
        raise ValueError("Path traversal detectado")
    
    result = subprocess.run(
        ["cat", filename],
        capture_output=True,
        text=True,
        check=True
    )
    return result.stdout
```

---

## 11. Referência Rápida

### Função run()

| Parâmetro | Descrição |
|-----------|-----------|
| `capture_output` | Captura stdout e stderr |
| `text` | Retorna strings em vez de bytes |
| `check` | Levanta exceção se falhar |
| `timeout` | Limite de tempo de execução |
| `shell` | Executa via shell |
| `cwd` | Define diretório de trabalho |
| `env` | Define variáveis de ambiente |
| `input` | Dados para enviar ao stdin |

### Classe Popen

| Método | Descrição |
|--------|-----------|
| `poll()` | Verifica se processo terminou |
| `wait()` | Espera processo terminar |
| `communicate()` | Envia entrada e obtém saída |
| `kill()` | Encerra processo (SIGKILL) |
| `terminate()` | Termina processo (SIGTERM) |
| `returncode` | Código de retorno |
| `pid` | ID do processo |

### Exceções

| Exceção | Quando ocorre |
|---------|---------------|
| `CalledProcessError` | Comando falhou (com check=True) |
| `TimeoutExpired` | Timeout excedido |
| `FileNotFoundError` | Comando não encontrado |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/subprocess.html)
- [subprocess vs os.system](https://docs.python.org/3/library/subprocess.html#replacing-os-system)
- [Segurança](https://docs.python.org/3/library/subprocess.html#security-considerations)

---

[← sys](sys.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: re →](re.md)

