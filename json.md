# 📋 json

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo json?

O módulo **json** permite trabalhar com dados no formato JSON (JavaScript Object Notation), um formato de texto amplamente usado para troca de dados entre aplicações, APIs e configurações.

### Importação

```python
import json
```

---

## 1. Conversão Básica

### 1.1 Python para JSON (Serialização)

```python
import json

# Dicionário para JSON string
data = {
    "nome": "João",
    "idade": 30,
    "ativo": True,
    "hobbies": ["leitura", "música"],
    "endereco": {"cidade": "SP", "cep": "01234-567"}
}

json_string = json.dumps(data)
print(json_string)
# {"nome": "João", "idade": 30, "ativo": true, ...}

# Com formatação (pretty print)
json_pretty = json.dumps(data, indent=4)
print(json_pretty)

# Com ordenação de chaves
json_sorted = json.dumps(data, indent=4, sort_keys=True)
print(json_sorted)
```

### 1.2 JSON para Python (Deserialização)

```python
import json

json_string = '{"nome": "Maria", "idade": 25, "ativo": true}'

# JSON string para dicionário
data = json.loads(json_string)
print(data["nome"])   # Maria
print(data["idade"])  # 25
print(type(data))     # <class 'dict'>
```

### 1.3 Tabela de Conversão

| JSON | Python |
|------|--------|
| object | dict |
| array | list |
| string | str |
| number (int) | int |
| number (real) | float |
| true | True |
| false | False |
| null | None |

---

## 2. Trabalhando com Arquivos

### 2.1 Salvar em Arquivo

```python
import json

data = {
    "users": [
        {"id": 1, "name": "João"},
        {"id": 2, "name": "Maria"}
    ],
    "total": 2
}

# Salvar
with open("dados.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=4, ensure_ascii=False)

print("Arquivo salvo!")
```

### 2.2 Ler de Arquivo

```python
import json

# Ler
with open("dados.json", "r", encoding="utf-8") as f:
    data = json.load(f)

print(data["users"])
print(data["total"])
```

---

## 3. Opções de Serialização

### 3.1 Parâmetros do dumps/dump

```python
import json

data = {"nome": "João", "cidade": "São Paulo"}

# ensure_ascii=False - manter caracteres Unicode
json.dumps(data, ensure_ascii=False)
# {"nome": "João", "cidade": "São Paulo"}

# indent - formatação com indentação
json.dumps(data, indent=2)

# sort_keys - ordenar chaves
json.dumps(data, sort_keys=True)

# separators - customizar separadores
json.dumps(data, separators=(",", ":"))  # compacto

# default - função para tipos não serializáveis
from datetime import datetime

def serialize_datetime(obj):
    if isinstance(obj, datetime):
        return obj.isoformat()
    raise TypeError(f"Type {type(obj)} not serializable")

data = {"created": datetime.now()}
json.dumps(data, default=serialize_datetime)
```

### 3.2 Tipos Não Serializáveis

```python
import json
from datetime import datetime, date
from decimal import Decimal

class CustomEncoder(json.JSONEncoder):
    """Custom JSON encoder for additional types."""
    
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        if isinstance(obj, date):
            return obj.strftime("%Y-%m-%d")
        if isinstance(obj, Decimal):
            return float(obj)
        if isinstance(obj, set):
            return list(obj)
        if hasattr(obj, "__dict__"):
            return obj.__dict__
        return super().default(obj)

# Uso
data = {
    "date": datetime.now(),
    "price": Decimal("19.99"),
    "tags": {"python", "json"}
}

json_str = json.dumps(data, cls=CustomEncoder, indent=2)
print(json_str)
```

---

## 4. Opções de Deserialização

### 4.1 Parâmetros do loads/load

```python
import json
from decimal import Decimal

json_str = '{"price": 19.99, "quantity": 5}'

# parse_float - função para números decimais
data = json.loads(json_str, parse_float=Decimal)
print(type(data["price"]))  # <class 'decimal.Decimal'>

# parse_int - função para inteiros
data = json.loads(json_str, parse_int=str)
print(type(data["quantity"]))  # <class 'str'>

# object_hook - função para processar dicionários
def process_dict(d):
    if "price" in d:
        d["price_formatted"] = f"R$ {d['price']:.2f}"
    return d

data = json.loads(json_str, object_hook=process_dict)
print(data["price_formatted"])  # R$ 19.99
```

### 4.2 Converter para Objeto

```python
import json
from dataclasses import dataclass
from typing import List

@dataclass
class User:
    id: int
    name: str
    email: str

def dict_to_user(d: dict) -> User:
    return User(**d)

json_str = '{"id": 1, "name": "João", "email": "joao@email.com"}'
user = json.loads(json_str, object_hook=dict_to_user)
print(user)  # User(id=1, name='João', email='joao@email.com')
```

---

## 5. Validação de JSON

```python
import json

def is_valid_json(text: str) -> bool:
    """Check if string is valid JSON."""
    try:
        json.loads(text)
        return True
    except json.JSONDecodeError:
        return False

# Testes
print(is_valid_json('{"valid": true}'))  # True
print(is_valid_json('{invalid}'))        # False
print(is_valid_json('not json'))         # False
```

---

## 6. JSON Lines (JSONL)

Formato onde cada linha é um objeto JSON válido.

