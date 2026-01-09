# 🧵 threading

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo threading?

O módulo **threading** permite criar e gerenciar threads em Python. Threads são úteis para executar tarefas em paralelo, especialmente operações I/O-bound (leitura de arquivos, requisições de rede).

### Por que usar threading?

- **Paralelismo**: Executar tarefas simultaneamente
- **I/O-bound**: Ideal para operações de I/O (rede, disco)
- **Responsividade**: Manter interface responsiva
- **Simplicidade**: Mais simples que multiprocessing para I/O

> ⚠️ **GIL**: Python tem o Global Interpreter Lock, que limita a execução real paralela de código Python. Para CPU-bound, use `multiprocessing`.

### Importação

```python
import threading
```

---

## 1. Criando Threads

### 1.1 Usando target

```python
import threading
import time

def task(name: str, duration: int) -> None:
    print(f"{name} iniciando...")
    time.sleep(duration)
    print(f"{name} finalizado após {duration}s")

# Criar threads
thread1 = threading.Thread(target=task, args=("Thread-1", 2))
thread2 = threading.Thread(target=task, args=("Thread-2", 3))

# Iniciar threads
thread1.start()
thread2.start()

# Aguardar conclusão
thread1.join()
thread2.join()

print("Todas as threads finalizaram!")
```

### 1.2 Usando Classe

```python
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name: str, duration: int):
        super().__init__()
        self.name = name
        self.duration = duration
    
    def run(self) -> None:
        print(f"{self.name} iniciando...")
        time.sleep(self.duration)
        print(f"{self.name} finalizado")

# Criar e executar
thread1 = MyThread("Worker-1", 2)
thread2 = MyThread("Worker-2", 3)

thread1.start()
thread2.start()

thread1.join()
thread2.join()
```

---

## 2. Gerenciamento de Threads

### 2.1 Propriedades

```python
import threading

thread = threading.Thread(target=lambda: None, name="MinhaThread")

# Nome da thread
print(thread.name)

# ID da thread (após start)
thread.start()
print(thread.ident)

# Thread está viva?
print(thread.is_alive())

# Thread daemon?
print(thread.daemon)
```

### 2.2 Thread Daemon

Threads daemon são terminadas quando o programa principal termina.

```python
import threading
import time

def background_task():
    while True:
        print("Rodando em background...")
        time.sleep(1)

# Thread normal (bloqueia saída)
# thread = threading.Thread(target=background_task)

# Thread daemon (não bloqueia saída)
thread = threading.Thread(target=background_task, daemon=True)
thread.start()

time.sleep(3)
print("Programa principal terminando...")
# Thread daemon é encerrada automaticamente
```

### 2.3 Thread Atual

```python
import threading

def show_info():
    current = threading.current_thread()
    print(f"Nome: {current.name}")
    print(f"ID: {current.ident}")

# Thread principal
print(f"Thread principal: {threading.main_thread().name}")

# Total de threads ativas
print(f"Threads ativas: {threading.active_count()}")

# Lista de threads
for t in threading.enumerate():
    print(f"  - {t.name}")
```

---

## 3. Sincronização

### 3.1 Lock (Mutex)

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(100000):
        with lock:  # Adquire e libera automaticamente
            counter += 1

# Sem lock, o resultado seria imprevisível
threads = [threading.Thread(target=increment) for _ in range(5)]

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Counter: {counter}")  # 500000
```

### 3.2 RLock (Reentrant Lock)

Lock que pode ser adquirido múltiplas vezes pela mesma thread.

```python
import threading

rlock = threading.RLock()

def outer():
    with rlock:
        print("Outer adquiriu lock")
        inner()  # Pode adquirir novamente

def inner():
    with rlock:
        print("Inner adquiriu lock")

outer()
```

### 3.3 Semaphore

Controla acesso a recursos limitados.

```python
import threading
import time

# Permite no máximo 3 threads simultâneas
semaphore = threading.Semaphore(3)

