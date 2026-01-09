# 📐 Boas Práticas de Programação em Python

[← Voltar ao Índice](PythonBook.md)

---

## Introdução

Escrever código Python não é apenas fazer o programa funcionar - é escrever código **legível**, **manutenível** e **eficiente**. Este capítulo apresenta as convenções e práticas recomendadas pela comunidade Python.

---

## 1. Convenções de Nomenclatura

### 1.1 Variáveis

Use **snake_case** para nomes de variáveis. Sempre inclua type hints para maior clareza.

```python
# ✅ Correto
user_name: str = "João"
total_amount: float = 150.50
is_active: bool = True
item_count: int = 42

# ❌ Incorreto
userName = "João"        # camelCase não é Python
x = 150.50               # nome não descritivo
flag = True              # nome vago
```

### 1.2 Constantes

Use **SCREAMING_SNAKE_CASE** para constantes.

```python
# ✅ Correto
MAX_CONNECTIONS: int = 100
DATABASE_URL: str = "postgresql://localhost/db"
PI_VALUE: float = 3.14159
DEFAULT_TIMEOUT: int = 30

# ❌ Incorreto
maxConnections = 100     # não segue o padrão
Max_Connections = 100    # mistura de estilos
```

### 1.3 Funções

Use **snake_case** para funções. Inclua type hints para parâmetros e retorno.

```python
# ✅ Correto
def calculate_total_price(unit_price: float, quantity: int) -> float:
    """Calcula o preço total de um produto."""
    return unit_price * quantity

def get_user_by_id(user_id: int) -> dict:
    """Retorna um usuário pelo ID."""
    return {"id": user_id, "name": "João"}

# ❌ Incorreto
def calculateTotalPrice(price, qty):  # camelCase, sem types
    return price * qty
```

### 1.4 Classes

Use **PascalCase** para nomes de classes.

```python
# ✅ Correto
class UserAccount:
    """Representa uma conta de usuário."""
    pass

class DatabaseConnection:
    """Gerencia conexão com banco de dados."""
    pass

# ❌ Incorreto
class user_account:     # snake_case não é para classes
    pass

class userAccount:      # camelCase não é Python
    pass
```

### 1.5 Métodos e Atributos Privados

Use underscore `_` para indicar uso interno.

```python
class BankAccount:
    def __init__(self, balance: float) -> None:
        self._balance: float = balance      # atributo "protegido"
        self.__secret: str = "hidden"       # atributo "privado" (name mangling)
    
    def _validate_amount(self, amount: float) -> bool:
        """Método interno para validação."""
        return amount > 0
    
    def deposit(self, amount: float) -> None:
        """Método público para depósito."""
        if self._validate_amount(amount):
            self._balance += amount
```

---

## 2. Idioma

> 💡 **Recomendação**: Escreva todo o código em **inglês** - nomes de variáveis, funções, classes, comentários e docstrings.

```python
# ✅ Correto - em inglês
def calculate_discount(price: float, percentage: float) -> float:
    """Calculate the discount amount for a given price."""
    return price * (percentage / 100)

# ❌ Evitar - mistura de idiomas
def calcular_desconto(preco: float, porcentagem: float) -> float:
    """Calcula o valor do desconto."""
    return preco * (porcentagem / 100)
```

---

## 3. Documentação (Docstrings)

### 3.1 Formato Google Style

Toda função deve ter uma docstring explicando o que faz, seus parâmetros e retorno.

```python
def send_email(
    recipient: str,
    subject: str,
    body: str,
    attachments: list[str] | None = None
) -> bool:
    """
    Send an email to the specified recipient.
    
    Args:
        recipient: Email address of the recipient.
        subject: Subject line of the email.
        body: Main content of the email.
        attachments: Optional list of file paths to attach.
    
    Returns:
        True if email was sent successfully, False otherwise.
    
    Raises:
        ValueError: If recipient email is invalid.
        ConnectionError: If unable to connect to email server.
    
    Example:
        >>> send_email("user@example.com", "Hello", "Test message")
        True
    """
    # implementação aqui
    return True
```

