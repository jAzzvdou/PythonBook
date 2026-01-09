# 📝 logging

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo logging?

O módulo **logging** fornece um sistema flexível para emitir mensagens de log em aplicações Python. É mais poderoso que `print()` e permite controlar níveis, formatos e destinos dos logs.

### Por que usar logging?

- **Níveis**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Formatação**: Timestamp, módulo, nível, mensagem
- **Destinos**: Console, arquivo, email, rede
- **Configurável**: Ajustar sem modificar código
- **Performance**: Logs desativados não custam processamento

### Importação

```python
import logging
```

---

## 1. Uso Básico

### 1.1 Logging Simples

```python
import logging

# Configuração básica (mensagens >= WARNING)
logging.basicConfig(level=logging.DEBUG)

# Níveis de log
logging.debug("Mensagem de debug")       # Detalhes técnicos
logging.info("Mensagem informativa")      # Confirmações
logging.warning("Aviso!")                 # Algo inesperado
logging.error("Erro!")                    # Problema sério
logging.critical("Crítico!")              # Falha grave
```

### 1.2 Níveis de Log

| Nível | Valor | Uso |
|-------|-------|-----|
| DEBUG | 10 | Informações detalhadas para diagnóstico |
| INFO | 20 | Confirmação de funcionamento normal |
| WARNING | 30 | Algo inesperado, mas ainda funciona |
| ERROR | 40 | Problema que impediu uma função |
| CRITICAL | 50 | Erro grave, programa pode parar |

```python
import logging

logging.basicConfig(level=logging.INFO)

# Apenas INFO e superiores serão exibidos
logging.debug("Não aparece")
logging.info("Aparece")
logging.warning("Aparece")
```

---

## 2. Configuração Básica

### 2.1 Formato e Arquivo

```python
import logging

# Configuração completa
logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    filename="app.log",
    filemode="w"  # 'w' sobrescreve, 'a' anexa
)

logging.info("Aplicação iniciada")
logging.error("Erro encontrado")
```

### 2.2 Códigos de Formato

| Código | Descrição |
|--------|-----------|
| `%(name)s` | Nome do logger |
| `%(levelname)s` | Nível (DEBUG, INFO, etc.) |
| `%(message)s` | Mensagem de log |
| `%(asctime)s` | Data/hora |
| `%(filename)s` | Nome do arquivo |
| `%(funcName)s` | Nome da função |
| `%(lineno)d` | Número da linha |
| `%(module)s` | Nome do módulo |
| `%(pathname)s` | Caminho completo |

---

## 3. Loggers Personalizados

### 3.1 Criar Logger

```python
import logging

# Criar logger específico
logger = logging.getLogger("minha_app")
logger.setLevel(logging.DEBUG)

# Handler para console
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.INFO)

# Handler para arquivo
file_handler = logging.FileHandler("app.log")
file_handler.setLevel(logging.DEBUG)

# Formato
formatter = logging.Formatter(
    "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
console_handler.setFormatter(formatter)
file_handler.setFormatter(formatter)

# Adicionar handlers
logger.addHandler(console_handler)
logger.addHandler(file_handler)

# Usar
logger.debug("Debug só vai para arquivo")
logger.info("Info vai para console e arquivo")
logger.error("Erro vai para ambos")
```

### 3.2 Logger por Módulo

```python
# Em cada módulo, crie um logger com __name__
import logging

logger = logging.getLogger(__name__)

def my_function():
    logger.info("Função executada")
    try:
        # código...
        pass
    except Exception as e:
        logger.exception("Erro na função")  # inclui traceback
```

---

## 4. Handlers

### 4.1 Tipos de Handlers

```python
import logging
from logging.handlers import RotatingFileHandler, TimedRotatingFileHandler

# Console
console = logging.StreamHandler()

# Arquivo simples
file = logging.FileHandler("app.log")

# Arquivo com rotação por tamanho
rotating = RotatingFileHandler(
    "app.log",
    maxBytes=1024*1024,  # 1MB
    backupCount=5         # mantém 5 backups
)

# Arquivo com rotação por tempo
timed = TimedRotatingFileHandler(
    "app.log",
    when="midnight",      # 'S', 'M', 'H', 'D', 'midnight'
    interval=1,
    backupCount=7
)
```