def access_resource(name: str):
    print(f"{name} aguardando...")
    with semaphore:
        print(f"{name} acessando recurso")
        time.sleep(2)
        print(f"{name} liberou recurso")

threads = [
    threading.Thread(target=access_resource, args=(f"Thread-{i}",))
    for i in range(6)
]

for t in threads:
    t.start()
for t in threads:
    t.join()
```

### 3.4 Event

Comunicação entre threads.

```python
import threading
import time

event = threading.Event()

def waiter():
    print("Waiter: aguardando sinal...")
    event.wait()  # Bloqueia até o evento ser setado
    print("Waiter: sinal recebido!")

def setter():
    print("Setter: preparando...")
    time.sleep(2)
    print("Setter: enviando sinal!")
    event.set()

t1 = threading.Thread(target=waiter)
t2 = threading.Thread(target=setter)

t1.start()
t2.start()

t1.join()
t2.join()
```

### 3.5 Condition

Sincronização com condição.

```python
import threading
import time

condition = threading.Condition()
data = []

def producer():
    for i in range(5):
        time.sleep(0.5)
        with condition:
            data.append(i)
            print(f"Produzido: {i}")
            condition.notify()  # Notifica consumidor

def consumer():
    for _ in range(5):
        with condition:
            while not data:
                condition.wait()  # Aguarda notificação
            item = data.pop(0)
            print(f"Consumido: {item}")

t1 = threading.Thread(target=producer)
t2 = threading.Thread(target=consumer)

t1.start()
t2.start()

t1.join()
t2.join()
```

---

## 4. ThreadPool

### 4.1 concurrent.futures

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def process_item(item: int) -> int:
    time.sleep(0.5)
    return item * 2

# Pool de threads
with ThreadPoolExecutor(max_workers=4) as executor:
    # Submit individual
    future = executor.submit(process_item, 5)
    result = future.result()
    print(f"Resultado: {result}")
    
    # Map (paralelo)
    items = [1, 2, 3, 4, 5]
    results = list(executor.map(process_item, items))
    print(f"Resultados: {results}")
    
    # As completed (ordem de conclusão)
    futures = [executor.submit(process_item, i) for i in range(10)]
    for future in as_completed(futures):
        print(f"Completou: {future.result()}")
```

### 4.2 Exemplo Prático: Download Paralelo

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import requests
import time

def download_url(url: str) -> tuple:
    """Download URL and return status."""
    try:
        start = time.time()
        response = requests.get(url, timeout=10)
        elapsed = time.time() - start
        return url, response.status_code, elapsed
    except Exception as e:
        return url, str(e), 0

urls = [
    "https://www.google.com",
    "https://www.github.com",
    "https://www.python.org",
    "https://www.wikipedia.org",
]

start_total = time.time()

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(download_url, url): url for url in urls}
    
    for future in as_completed(futures):
        url, status, elapsed = future.result()
        print(f"{url}: {status} ({elapsed:.2f}s)")

print(f"\nTotal: {time.time() - start_total:.2f}s")
```

---

## 5. Thread-Safe Queue

```python
import threading
import queue
import time

# Fila thread-safe
task_queue = queue.Queue()

def producer():
    for i in range(10):
        task_queue.put(i)
        print(f"Produzido: {i}")
        time.sleep(0.1)
    task_queue.put(None)  # Sinal de fim

def consumer():
    while True:
        item = task_queue.get()
        if item is None:
            break
        print(f"Consumido: {item}")
        task_queue.task_done()  # Marca como processado

prod = threading.Thread(target=producer)
cons = threading.Thread(target=consumer)

prod.start()
cons.start()

prod.join()
cons.join()
```

---

## 6. Exemplos Práticos

### 6.1 Worker Pool

```python
import threading
import queue
import time
from typing import Callable, Any

