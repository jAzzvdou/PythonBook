# 🏹 Arrow

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Arrow?

**Arrow** é uma biblioteca que oferece uma maneira mais intuitiva e amigável de trabalhar com datas e horas em Python. É uma alternativa mais poderosa e simples ao módulo `datetime` padrão.

### Por que usar Arrow?

- **Simplicidade**: API mais intuitiva que datetime
- **Timezone**: Manipulação fácil de fusos horários
- **Parsing**: Parse de strings de data mais flexível
- **Humanização**: "há 2 horas", "em 3 dias"
- **Imutabilidade**: Objetos Arrow são imutáveis

### Instalação

```bash
pip install arrow
```

### Importação

```python
import arrow
```

---

## 1. Criando Objetos Arrow

### 1.1 Data/Hora Atual

```python
import arrow

# Agora (UTC)
now_utc = arrow.utcnow()
print(now_utc)  # 2024-01-15T10:30:00+00:00

# Agora (local)
now_local = arrow.now()
print(now_local)  # 2024-01-15T07:30:00-03:00

# Agora em timezone específico
now_sp = arrow.now("America/Sao_Paulo")
now_ny = arrow.now("America/New_York")
now_tokyo = arrow.now("Asia/Tokyo")
```

### 1.2 A partir de Valores

```python
import arrow

# A partir de ano, mês, dia
dt = arrow.Arrow(2024, 1, 15)
print(dt)  # 2024-01-15T00:00:00+00:00

# Com hora
dt = arrow.Arrow(2024, 1, 15, 14, 30, 45)
print(dt)  # 2024-01-15T14:30:45+00:00

# Com timezone
dt = arrow.Arrow(2024, 1, 15, 14, 30, tzinfo="America/Sao_Paulo")
```

### 1.3 A partir de String (Parse)

```python
import arrow

# Parse automático
dt = arrow.get("2024-01-15")
dt = arrow.get("2024-01-15 14:30:00")
dt = arrow.get("January 15, 2024")
dt = arrow.get("15/01/2024", "DD/MM/YYYY")

# Formatos específicos
dt = arrow.get("15-01-2024", "DD-MM-YYYY")
dt = arrow.get("Jan 15, 2024 2:30 PM", "MMM D, YYYY h:mm A")

# ISO format
dt = arrow.get("2024-01-15T14:30:00+00:00")
```

### 1.4 A partir de Timestamp

```python
import arrow

# Timestamp Unix (segundos)
dt = arrow.get(1705323000)
print(dt)  # 2024-01-15T10:30:00+00:00

# Timestamp em milissegundos
dt = arrow.get(1705323000000 / 1000)
```

### 1.5 A partir de datetime

```python
import arrow
from datetime import datetime

# A partir de datetime Python
py_dt = datetime(2024, 1, 15, 14, 30)
arrow_dt = arrow.get(py_dt)
```

---

## 2. Acessando Componentes

```python
import arrow

dt = arrow.get("2024-01-15 14:30:45")

# Componentes de data
print(dt.year)       # 2024
print(dt.month)      # 1
print(dt.day)        # 15

# Componentes de hora
print(dt.hour)       # 14
print(dt.minute)     # 30
print(dt.second)     # 45

# Dia da semana (0=segunda, 6=domingo)
print(dt.weekday())  # 0 (segunda-feira)

# Número da semana
print(dt.isocalendar())  # (2024, 3, 1)

# Timestamp
print(dt.timestamp())     # 1705329045.0
print(dt.int_timestamp)   # 1705329045

# datetime Python
print(dt.datetime)        # datetime object
print(dt.date())          # date object
print(dt.time())          # time object
```

---

## 3. Formatação

### 3.1 Formatos Padrão

```python
import arrow

dt = arrow.get("2024-01-15 14:30:45")

# ISO format
print(dt.isoformat())  # 2024-01-15T14:30:45+00:00

# Formato customizado
print(dt.format("YYYY-MM-DD"))           # 2024-01-15
print(dt.format("DD/MM/YYYY"))           # 15/01/2024
print(dt.format("DD/MM/YYYY HH:mm:ss"))  # 15/01/2024 14:30:45
print(dt.format("MMMM D, YYYY"))         # January 15, 2024
print(dt.format("dddd, D [de] MMMM"))    # Monday, 15 de January
```

### 3.2 Tokens de Formatação