### 3.2 Docstrings para Classes

```python
class DataProcessor:
    """
    Process and transform data from various sources.
    
    This class provides methods to load, clean, and transform data
    from CSV, JSON, and database sources.
    
    Attributes:
        source_path: Path to the data source.
        encoding: Character encoding for text files.
    
    Example:
        >>> processor = DataProcessor("data.csv")
        >>> processor.load()
        >>> processor.clean()
    """
    
    def __init__(self, source_path: str, encoding: str = "utf-8") -> None:
        """
        Initialize the DataProcessor.
        
        Args:
            source_path: Path to the data source file.
            encoding: Character encoding (default: utf-8).
        """
        self.source_path: str = source_path
        self.encoding: str = encoding
```

---

## 4. Estrutura e Organização

### 4.1 Tamanho de Funções e Métodos

> ⚠️ **Regra**: Funções e métodos devem ter no **máximo 75 linhas**.

Se uma função está muito longa, divida em funções menores:

```python
# ❌ Função muito longa (exemplo simplificado)
def process_order(order: dict) -> dict:
    # 100+ linhas de código fazendo várias coisas
    pass

# ✅ Funções divididas por responsabilidade
def validate_order(order: dict) -> bool:
    """Validate order data."""
    return all(key in order for key in ["customer", "items", "total"])

def calculate_shipping(order: dict) -> float:
    """Calculate shipping cost based on order."""
    return order["total"] * 0.1

def apply_discount(order: dict) -> dict:
    """Apply available discounts to order."""
    order["discount"] = order["total"] * 0.05
    return order

def process_order(order: dict) -> dict:
    """Process a complete order."""
    if not validate_order(order):
        raise ValueError("Invalid order")
    
    order["shipping"] = calculate_shipping(order)
    order = apply_discount(order)
    return order
```

### 4.2 Ordem de Importações

Siga a ordem: **biblioteca padrão** → **terceiros** → **locais**.

```python
# 1. Biblioteca padrão
import os
import sys
from datetime import datetime
from pathlib import Path

# 2. Bibliotecas de terceiros
import pandas as pd
import numpy as np
from requests import Session

# 3. Importações locais
from myproject.utils import helper
from myproject.models import User
```

### 4.3 Espaçamento

```python
# Duas linhas em branco entre funções de nível superior
def function_one() -> None:
    pass


def function_two() -> None:
    pass


class MyClass:
    # Uma linha em branco entre métodos
    def method_one(self) -> None:
        pass
    
    def method_two(self) -> None:
        pass
```

---

## 5. Type Hints (Dicas de Tipo)

### 5.1 Tipos Básicos

```python
# Tipos primitivos
name: str = "João"
age: int = 30
price: float = 19.99
is_active: bool = True

# Tipos compostos
numbers: list[int] = [1, 2, 3]
coordinates: tuple[float, float] = (10.5, 20.3)
user_data: dict[str, str] = {"name": "João", "email": "joao@email.com"}
unique_ids: set[int] = {1, 2, 3}
```

### 5.2 Tipos Opcionais e União

```python
from typing import Optional

# Valor pode ser None
def find_user(user_id: int) -> Optional[dict]:
    """Find user by ID, returns None if not found."""
    return None

# Python 3.10+ - sintaxe mais limpa
def find_user_v2(user_id: int) -> dict | None:
    """Find user by ID, returns None if not found."""
    return None

# União de tipos
def process_input(value: str | int | float) -> str:
    """Process various input types."""
    return str(value)
```

### 5.3 Tipos de Coleções

```python
from typing import Callable, Iterator

# Lista de dicionários
users: list[dict[str, str]] = [
    {"name": "João", "email": "joao@email.com"},
    {"name": "Maria", "email": "maria@email.com"}
]

# Função como parâmetro
def apply_operation(
    values: list[int],
    operation: Callable[[int], int]
) -> list[int]:
    """Apply an operation to each value."""
    return [operation(v) for v in values]

# Uso
result = apply_operation([1, 2, 3], lambda x: x * 2)  # [2, 4, 6]
```

