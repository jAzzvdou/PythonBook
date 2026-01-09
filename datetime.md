# 📅 datetime

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo datetime?

O módulo **datetime** fornece classes para manipulação de datas e horas. É o módulo padrão do Python para trabalhar com informações temporais.

### Importação

```python
from datetime import datetime, date, time, timedelta
```

---

## 1. Classes Principais

### 1.1 date - Apenas Data

```python
from datetime import date

# Data atual
today = date.today()
print(today)  # 2024-01-15

# Criar data específica
d = date(2024, 1, 15)
print(d.year)   # 2024
print(d.month)  # 1
print(d.day)    # 15

# Dia da semana (0=segunda, 6=domingo)
print(d.weekday())    # 0
print(d.isoweekday()) # 1 (1=segunda, 7=domingo)

# Dia do ano
print(d.timetuple().tm_yday)  # 15

# Criar a partir de string
d = date.fromisoformat("2024-01-15")
```

### 1.2 time - Apenas Hora

```python
from datetime import time

# Criar horário
t = time(14, 30, 45)  # 14:30:45
print(t.hour)    # 14
print(t.minute)  # 30
print(t.second)  # 45

# Com microssegundos
t = time(14, 30, 45, 123456)
print(t.microsecond)  # 123456

# Criar a partir de string
t = time.fromisoformat("14:30:45")
```

### 1.3 datetime - Data e Hora

```python
from datetime import datetime

# Data e hora atual
now = datetime.now()
print(now)  # 2024-01-15 14:30:45.123456

# UTC
utc_now = datetime.utcnow()

# Criar específico
dt = datetime(2024, 1, 15, 14, 30, 45)
print(dt)

# Acessar componentes
print(dt.year)        # 2024
print(dt.month)       # 1
print(dt.day)         # 15
print(dt.hour)        # 14
print(dt.minute)      # 30
print(dt.second)      # 45
print(dt.microsecond) # 0

# Extrair date e time
print(dt.date())  # 2024-01-15
print(dt.time())  # 14:30:45
```

---

## 2. Formatação e Parsing

### 2.1 Formatar (strftime)

```python
from datetime import datetime

dt = datetime(2024, 1, 15, 14, 30, 45)

# Formatação
print(dt.strftime("%d/%m/%Y"))          # 15/01/2024
print(dt.strftime("%d/%m/%Y %H:%M:%S")) # 15/01/2024 14:30:45
print(dt.strftime("%d de %B de %Y"))    # 15 de January de 2024
print(dt.strftime("%A, %d %b %Y"))      # Monday, 15 Jan 2024

# ISO format
print(dt.isoformat())  # 2024-01-15T14:30:45
```

### 2.2 Parse (strptime)

```python
from datetime import datetime

# String para datetime
dt = datetime.strptime("15/01/2024", "%d/%m/%Y")
print(dt)  # 2024-01-15 00:00:00

dt = datetime.strptime("15/01/2024 14:30:45", "%d/%m/%Y %H:%M:%S")
print(dt)  # 2024-01-15 14:30:45

# ISO format
dt = datetime.fromisoformat("2024-01-15T14:30:45")
```

### 2.3 Códigos de Formatação

| Código | Significado | Exemplo |
|--------|-------------|---------|
| `%Y` | Ano 4 dígitos | 2024 |
| `%y` | Ano 2 dígitos | 24 |
| `%m` | Mês (01-12) | 01 |
| `%d` | Dia (01-31) | 15 |
| `%H` | Hora 24h (00-23) | 14 |
| `%I` | Hora 12h (01-12) | 02 |
| `%M` | Minuto (00-59) | 30 |
| `%S` | Segundo (00-59) | 45 |
| `%p` | AM/PM | PM |
| `%A` | Dia da semana | Monday |
| `%a` | Dia abreviado | Mon |
| `%B` | Mês por extenso | January |
| `%b` | Mês abreviado | Jan |
| `%j` | Dia do ano | 015 |
| `%W` | Semana do ano | 03 |

---

## 3. Aritmética com Datas (timedelta)

```python
from datetime import datetime, timedelta

now = datetime.now()

# Adicionar tempo
future = now + timedelta(days=7)
future = now + timedelta(hours=3)
future = now + timedelta(minutes=30)
future = now + timedelta(weeks=2)

# Subtrair tempo
past = now - timedelta(days=30)

# Combinado
delta = timedelta(days=1, hours=2, minutes=30)
result = now + delta

# Diferença entre datas
dt1 = datetime(2024, 1, 1)
dt2 = datetime(2024, 12, 31)

diff = dt2 - dt1
print(diff.days)          # 365
print(diff.seconds)       # 0
print(diff.total_seconds()) # 31536000.0

# Criar timedelta
delta = timedelta(
    weeks=1,
    days=5,
    hours=3,
    minutes=30,
    seconds=45
)
print(delta)  # 12 days, 3:30:45
```

---

## 4. Comparações

```python
from datetime import datetime

dt1 = datetime(2024, 1, 15)
dt2 = datetime(2024, 6, 20)
dt3 = datetime(2024, 1, 15)

print(dt1 < dt2)   # True
print(dt1 > dt2)   # False
print(dt1 == dt3)  # True
print(dt1 != dt2)  # True
print(dt1 <= dt3)  # True

# min/max
dates = [
    datetime(2024, 1, 1),
    datetime(2024, 6, 15),
    datetime(2024, 3, 10)
]
print(min(dates))  # 2024-01-01
print(max(dates))  # 2024-06-15
```

---

## 5. Timezones