```python
import json

# Escrever JSONL
records = [
    {"id": 1, "name": "João"},
    {"id": 2, "name": "Maria"},
    {"id": 3, "name": "Pedro"}
]

with open("data.jsonl", "w", encoding="utf-8") as f:
    for record in records:
        f.write(json.dumps(record, ensure_ascii=False) + "\n")

# Ler JSONL
with open("data.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        record = json.loads(line.strip())
        print(record)
```

---

## 7. Exemplos Práticos

### 7.1 Arquivo de Configuração

```python
import json
from pathlib import Path

class Config:
    """Configuration manager using JSON file."""
    
    def __init__(self, filepath: str = "config.json"):
        self.filepath = Path(filepath)
        self.data = self._load()
    
    def _load(self) -> dict:
        if self.filepath.exists():
            with open(self.filepath, "r", encoding="utf-8") as f:
                return json.load(f)
        return {}
    
    def save(self) -> None:
        with open(self.filepath, "w", encoding="utf-8") as f:
            json.dump(self.data, f, indent=4, ensure_ascii=False)
    
    def get(self, key: str, default=None):
        return self.data.get(key, default)
    
    def set(self, key: str, value) -> None:
        self.data[key] = value
        self.save()

# Uso
config = Config()
config.set("database", {"host": "localhost", "port": 5432})
config.set("debug", True)

print(config.get("database"))
print(config.get("debug"))
```

### 7.2 Cache Simples

```python
import json
import time
from pathlib import Path
from typing import Any, Optional

class JSONCache:
    """Simple JSON-based cache."""
    
    def __init__(self, filepath: str = "cache.json", ttl: int = 3600):
        self.filepath = Path(filepath)
        self.ttl = ttl  # time to live in seconds
        self._load()
    
    def _load(self) -> None:
        if self.filepath.exists():
            with open(self.filepath, "r") as f:
                self.cache = json.load(f)
        else:
            self.cache = {}
    
    def _save(self) -> None:
        with open(self.filepath, "w") as f:
            json.dump(self.cache, f)
    
    def get(self, key: str) -> Optional[Any]:
        if key in self.cache:
            entry = self.cache[key]
            if time.time() < entry["expires"]:
                return entry["value"]
            else:
                del self.cache[key]
                self._save()
        return None
    
    def set(self, key: str, value: Any) -> None:
        self.cache[key] = {
            "value": value,
            "expires": time.time() + self.ttl
        }
        self._save()

# Uso
cache = JSONCache(ttl=60)  # 60 segundos
cache.set("user_1", {"name": "João", "email": "joao@email.com"})
print(cache.get("user_1"))
```

### 7.3 Exportar Dados para JSON

```python
import json
from datetime import datetime
from decimal import Decimal

class DataExporter:
    """Export data to JSON format."""
    
    class Encoder(json.JSONEncoder):
        def default(self, obj):
            if isinstance(obj, datetime):
                return obj.isoformat()
            if isinstance(obj, Decimal):
                return str(obj)
            if hasattr(obj, "to_dict"):
                return obj.to_dict()
            return super().default(obj)
    
    @staticmethod
    def to_json(data, filepath: str = None, pretty: bool = True) -> str:
        """Convert data to JSON string and optionally save to file."""
        indent = 4 if pretty else None
        json_str = json.dumps(
            data,
            cls=DataExporter.Encoder,
            indent=indent,
            ensure_ascii=False
        )
        
        if filepath:
            with open(filepath, "w", encoding="utf-8") as f:
                f.write(json_str)
        
        return json_str

# Uso
data = {
    "report": "Sales Report",
    "generated_at": datetime.now(),
    "total": Decimal("15432.99"),
    "items": [
        {"product": "A", "quantity": 100},
        {"product": "B", "quantity": 200}
    ]
}

json_str = DataExporter.to_json(data, "report.json")
print(json_str)
```

### 7.4 Mesclar JSON

```python
import json
from typing import Dict, Any

def merge_json(base: Dict, override: Dict) -> Dict:
    """Deep merge two dictionaries."""
    result = base.copy()
    
    for key, value in override.items():
        if key in result and isinstance(result[key], dict) and isinstance(value, dict):
            result[key] = merge_json(result[key], value)
        else:
            result[key] = value
    
    return result

# Uso
config_default = {
    "database": {"host": "localhost", "port": 5432},
    "debug": False,
    "log_level": "INFO"
}

config_custom = {
    "database": {"port": 5433},
    "debug": True
}

config = merge_json(config_default, config_custom)
print(json.dumps(config, indent=2))
# {
#   "database": {"host": "localhost", "port": 5433},
#   "debug": true,
#   "log_level": "INFO"
# }
```

---

## 8. Referência Rápida

| Função | Descrição |
|--------|-----------|
| `json.dumps(obj)` | Python → JSON string |
| `json.loads(str)` | JSON string → Python |
| `json.dump(obj, file)` | Python → arquivo JSON |
| `json.load(file)` | Arquivo JSON → Python |

| Parâmetro | Descrição |
|-----------|-----------|
| `indent` | Indentação (pretty print) |
| `sort_keys` | Ordenar chaves |
| `ensure_ascii` | Manter Unicode (False) |
| `default` | Função para tipos customizados |
| `cls` | Encoder customizado |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/json.html)
- [JSON.org](https://www.json.org/)

---

[← re](re.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: datetime →](datetime.md)

