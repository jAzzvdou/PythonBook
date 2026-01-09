# ⏱️ time

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo time?

O módulo **time** fornece funções relacionadas ao tempo, incluindo medição de tempo, pausas, timestamps e conversões. É mais baixo nível que datetime e ideal para medir performance e criar delays.

### Importação

```python
import time
```

---

## 1. Timestamp (Epoch)

```python
import time

# Timestamp atual (segundos desde 1 Jan 1970)
timestamp = time.time()
print(timestamp)  # 1705329045.123456

# Timestamp em nanosegundos
timestamp_ns = time.time_ns()
print(timestamp_ns)  # 1705329045123456789

# Converter timestamp para struct_time
t = time.localtime(timestamp)
print(t)
# time.struct_time(tm_year=2024, tm_mon=1, tm_mday=15, ...)

# UTC
t_utc = time.gmtime(timestamp)
```

---

## 2. Pausas (Sleep)

```python
import time

# Pausar por 2 segundos
time.sleep(2)

# Pausar por meio segundo
time.sleep(0.5)

# Pausar por 100 milissegundos
time.sleep(0.1)

# Exemplo prático
print("Iniciando...")
time.sleep(1)
print("1 segundo depois...")
time.sleep(2)
print("3 segundos no total")
```

---

## 3. Medição de Tempo

### 3.1 time() - Precisão Normal

```python
import time

start = time.time()

# Código a ser medido
result = sum(range(1000000))

end = time.time()
elapsed = end - start

print(f"Tempo: {elapsed:.4f} segundos")
```

### 3.2 perf_counter() - Alta Precisão

```python
import time

# Melhor para medir intervalos curtos
start = time.perf_counter()

# Código a ser medido
result = sum(range(1000000))

end = time.perf_counter()
elapsed = end - start

print(f"Tempo: {elapsed:.6f} segundos")
```

### 3.3 perf_counter_ns() - Nanosegundos

```python
import time

start = time.perf_counter_ns()
result = sum(range(1000000))
end = time.perf_counter_ns()

elapsed_ns = end - start
elapsed_ms = elapsed_ns / 1_000_000

print(f"Tempo: {elapsed_ns} ns ({elapsed_ms:.2f} ms)")
```

### 3.4 process_time() - Tempo de CPU

```python
import time

# Tempo de CPU usado pelo processo (exclui sleep)
start = time.process_time()

result = sum(range(1000000))
time.sleep(1)  # Não conta

end = time.process_time()
print(f"Tempo CPU: {end - start:.4f} segundos")
```

---

## 4. Formatação

### 4.1 strftime - Formatar Tempo

```python
import time

# Tempo atual formatado
print(time.strftime("%d/%m/%Y %H:%M:%S"))
# 15/01/2024 14:30:45

print(time.strftime("%A, %d de %B de %Y"))
# Monday, 15 de January de 2024

# A partir de struct_time
t = time.localtime()
formatted = time.strftime("%Y-%m-%d", t)
print(formatted)  # 2024-01-15
```

### 4.2 strptime - Parse de String

```python
import time

# String para struct_time
t = time.strptime("15/01/2024", "%d/%m/%Y")
print(t.tm_year)   # 2024
print(t.tm_mon)    # 1
print(t.tm_mday)   # 15

# Converter para timestamp
timestamp = time.mktime(t)
print(timestamp)
```

---

## 5. struct_time

```python
import time

t = time.localtime()

# Acessar componentes
print(t.tm_year)    # Ano (ex: 2024)
print(t.tm_mon)     # Mês (1-12)
print(t.tm_mday)    # Dia do mês (1-31)
print(t.tm_hour)    # Hora (0-23)
print(t.tm_min)     # Minuto (0-59)
print(t.tm_sec)     # Segundo (0-59)
print(t.tm_wday)    # Dia da semana (0=segunda)
print(t.tm_yday)    # Dia do ano (1-366)
print(t.tm_isdst)   # Horário de verão (-1, 0, 1)

# Criar struct_time
t = time.struct_time((2024, 1, 15, 14, 30, 0, 0, 15, 0))
```

---

## 6. Conversões

```python
import time

# Timestamp → struct_time (local)
timestamp = time.time()
local_time = time.localtime(timestamp)

# Timestamp → struct_time (UTC)
utc_time = time.gmtime(timestamp)

# struct_time → Timestamp
timestamp = time.mktime(local_time)

# struct_time → String
formatted = time.strftime("%Y-%m-%d", local_time)

# String → struct_time
parsed = time.strptime("2024-01-15", "%Y-%m-%d")

# String legível
readable = time.ctime(timestamp)
print(readable)  # Mon Jan 15 14:30:45 2024

# Asctime
print(time.asctime(local_time))  # Mon Jan 15 14:30:45 2024
```