| Token | Descrição | Exemplo |
|-------|-----------|---------|
| YYYY | Ano 4 dígitos | 2024 |
| YY | Ano 2 dígitos | 24 |
| MM | Mês 2 dígitos | 01 |
| M | Mês | 1 |
| MMMM | Mês por extenso | January |
| MMM | Mês abreviado | Jan |
| DD | Dia 2 dígitos | 15 |
| D | Dia | 15 |
| dddd | Dia da semana | Monday |
| ddd | Dia abreviado | Mon |
| HH | Hora 24h | 14 |
| hh | Hora 12h | 02 |
| mm | Minutos | 30 |
| ss | Segundos | 45 |
| A | AM/PM | PM |
| ZZ | Timezone | -03:00 |

### 3.3 Localização

```python
import arrow

dt = arrow.now()

# Formato localizado
print(dt.format("dddd, D [de] MMMM [de] YYYY", locale="pt_BR"))
# segunda-feira, 15 de janeiro de 2024

print(dt.format("MMMM D, YYYY", locale="es"))
# enero 15, 2024

print(dt.format("D MMMM YYYY", locale="fr"))
# 15 janvier 2024
```

---

## 4. Manipulação de Datas

### 4.1 Shift (Deslocar)

```python
import arrow

dt = arrow.now()

# Adicionar tempo
future = dt.shift(days=5)
future = dt.shift(weeks=2)
future = dt.shift(months=1)
future = dt.shift(years=1)
future = dt.shift(hours=3, minutes=30)

# Subtrair tempo (valores negativos)
past = dt.shift(days=-5)
past = dt.shift(months=-1)

# Combinado
dt = dt.shift(months=1, days=15, hours=2)
```

### 4.2 Replace (Substituir)

```python
import arrow

dt = arrow.get("2024-01-15 14:30:00")

# Substituir componentes
new_dt = dt.replace(year=2025)
new_dt = dt.replace(month=6, day=20)
new_dt = dt.replace(hour=10, minute=0, second=0)

# Substituir timezone
new_dt = dt.replace(tzinfo="America/Sao_Paulo")
```

### 4.3 Floor e Ceil (Arredondar)

```python
import arrow

dt = arrow.get("2024-01-15 14:37:45")

# Arredondar para baixo (início do período)
print(dt.floor("hour"))   # 2024-01-15T14:00:00
print(dt.floor("day"))    # 2024-01-15T00:00:00
print(dt.floor("week"))   # 2024-01-15T00:00:00 (segunda)
print(dt.floor("month"))  # 2024-01-01T00:00:00
print(dt.floor("year"))   # 2024-01-01T00:00:00

# Arredondar para cima (fim do período)
print(dt.ceil("hour"))    # 2024-01-15T14:59:59.999999
print(dt.ceil("day"))     # 2024-01-15T23:59:59.999999
print(dt.ceil("month"))   # 2024-01-31T23:59:59.999999
```

### 4.4 Span (Intervalo)

```python
import arrow

dt = arrow.get("2024-01-15 14:30:00")

# Obter início e fim do período
start, end = dt.span("day")
print(f"Dia: {start} até {end}")

start, end = dt.span("week")
print(f"Semana: {start} até {end}")

start, end = dt.span("month")
print(f"Mês: {start} até {end}")
```

---

## 5. Timezones

```python
import arrow

# Criar com timezone
dt = arrow.now("America/Sao_Paulo")
print(dt)  # 2024-01-15T11:30:00-03:00

# Converter para outro timezone
dt_utc = dt.to("UTC")
dt_tokyo = dt.to("Asia/Tokyo")
dt_ny = dt.to("America/New_York")

print(f"São Paulo: {dt}")
print(f"UTC: {dt_utc}")
print(f"Tokyo: {dt_tokyo}")
print(f"New York: {dt_ny}")

# Listar timezones disponíveis
import pytz
print(pytz.all_timezones)  # lista completa
```

---

## 6. Humanização

A humanização converte datas em texto legível como "há 2 horas".

```python
import arrow

now = arrow.now()
past = now.shift(hours=-2)
future = now.shift(days=3)

# Humanizar
print(past.humanize())           # "2 hours ago"
print(future.humanize())         # "in 3 days"

# Em português
print(past.humanize(locale="pt_BR"))    # "há 2 horas"
print(future.humanize(locale="pt_BR"))  # "em 3 dias"

# Relativo a outra data
other = now.shift(days=-5)
print(past.humanize(other))      # "in 4 days"

# Granularidade
very_past = now.shift(years=-2, months=-3, days=-5)
print(very_past.humanize(granularity="day"))    # "2 years ago"
print(very_past.humanize(granularity=["year", "month"]))  # "2 years and 3 months ago"
```

---

## 7. Comparações