```python
from datetime import datetime, timezone, timedelta

# UTC
utc = timezone.utc
dt_utc = datetime.now(utc)
print(dt_utc)

# Timezone customizado
sp_tz = timezone(timedelta(hours=-3))  # São Paulo (UTC-3)
dt_sp = datetime.now(sp_tz)
print(dt_sp)

# Converter entre timezones
dt_utc = datetime.now(timezone.utc)
dt_sp = dt_utc.astimezone(sp_tz)
print(f"UTC: {dt_utc}")
print(f"SP:  {dt_sp}")

# Adicionar timezone a datetime naive
dt_naive = datetime(2024, 1, 15, 14, 30)
dt_aware = dt_naive.replace(tzinfo=timezone.utc)
```

### Com pytz (mais completo)

```python
# pip install pytz
import pytz
from datetime import datetime

# Listar timezones
print(pytz.all_timezones[:5])

# Usar timezone
sp_tz = pytz.timezone("America/Sao_Paulo")
ny_tz = pytz.timezone("America/New_York")

dt_sp = datetime.now(sp_tz)
dt_ny = dt_sp.astimezone(ny_tz)

print(f"SP: {dt_sp}")
print(f"NY: {dt_ny}")
```

---

## 6. Exemplos Práticos

### 6.1 Calcular Idade

```python
from datetime import datetime, date

def calculate_age(birth_date: date) -> int:
    """Calculate age from birth date."""
    today = date.today()
    age = today.year - birth_date.year
    
    # Ajustar se ainda não fez aniversário este ano
    if (today.month, today.day) < (birth_date.month, birth_date.day):
        age -= 1
    
    return age

# Uso
birth = date(1990, 5, 15)
print(f"Idade: {calculate_age(birth)} anos")
```

### 6.2 Dias Úteis

```python
from datetime import datetime, date, timedelta
from typing import List

def get_business_days(start: date, end: date) -> List[date]:
    """Get business days between two dates."""
    days = []
    current = start
    
    while current <= end:
        if current.weekday() < 5:  # 0-4 = seg-sex
            days.append(current)
        current += timedelta(days=1)
    
    return days

def add_business_days(start: date, days: int) -> date:
    """Add N business days to a date."""
    result = start
    added = 0
    
    while added < days:
        result += timedelta(days=1)
        if result.weekday() < 5:
            added += 1
    
    return result

# Uso
start = date(2024, 1, 1)
end = date(2024, 1, 31)

business_days = get_business_days(start, end)
print(f"Dias úteis em janeiro: {len(business_days)}")

deadline = add_business_days(date.today(), 10)
print(f"10 dias úteis a partir de hoje: {deadline}")
```

### 6.3 Formatar para Humanos

```python
from datetime import datetime, timedelta

def time_ago(dt: datetime) -> str:
    """Convert datetime to human readable format."""
    now = datetime.now()
    diff = now - dt
    
    seconds = diff.total_seconds()
    
    if seconds < 60:
        return "agora mesmo"
    elif seconds < 3600:
        minutes = int(seconds / 60)
        return f"há {minutes} minuto{'s' if minutes > 1 else ''}"
    elif seconds < 86400:
        hours = int(seconds / 3600)
        return f"há {hours} hora{'s' if hours > 1 else ''}"
    elif seconds < 604800:
        days = int(seconds / 86400)
        return f"há {days} dia{'s' if days > 1 else ''}"
    else:
        return dt.strftime("%d/%m/%Y")

# Uso
print(time_ago(datetime.now() - timedelta(minutes=5)))   # há 5 minutos
print(time_ago(datetime.now() - timedelta(hours=3)))     # há 3 horas
print(time_ago(datetime.now() - timedelta(days=2)))      # há 2 dias
```

### 6.4 Próximo Dia da Semana

```python
from datetime import datetime, timedelta

def next_weekday(d: datetime, weekday: int) -> datetime:
    """
    Get next occurrence of weekday.
    weekday: 0=Monday, 6=Sunday
    """
    days_ahead = weekday - d.weekday()
    if days_ahead <= 0:
        days_ahead += 7
    return d + timedelta(days=days_ahead)

# Uso
today = datetime.now()
next_monday = next_weekday(today, 0)
next_friday = next_weekday(today, 4)

print(f"Próxima segunda: {next_monday.strftime('%d/%m/%Y')}")
print(f"Próxima sexta: {next_friday.strftime('%d/%m/%Y')}")
```

### 6.5 Primeiro e Último Dia do Mês

```python
from datetime import datetime, date
import calendar

def get_month_range(year: int, month: int) -> tuple:
    """Get first and last day of a month."""
    first_day = date(year, month, 1)
    last_day_num = calendar.monthrange(year, month)[1]
    last_day = date(year, month, last_day_num)
    return first_day, last_day

# Uso
year, month = 2024, 2
first, last = get_month_range(year, month)
print(f"Fevereiro 2024: {first} até {last}")
```

---

## 7. Referência Rápida

### Criação

| Código | Descrição |
|--------|-----------|
| `date.today()` | Data atual |
| `datetime.now()` | Data e hora atual |
| `date(2024, 1, 15)` | Data específica |
| `datetime(2024, 1, 15, 14, 30)` | Data e hora específica |

### Formatação

| Código | Descrição |
|--------|-----------|
| `dt.strftime("%d/%m/%Y")` | Formatar para string |
| `datetime.strptime(s, fmt)` | Parse de string |
| `dt.isoformat()` | Formato ISO |

### Aritmética

| Código | Descrição |
|--------|-----------|
| `dt + timedelta(days=7)` | Adicionar tempo |
| `dt2 - dt1` | Diferença entre datas |
| `timedelta(days=1, hours=2)` | Criar intervalo |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/datetime.html)
- [strftime Cheat Sheet](https://strftime.org/)

---

[← json](json.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: time →](time.md)