### 4.2 Múltiplos Handlers

```python
import logging

logger = logging.getLogger("myapp")
logger.setLevel(logging.DEBUG)

# Handler para erros (arquivo)
error_handler = logging.FileHandler("errors.log")
error_handler.setLevel(logging.ERROR)

# Handler para tudo (console)
console_handler = logging.StreamHandler()
console_handler.setLevel(logging.DEBUG)

# Formatos diferentes
error_format = logging.Formatter(
    "%(asctime)s - %(levelname)s - %(filename)s:%(lineno)d - %(message)s"
)
console_format = logging.Formatter("%(levelname)s: %(message)s")

error_handler.setFormatter(error_format)
console_handler.setFormatter(console_format)

logger.addHandler(error_handler)
logger.addHandler(console_handler)
```

---

## 5. Configuração com Dicionário

```python
import logging
import logging.config

config = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "standard": {
            "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
        },
        "simple": {
            "format": "%(levelname)s: %(message)s"
        }
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "level": "INFO",
            "formatter": "simple",
            "stream": "ext://sys.stdout"
        },
        "file": {
            "class": "logging.FileHandler",
            "level": "DEBUG",
            "formatter": "standard",
            "filename": "app.log"
        }
    },
    "loggers": {
        "myapp": {
            "level": "DEBUG",
            "handlers": ["console", "file"],
            "propagate": False
        }
    },
    "root": {
        "level": "WARNING",
        "handlers": ["console"]
    }
}

logging.config.dictConfig(config)
logger = logging.getLogger("myapp")
```

---

## 6. Logs com Contexto

### 6.1 Variáveis na Mensagem

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

user = "João"
action = "login"

# Forma recomendada (lazy evaluation)
logger.info("Usuário %s realizou %s", user, action)

# Também funciona (f-string)
logger.info(f"Usuário {user} realizou {action}")

# Com extra data
logger.info("Request processado", extra={"user_id": 123, "ip": "192.168.1.1"})
```

### 6.2 Logging de Exceções

```python
import logging

logger = logging.getLogger(__name__)

try:
    result = 10 / 0
except ZeroDivisionError:
    # exception() inclui o traceback automaticamente
    logger.exception("Erro na divisão")
    
    # Ou com error() e exc_info
    # logger.error("Erro na divisão", exc_info=True)
```

---

## 7. Exemplos Práticos

### 7.1 Setup de Logging para Aplicação

```python
import logging
import sys
from pathlib import Path

def setup_logging(
    log_file: str = "app.log",
    level: int = logging.INFO
) -> logging.Logger:
    """Configure application logging."""
    
    # Criar diretório de logs se necessário
    log_path = Path(log_file)
    log_path.parent.mkdir(parents=True, exist_ok=True)
    
    # Criar logger
    logger = logging.getLogger("app")
    logger.setLevel(logging.DEBUG)
    
    # Formato
    formatter = logging.Formatter(
        "%(asctime)s | %(levelname)-8s | %(name)s | %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S"
    )
    
    # Console handler
    console = logging.StreamHandler(sys.stdout)
    console.setLevel(level)
    console.setFormatter(formatter)
    
    # File handler
    file_handler = logging.FileHandler(log_file, encoding="utf-8")
    file_handler.setLevel(logging.DEBUG)
    file_handler.setFormatter(formatter)
    
    logger.addHandler(console)
    logger.addHandler(file_handler)
    
    return logger

# Uso
logger = setup_logging("logs/app.log")
logger.info("Aplicação iniciada")
```

### 7.2 Logger com Contexto

```python
import logging
from contextlib import contextmanager