```python
import arrow

dt1 = arrow.get("2024-01-15")
dt2 = arrow.get("2024-01-20")
dt3 = arrow.get("2024-01-15")

# Comparações
print(dt1 < dt2)   # True
print(dt1 > dt2)   # False
print(dt1 == dt3)  # True
print(dt1 != dt2)  # True
print(dt1 <= dt3)  # True

# Diferença entre datas
diff = dt2 - dt1
print(diff.days)       # 5
print(diff.seconds)    # 0
print(diff.total_seconds())  # 432000.0
```

---

## 8. Ranges (Intervalos)

```python
import arrow

start = arrow.get("2024-01-01")
end = arrow.get("2024-01-10")

# Gerar range de datas
for dt in arrow.Arrow.range("day", start, end):
    print(dt.format("YYYY-MM-DD"))

# Range de horas
start = arrow.get("2024-01-15 08:00")
end = arrow.get("2024-01-15 12:00")

for dt in arrow.Arrow.range("hour", start, end):
    print(dt.format("HH:mm"))

# Range de meses
start = arrow.get("2024-01-01")
end = arrow.get("2024-06-01")

for dt in arrow.Arrow.range("month", start, end):
    print(dt.format("MMMM YYYY"))
```

---

## 9. Exemplos Práticos

### 9.1 Calcular Idade

```python
import arrow

def calculate_age(birth_date: str) -> int:
    """Calculate age from birth date."""
    birth = arrow.get(birth_date)
    today = arrow.now()
    
    age = today.year - birth.year
    
    # Ajustar se ainda não fez aniversário este ano
    if (today.month, today.day) < (birth.month, birth.day):
        age -= 1
    
    return age

# Uso
age = calculate_age("1990-05-15")
print(f"Idade: {age} anos")
```

### 9.2 Dias Úteis

```python
import arrow
from typing import List

def get_business_days(start: str, end: str) -> List[arrow.Arrow]:
    """Get business days between two dates."""
    start_dt = arrow.get(start)
    end_dt = arrow.get(end)
    
    business_days = []
    
    for dt in arrow.Arrow.range("day", start_dt, end_dt):
        # 0-4 = segunda a sexta
        if dt.weekday() < 5:
            business_days.append(dt)
    
    return business_days

# Uso
days = get_business_days("2024-01-01", "2024-01-15")
print(f"Dias úteis: {len(days)}")
for day in days:
    print(day.format("dddd, DD/MM/YYYY", locale="pt_BR"))
```

### 9.3 Converter Fuso Horário

```python
import arrow

def convert_meeting_time(time_str: str, from_tz: str, to_tz: str) -> str:
    """Convert meeting time between timezones."""
    dt = arrow.get(time_str).replace(tzinfo=from_tz)
    converted = dt.to(to_tz)
    
    return converted.format("DD/MM/YYYY HH:mm (ZZ)")

# Reunião às 15h em São Paulo, qual horário em Tokyo?
result = convert_meeting_time(
    "2024-01-15 15:00",
    "America/Sao_Paulo",
    "Asia/Tokyo"
)
print(f"Horário em Tokyo: {result}")
```

### 9.4 Relatório de Período

```python
import arrow

def period_report(start: str, end: str) -> dict:
    """Generate period report."""
    start_dt = arrow.get(start)
    end_dt = arrow.get(end)
    
    diff = end_dt - start_dt
    
    return {
        "start": start_dt.format("DD/MM/YYYY"),
        "end": end_dt.format("DD/MM/YYYY"),
        "days": diff.days,
        "weeks": diff.days // 7,
        "months": (end_dt.year - start_dt.year) * 12 + (end_dt.month - start_dt.month),
        "humanized": end_dt.humanize(start_dt, locale="pt_BR")
    }

# Uso
report = period_report("2024-01-01", "2024-06-30")
for key, value in report.items():
    print(f"{key}: {value}")
```

---

## 10. Referência Rápida

| Operação | Código |
|----------|--------|
| Agora UTC | `arrow.utcnow()` |
| Agora local | `arrow.now()` |
| Parse string | `arrow.get("2024-01-15")` |
| Parse com formato | `arrow.get("15/01/2024", "DD/MM/YYYY")` |
| Formatar | `dt.format("DD/MM/YYYY")` |
| Adicionar tempo | `dt.shift(days=5)` |
| Subtrair tempo | `dt.shift(days=-5)` |
| Converter timezone | `dt.to("America/Sao_Paulo")` |
| Humanizar | `dt.humanize(locale="pt_BR")` |
| Início do dia | `dt.floor("day")` |
| Fim do dia | `dt.ceil("day")` |
| Timestamp | `dt.timestamp()` |

---

## Referências

- [Documentação Oficial](https://arrow.readthedocs.io/)
- [Lista de Timezones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

---

[← SQLAlchemy](SQLAlchemy.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: pathlib →](pathlib.md)