---

## 7. Exemplos Práticos

### 7.1 Timer Decorator

```python
import time
from functools import wraps

def timer(func):
    """Decorator to measure function execution time."""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} executou em {end - start:.4f}s")
        return result
    return wrapper

# Uso
@timer
def slow_function():
    time.sleep(1)
    return "done"

result = slow_function()
# slow_function executou em 1.0012s
```

### 7.2 Retry com Delay

```python
import time
from typing import Callable, Any

def retry_with_delay(
    func: Callable,
    max_attempts: int = 3,
    delay: float = 1.0,
    backoff: float = 2.0
) -> Any:
    """Retry a function with exponential backoff."""
    last_exception = None
    current_delay = delay
    
    for attempt in range(max_attempts):
        try:
            return func()
        except Exception as e:
            last_exception = e
            print(f"Tentativa {attempt + 1} falhou: {e}")
            
            if attempt < max_attempts - 1:
                print(f"Aguardando {current_delay}s...")
                time.sleep(current_delay)
                current_delay *= backoff
    
    raise last_exception

# Uso
def unstable_operation():
    import random
    if random.random() < 0.7:
        raise ValueError("Erro aleatório")
    return "Sucesso!"

# result = retry_with_delay(unstable_operation)
```

### 7.3 Rate Limiter

```python
import time
from collections import deque

class RateLimiter:
    """Simple rate limiter."""
    
    def __init__(self, max_calls: int, period: float):
        self.max_calls = max_calls
        self.period = period
        self.calls = deque()
    
    def wait(self) -> None:
        """Wait if rate limit exceeded."""
        now = time.time()
        
        # Remove chamadas antigas
        while self.calls and self.calls[0] < now - self.period:
            self.calls.popleft()
        
        if len(self.calls) >= self.max_calls:
            sleep_time = self.calls[0] + self.period - now
            if sleep_time > 0:
                time.sleep(sleep_time)
        
        self.calls.append(time.time())

# Uso: máximo 5 chamadas por segundo
limiter = RateLimiter(max_calls=5, period=1.0)

for i in range(10):
    limiter.wait()
    print(f"Request {i+1} at {time.strftime('%H:%M:%S')}")
```

### 7.4 Countdown Timer

```python
import time
import sys

def countdown(seconds: int) -> None:
    """Display countdown timer."""
    for remaining in range(seconds, 0, -1):
        mins, secs = divmod(remaining, 60)
        timer = f"{mins:02d}:{secs:02d}"
        print(f"\r{timer}", end="")
        sys.stdout.flush()
        time.sleep(1)
    print("\rTempo esgotado!")

# Uso
# countdown(10)  # 10 segundos
```

### 7.5 Benchmark de Código

```python
import time
from typing import Callable

def benchmark(func: Callable, iterations: int = 1000) -> dict:
    """Benchmark a function."""
    times = []
    
    for _ in range(iterations):
        start = time.perf_counter_ns()
        func()
        end = time.perf_counter_ns()
        times.append(end - start)
    
    return {
        "iterations": iterations,
        "total_ns": sum(times),
        "avg_ns": sum(times) / iterations,
        "min_ns": min(times),
        "max_ns": max(times),
        "avg_ms": sum(times) / iterations / 1_000_000
    }

# Uso
def test_list_comprehension():
    return [x**2 for x in range(100)]

def test_map():
    return list(map(lambda x: x**2, range(100)))

result1 = benchmark(test_list_comprehension)
result2 = benchmark(test_map)

print(f"List comp: {result1['avg_ms']:.4f} ms")
print(f"Map: {result2['avg_ms']:.4f} ms")
```

---

## 8. Referência Rápida

### Funções Principais

| Função | Descrição |
|--------|-----------|
| `time.time()` | Timestamp atual |
| `time.sleep(secs)` | Pausar execução |
| `time.perf_counter()` | Timer de alta precisão |
| `time.process_time()` | Tempo de CPU |
| `time.localtime()` | Hora local como struct_time |
| `time.gmtime()` | Hora UTC como struct_time |
| `time.strftime(fmt)` | Formatar tempo |
| `time.strptime(s, fmt)` | Parse de string |
| `time.mktime(t)` | struct_time → timestamp |

### Comparação de Timers

| Função | Uso |
|--------|-----|
| `time()` | Timestamp geral |
| `perf_counter()` | Medir intervalos (benchmarks) |
| `process_time()` | Tempo CPU (exclui sleep) |
| `monotonic()` | Timer que nunca volta (sempre cresce) |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/time.html)

---

[← datetime](datetime.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: logging →](logging.md)