class ContextLogger:
    """Logger with context support."""
    
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
        self.context = {}
    
    def set_context(self, **kwargs):
        self.context.update(kwargs)
    
    def clear_context(self):
        self.context.clear()
    
    def _log(self, level: int, msg: str, *args, **kwargs):
        if self.context:
            context_str = " | ".join(f"{k}={v}" for k, v in self.context.items())
            msg = f"[{context_str}] {msg}"
        self.logger.log(level, msg, *args, **kwargs)
    
    def debug(self, msg, *args, **kwargs):
        self._log(logging.DEBUG, msg, *args, **kwargs)
    
    def info(self, msg, *args, **kwargs):
        self._log(logging.INFO, msg, *args, **kwargs)
    
    def error(self, msg, *args, **kwargs):
        self._log(logging.ERROR, msg, *args, **kwargs)

# Uso
logger = ContextLogger("app")
logger.set_context(user_id=123, session="abc")
logger.info("Usuário logado")
# [user_id=123 | session=abc] Usuário logado
```

### 7.3 Decorator para Logging

```python
import logging
import functools
import time

logger = logging.getLogger(__name__)

def log_function_call(func):
    """Decorator to log function calls."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        logger.info(f"Chamando {func.__name__}")
        start = time.perf_counter()
        
        try:
            result = func(*args, **kwargs)
            elapsed = time.perf_counter() - start
            logger.info(f"{func.__name__} completou em {elapsed:.4f}s")
            return result
        except Exception as e:
            logger.exception(f"{func.__name__} falhou")
            raise
    
    return wrapper

# Uso
@log_function_call
def process_data(data):
    time.sleep(0.1)
    return len(data)

result = process_data([1, 2, 3])
```

### 7.4 Filtro de Logs

```python
import logging

class SensitiveDataFilter(logging.Filter):
    """Filter to mask sensitive data in logs."""
    
    SENSITIVE_KEYS = ["password", "token", "secret", "api_key"]
    
    def filter(self, record: logging.LogRecord) -> bool:
        if isinstance(record.msg, str):
            for key in self.SENSITIVE_KEYS:
                if key in record.msg.lower():
                    record.msg = record.msg.replace(
                        record.msg,
                        "[REDACTED]"
                    )
        return True

# Uso
logger = logging.getLogger("secure")
logger.addFilter(SensitiveDataFilter())
```

---

## 8. Boas Práticas

```python
import logging

# 1. Use __name__ para criar loggers
logger = logging.getLogger(__name__)

# 2. Não use print() para logs
# ❌ print(f"Erro: {error}")
# ✅ logger.error("Erro: %s", error)

# 3. Use níveis apropriados
logger.debug("Detalhes técnicos")     # Desenvolvimento
logger.info("Operação concluída")      # Informação geral
logger.warning("Recurso deprecated")   # Avisos
logger.error("Falha na operação")      # Erros
logger.critical("Sistema indisponível") # Crítico

# 4. Inclua contexto útil
logger.info("Pedido processado", extra={"order_id": 123, "user": "joao"})

# 5. Use exception() para erros
try:
    risky_operation()
except Exception:
    logger.exception("Operação falhou")

# 6. Evite logs em loops intensivos
# ❌ for i in range(1000000): logger.debug(f"Iteração {i}")
```

---

## 9. Referência Rápida

### Níveis

| Método | Nível |
|--------|-------|
| `logger.debug()` | DEBUG (10) |
| `logger.info()` | INFO (20) |
| `logger.warning()` | WARNING (30) |
| `logger.error()` | ERROR (40) |
| `logger.critical()` | CRITICAL (50) |

### Configuração Básica

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
    filename="app.log"
)
```

### Componentes

| Componente | Descrição |
|------------|-----------|
| Logger | Objeto que cria logs |
| Handler | Define destino (console, arquivo) |
| Formatter | Define formato da mensagem |
| Filter | Filtra mensagens |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/logging.html)
- [Logging HOWTO](https://docs.python.org/3/howto/logging.html)

---

[← time](time.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: threading →](threading.md)