class WorkerPool:
    """Pool of worker threads."""
    
    def __init__(self, num_workers: int = 4):
        self.tasks = queue.Queue()
        self.results = queue.Queue()
        self.workers = []
        
        for i in range(num_workers):
            worker = threading.Thread(target=self._worker, daemon=True)
            worker.start()
            self.workers.append(worker)
    
    def _worker(self):
        while True:
            func, args, kwargs = self.tasks.get()
            if func is None:
                break
            try:
                result = func(*args, **kwargs)
                self.results.put(("success", result))
            except Exception as e:
                self.results.put(("error", str(e)))
            finally:
                self.tasks.task_done()
    
    def submit(self, func: Callable, *args, **kwargs) -> None:
        self.tasks.put((func, args, kwargs))
    
    def wait(self) -> None:
        self.tasks.join()
    
    def get_results(self) -> list:
        results = []
        while not self.results.empty():
            results.append(self.results.get())
        return results
    
    def shutdown(self) -> None:
        for _ in self.workers:
            self.tasks.put((None, None, None))

# Uso
def process(x):
    time.sleep(0.1)
    return x * 2

pool = WorkerPool(4)

for i in range(10):
    pool.submit(process, i)

pool.wait()
print(pool.get_results())
pool.shutdown()
```

### 6.2 Timer

```python
import threading

def delayed_task():
    print("Tarefa executada após delay!")

# Executar após 3 segundos
timer = threading.Timer(3.0, delayed_task)
timer.start()

# Pode cancelar antes de executar
# timer.cancel()

print("Timer iniciado...")
```

### 6.3 Periodic Task

```python
import threading
import time

class PeriodicTask:
    """Execute a task periodically."""
    
    def __init__(self, interval: float, func, *args, **kwargs):
        self.interval = interval
        self.func = func
        self.args = args
        self.kwargs = kwargs
        self.running = False
        self.thread = None
    
    def _run(self):
        while self.running:
            self.func(*self.args, **self.kwargs)
            time.sleep(self.interval)
    
    def start(self):
        self.running = True
        self.thread = threading.Thread(target=self._run, daemon=True)
        self.thread.start()
    
    def stop(self):
        self.running = False
        if self.thread:
            self.thread.join()

# Uso
def heartbeat():
    print(f"Heartbeat: {time.strftime('%H:%M:%S')}")

task = PeriodicTask(2.0, heartbeat)
task.start()

time.sleep(10)
task.stop()
print("Parado")
```

---

## 7. Boas Práticas

```python
import threading

# 1. Sempre use with para locks
lock = threading.Lock()
with lock:
    # código protegido
    pass

# 2. Evite deadlocks (ordem consistente de locks)
lock1 = threading.Lock()
lock2 = threading.Lock()

# ❌ Thread A: lock1 -> lock2, Thread B: lock2 -> lock1
# ✅ Ambas: lock1 -> lock2

# 3. Use timeout em joins
thread.join(timeout=5.0)
if thread.is_alive():
    print("Thread ainda rodando!")

# 4. Prefira ThreadPoolExecutor para pools
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=4) as executor:
    results = executor.map(func, items)

# 5. Use Queue para comunicação
# Não compartilhe variáveis mutáveis diretamente
```

---

## 8. Referência Rápida

### Criação

| Código | Descrição |
|--------|-----------|
| `Thread(target=func)` | Criar thread |
| `thread.start()` | Iniciar thread |
| `thread.join()` | Aguardar conclusão |
| `thread.is_alive()` | Thread rodando? |

### Sincronização

| Objeto | Uso |
|--------|-----|
| `Lock` | Exclusão mútua básica |
| `RLock` | Lock reentrante |
| `Semaphore` | Controle de recursos |
| `Event` | Sinalização |
| `Condition` | Espera condicional |
| `Queue` | Fila thread-safe |

### ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=4) as executor:
    future = executor.submit(func, arg)
    results = executor.map(func, items)
```

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/threading.html)
- [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)

---

[← logging](logging.md) | [Voltar ao Índice](PythonBook.md)