---

## 6. Tratamento de Erros

### 6.1 Exceções Específicas

```python
# ✅ Capture exceções específicas
def read_config(file_path: str) -> dict:
    """Read configuration from file."""
    try:
        with open(file_path, "r") as file:
            return json.load(file)
    except FileNotFoundError:
        print(f"Config file not found: {file_path}")
        return {}
    except json.JSONDecodeError as e:
        print(f"Invalid JSON in config: {e}")
        return {}

# ❌ Evite exceções genéricas
def read_config_bad(file_path: str) -> dict:
    try:
        with open(file_path, "r") as file:
            return json.load(file)
    except Exception:  # muito genérico!
        return {}
```

### 6.2 Criando Exceções Personalizadas

```python
class ValidationError(Exception):
    """Raised when data validation fails."""
    pass

class DatabaseConnectionError(Exception):
    """Raised when database connection fails."""
    pass

def validate_email(email: str) -> bool:
    """Validate email format."""
    if "@" not in email:
        raise ValidationError(f"Invalid email format: {email}")
    return True
```

---

## 7. Boas Práticas Gerais

### 7.1 Use Context Managers

```python
# ✅ Usando with (fecha automaticamente)
with open("file.txt", "r") as file:
    content = file.read()

# ❌ Sem with (pode esquecer de fechar)
file = open("file.txt", "r")
content = file.read()
file.close()
```

### 7.2 List Comprehensions

```python
# ✅ List comprehension (mais Pythonic)
squares: list[int] = [x ** 2 for x in range(10)]
even_numbers: list[int] = [x for x in range(20) if x % 2 == 0]

# ❌ Loop tradicional (mais verboso)
squares = []
for x in range(10):
    squares.append(x ** 2)
```

### 7.3 F-Strings para Formatação

```python
name: str = "João"
age: int = 30

# ✅ F-string (Python 3.6+)
message: str = f"Olá, {name}! Você tem {age} anos."

# ❌ Métodos antigos
message = "Olá, {}! Você tem {} anos.".format(name, age)
message = "Olá, %s! Você tem %d anos." % (name, age)
```

### 7.4 Evite Valores Mágicos

```python
# ✅ Use constantes nomeadas
MAX_RETRY_ATTEMPTS: int = 3
TIMEOUT_SECONDS: int = 30
HTTP_OK: int = 200

def fetch_data(url: str) -> dict:
    for attempt in range(MAX_RETRY_ATTEMPTS):
        response = requests.get(url, timeout=TIMEOUT_SECONDS)
        if response.status_code == HTTP_OK:
            return response.json()
    return {}

# ❌ Valores mágicos no código
def fetch_data_bad(url: str) -> dict:
    for attempt in range(3):  # O que é 3?
        response = requests.get(url, timeout=30)  # Por que 30?
        if response.status_code == 200:  # O que significa 200?
            return response.json()
    return {}
```

---

## 8. Checklist de Revisão de Código

Antes de commitar seu código, verifique:

- [ ] Nomes de variáveis são claros e descritivos
- [ ] Type hints estão presentes em funções e variáveis importantes
- [ ] Todas as funções têm docstrings
- [ ] Funções têm no máximo 75 linhas
- [ ] Código está em inglês
- [ ] Importações estão organizadas
- [ ] Exceções são tratadas de forma específica
- [ ] Não há valores mágicos
- [ ] Context managers são usados para recursos

---

## Referências

- [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [PEP 257 - Docstring Conventions](https://peps.python.org/pep-0257/)
- [PEP 484 - Type Hints](https://peps.python.org/pep-0484/)
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)

---

[← Voltar ao Índice](PythonBook.md) | [Próximo: Fundamentos →](Fundamentos.md)

