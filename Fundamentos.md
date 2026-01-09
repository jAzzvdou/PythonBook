# 🎯 Fundamentos de Python

[← Voltar ao Índice](PythonBook.md)

---

## Introdução

Este capítulo cobre os fundamentos da linguagem Python: variáveis, tipos de dados, estruturas de controle, funções, orientação a objetos e tratamento de exceções.

---

## 1. Variáveis e Tipos de Dados

### 1.1 Declaração de Variáveis

Python é uma linguagem de **tipagem dinâmica**, mas podemos usar type hints para documentação.

```python
# Declaração simples
name = "João"
age = 30
price = 19.99
is_active = True

# Com type hints (recomendado)
name: str = "João"
age: int = 30
price: float = 19.99
is_active: bool = True
```

### 1.2 String (str)

Texto - sequência de caracteres.

```python
# Criação
message: str = "Hello, World!"
multiline: str = """
Texto em
múltiplas linhas
"""

# Operações comuns
text: str = "  Python Programming  "

text.lower()           # "  python programming  "
text.upper()           # "  PYTHON PROGRAMMING  "
text.strip()           # "Python Programming"
text.replace("P", "J") # "  Jython Jrogramming  "
text.split()           # ["Python", "Programming"]

# F-strings (formatação)
name: str = "Maria"
age: int = 25
greeting: str = f"Olá, {name}! Você tem {age} anos."

# Índices e fatiamento
word: str = "Python"
word[0]      # "P" (primeiro caractere)
word[-1]     # "n" (último caractere)
word[0:3]    # "Pyt" (do índice 0 ao 2)
word[3:]     # "hon" (do índice 3 ao final)
word[::-1]   # "nohtyP" (string invertida)

# Verificações
"Py" in "Python"       # True
"python".isalpha()     # True
"123".isdigit()        # True
"Hello".startswith("H") # True
"World".endswith("d")   # True
```

### 1.3 Inteiro (int)

Números inteiros, positivos ou negativos.

```python
# Criação
count: int = 42
negative: int = -10
big_number: int = 1_000_000  # separador para legibilidade

# Operações
a: int = 10
b: int = 3

a + b   # 13 (soma)
a - b   # 7 (subtração)
a * b   # 30 (multiplicação)
a / b   # 3.333... (divisão - retorna float!)
a // b  # 3 (divisão inteira)
a % b   # 1 (módulo - resto da divisão)
a ** b  # 1000 (potência)

# Conversão
int("42")      # 42 (string para int)
int(3.9)       # 3 (float para int - trunca)
```

### 1.4 Ponto Flutuante (float)

Números decimais.

```python
# Criação
price: float = 19.99
scientific: float = 2.5e-3  # 0.0025

# Operações (mesmas do int)
a: float = 10.5
b: float = 3.2

a + b   # 13.7
a - b   # 7.3
a * b   # 33.6
a / b   # 3.28125

# Conversão
float("3.14")   # 3.14
float(42)       # 42.0

# Arredondamento
round(3.14159, 2)  # 3.14
```

### 1.5 Booleano (bool)

Valores lógicos: True ou False.

```python
# Criação
is_active: bool = True
is_admin: bool = False

# Operações lógicas
a: bool = True
b: bool = False

a and b  # False
a or b   # True
not a    # False

# Valores "falsy" (avaliados como False)
bool(0)       # False
bool(0.0)     # False
bool("")      # False
bool([])      # False (lista vazia)
bool({})      # False (dict vazio)
bool(None)    # False

# Valores "truthy" (avaliados como True)
bool(1)       # True
bool("text")  # True
bool([1, 2])  # True
```

### 1.6 Lista (list)

Coleção ordenada e **mutável**.

```python
# Criação
numbers: list[int] = [1, 2, 3, 4, 5]
mixed: list = [1, "two", 3.0, True]
empty: list = []

# Acesso por índice
numbers[0]    # 1 (primeiro)
numbers[-1]   # 5 (último)
numbers[1:3]  # [2, 3] (fatiamento)

# Métodos principais
fruits: list[str] = ["apple", "banana"]

fruits.append("orange")      # Adiciona ao final
fruits.insert(0, "grape")    # Insere na posição 0
fruits.extend(["kiwi"])      # Adiciona múltiplos itens
fruits.remove("banana")      # Remove por valor
removed = fruits.pop()       # Remove e retorna o último
fruits.pop(0)                # Remove e retorna o índice 0
fruits.sort()                # Ordena (in-place)
fruits.reverse()             # Inverte (in-place)
fruits.clear()               # Remove todos

# Operações úteis
numbers = [3, 1, 4, 1, 5]
len(numbers)        # 5
sum(numbers)        # 14
min(numbers)        # 1
max(numbers)        # 5
sorted(numbers)     # [1, 1, 3, 4, 5] (nova lista)
1 in numbers        # True

# List comprehension
squares: list[int] = [x ** 2 for x in range(5)]  # [0, 1, 4, 9, 16]
evens: list[int] = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

### 1.7 Tupla (tuple)

Coleção ordenada e **imutável**.

```python
# Criação
coordinates: tuple[float, float] = (10.5, 20.3)
single: tuple[int] = (42,)  # vírgula necessária para um elemento
rgb: tuple[int, int, int] = (255, 128, 0)

# Acesso (igual à lista)
coordinates[0]   # 10.5
coordinates[-1]  # 20.3

# Desempacotamento
x, y = coordinates
print(x)  # 10.5
print(y)  # 20.3

# Desempacotamento com *
first, *rest = (1, 2, 3, 4, 5)
# first = 1, rest = [2, 3, 4, 5]

# Tuplas são imutáveis!
# coordinates[0] = 99  # TypeError!

# Uso comum: retorno múltiplo de funções
def get_user() -> tuple[str, int]:
    return ("João", 30)

name, age = get_user()
```

### 1.8 Dicionário (dict)

Coleção de pares **chave-valor**.

```python
# Criação
user: dict[str, str | int] = {
    "name": "João",
    "age": 30,
    "email": "joao@email.com"
}
empty: dict = {}

# Acesso
user["name"]           # "João"
user.get("name")       # "João"
user.get("phone", "N/A")  # "N/A" (valor padrão se não existir)

# Modificação
user["age"] = 31           # Atualiza valor
user["phone"] = "123456"   # Adiciona novo par

# Métodos principais
user.keys()       # dict_keys(['name', 'age', 'email', 'phone'])
user.values()     # dict_values(['João', 31, 'joao@email.com', '123456'])
user.items()      # dict_items([('name', 'João'), ...])
user.pop("phone") # Remove e retorna o valor
user.update({"city": "SP"})  # Mescla outro dict

# Iteração
for key in user:
    print(key, user[key])

for key, value in user.items():
    print(f"{key}: {value}")

# Dict comprehension
squares: dict[int, int] = {x: x ** 2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

### 1.9 Conjunto (set)

Coleção **não ordenada** de elementos **únicos**.

```python
# Criação
numbers: set[int] = {1, 2, 3, 4, 5}
from_list: set[int] = set([1, 2, 2, 3, 3, 3])  # {1, 2, 3}
empty: set = set()  # {} cria dict, não set!

# Adicionar/Remover
numbers.add(6)        # Adiciona um elemento
numbers.update([7, 8]) # Adiciona múltiplos
numbers.remove(1)     # Remove (erro se não existir)
numbers.discard(99)   # Remove (sem erro se não existir)
numbers.pop()         # Remove e retorna um elemento qualquer

# Operações de conjuntos
a: set[int] = {1, 2, 3, 4}
b: set[int] = {3, 4, 5, 6}

a | b    # União: {1, 2, 3, 4, 5, 6}
a & b    # Interseção: {3, 4}
a - b    # Diferença: {1, 2}
a ^ b    # Diferença simétrica: {1, 2, 5, 6}

# Verificações
3 in a           # True
a.issubset(b)    # False
a.issuperset(b)  # False
```

### 1.10 None

Representa ausência de valor.

```python
result: None = None

# Verificação
if result is None:
    print("Sem resultado")

# Uso comum: parâmetros opcionais
def greet(name: str | None = None) -> str:
    if name is None:
        return "Hello, stranger!"
    return f"Hello, {name}!"
```

---

## 2. Estruturas de Controle

### 2.1 Condicionais (if, elif, else)

```python
age: int = 18

# if simples
if age >= 18:
    print("Maior de idade")

# if-else
if age >= 18:
    print("Maior de idade")
else:
    print("Menor de idade")

# if-elif-else
if age < 12:
    print("Criança")
elif age < 18:
    print("Adolescente")
elif age < 60:
    print("Adulto")
else:
    print("Idoso")

# Operador ternário
status: str = "adulto" if age >= 18 else "menor"

# Múltiplas condições
has_ticket: bool = True
is_vip: bool = False

if age >= 18 and has_ticket:
    print("Pode entrar")

if is_vip or has_ticket:
    print("Acesso liberado")

if not is_vip:
    print("Não é VIP")
```

### 2.2 Loop for

```python
# Iterando lista
fruits: list[str] = ["apple", "banana", "orange"]
for fruit in fruits:
    print(fruit)

# Com índice usando enumerate
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# range - sequência de números
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10):   # 2, 3, 4, ..., 9
    print(i)

for i in range(0, 10, 2): # 0, 2, 4, 6, 8 (passo 2)
    print(i)

# Iterando dicionário
user: dict[str, str] = {"name": "João", "city": "SP"}
for key, value in user.items():
    print(f"{key}: {value}")

# zip - iterar múltiplas listas
names: list[str] = ["Ana", "Bob"]
ages: list[int] = [25, 30]
for name, age in zip(names, ages):
    print(f"{name} tem {age} anos")

# break - interrompe o loop
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# continue - pula para próxima iteração
for i in range(5):
    if i == 2:
        continue
    print(i)  # 0, 1, 3, 4

# else no for - executa se não houver break
for i in range(3):
    print(i)
else:
    print("Loop completado!")
```

### 2.3 Loop while

```python
# while básico
count: int = 0
while count < 5:
    print(count)
    count += 1

# while com break
while True:
    user_input: str = input("Digite 'sair' para encerrar: ")
    if user_input == "sair":
        break
    print(f"Você digitou: {user_input}")

# while com else
attempts: int = 0
while attempts < 3:
    if check_password():
        print("Senha correta!")
        break
    attempts += 1
else:
    print("Número máximo de tentativas excedido")
```

### 2.4 Match (Python 3.10+)

```python
# Match básico (switch-case)
status_code: int = 404

match status_code:
    case 200:
        print("OK")
    case 404:
        print("Not Found")
    case 500:
        print("Server Error")
    case _:  # default
        print("Unknown status")

# Match com padrões
point: tuple[int, int] = (0, 5)

match point:
    case (0, 0):
        print("Origem")
    case (0, y):
        print(f"Eixo Y: {y}")
    case (x, 0):
        print(f"Eixo X: {x}")
    case (x, y):
        print(f"Ponto: ({x}, {y})")

# Match com condições (guards)
age: int = 25

match age:
    case n if n < 0:
        print("Idade inválida")
    case n if n < 18:
        print("Menor de idade")
    case n if n < 60:
        print("Adulto")
    case _:
        print("Idoso")
```

---

## 3. Funções

### 3.1 Definição Básica

```python
def greet(name: str) -> str:
    """
    Return a greeting message.
    
    Args:
        name: Name of the person to greet.
    
    Returns:
        A greeting string.
    """
    return f"Hello, {name}!"

# Chamada
message: str = greet("João")
print(message)  # "Hello, João!"
```

### 3.2 Parâmetros

```python
# Parâmetros com valor padrão
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"

greet("João")           # "Hello, João!"
greet("João", "Hi")     # "Hi, João!"

# Argumentos nomeados (keyword arguments)
greet(name="Maria", greeting="Olá")

# *args - argumentos posicionais variáveis
def sum_all(*numbers: int) -> int:
    return sum(numbers)

sum_all(1, 2, 3)      # 6
sum_all(1, 2, 3, 4, 5) # 15

# **kwargs - argumentos nomeados variáveis
def print_info(**kwargs: str) -> None:
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="João", age="30", city="SP")

# Combinando tudo
def complex_function(
    required: str,
    optional: str = "default",
    *args: int,
    **kwargs: str
) -> None:
    print(f"Required: {required}")
    print(f"Optional: {optional}")
    print(f"Args: {args}")
    print(f"Kwargs: {kwargs}")
```

### 3.3 Funções Lambda

Funções anônimas de uma linha.

```python
# Lambda básica
square = lambda x: x ** 2
square(5)  # 25

# Com múltiplos parâmetros
add = lambda a, b: a + b
add(3, 4)  # 7

# Uso com sorted
users: list[dict] = [
    {"name": "Ana", "age": 25},
    {"name": "Bob", "age": 30},
    {"name": "Carol", "age": 20}
]

# Ordenar por idade
sorted_users = sorted(users, key=lambda u: u["age"])

# Uso com map
numbers: list[int] = [1, 2, 3, 4, 5]
squares: list[int] = list(map(lambda x: x ** 2, numbers))
# [1, 4, 9, 16, 25]

# Uso com filter
evens: list[int] = list(filter(lambda x: x % 2 == 0, numbers))
# [2, 4]
```

### 3.4 Generators e Yield

Funções que produzem uma sequência de valores sob demanda.

```python
# Generator function
def count_up_to(max: int):
    """Generate numbers from 1 to max."""
    count: int = 1
    while count <= max:
        yield count
        count += 1

# Uso
for num in count_up_to(5):
    print(num)  # 1, 2, 3, 4, 5

# Generator expression
squares = (x ** 2 for x in range(10))
for sq in squares:
    print(sq)

# Convertendo para lista
squares_list: list[int] = list(x ** 2 for x in range(10))

# Generator para leitura de arquivos grandes
def read_large_file(file_path: str):
    """Read a large file line by line."""
    with open(file_path, "r") as file:
        for line in file:
            yield line.strip()

# Uso
for line in read_large_file("large_data.txt"):
    process(line)  # processa uma linha por vez
```

---

## 4. Orientação a Objetos

### 4.1 Classes

```python
class Person:
    """Represents a person."""
    
    # Atributo de classe (compartilhado)
    species: str = "Homo sapiens"
    
    def __init__(self, name: str, age: int) -> None:
        """
        Initialize a Person.
        
        Args:
            name: Person's name.
            age: Person's age.
        """
        # Atributos de instância
        self.name: str = name
        self.age: int = age
    
    def greet(self) -> str:
        """Return a greeting."""
        return f"Hi, I'm {self.name}!"
    
    def have_birthday(self) -> None:
        """Increment age by 1."""
        self.age += 1

# Uso
person = Person("João", 30)
print(person.name)      # "João"
print(person.greet())   # "Hi, I'm João!"
person.have_birthday()
print(person.age)       # 31
```

### 4.2 Herança

```python
class Animal:
    """Base class for animals."""
    
    def __init__(self, name: str) -> None:
        self.name: str = name
    
    def speak(self) -> str:
        return "Some sound"

class Dog(Animal):
    """A dog."""
    
    def __init__(self, name: str, breed: str) -> None:
        super().__init__(name)  # Chama __init__ da classe pai
        self.breed: str = breed
    
    def speak(self) -> str:  # Override
        return "Woof!"

class Cat(Animal):
    """A cat."""
    
    def speak(self) -> str:  # Override
        return "Meow!"

# Uso
dog = Dog("Rex", "German Shepherd")
cat = Cat("Whiskers")

print(dog.speak())  # "Woof!"
print(cat.speak())  # "Meow!"
print(dog.breed)    # "German Shepherd"

# Verificação de tipo
isinstance(dog, Dog)     # True
isinstance(dog, Animal)  # True
issubclass(Dog, Animal)  # True
```

### 4.3 Encapsulamento

```python
class BankAccount:
    """Bank account with encapsulation."""
    
    def __init__(self, owner: str, balance: float = 0) -> None:
        self.owner: str = owner
        self._balance: float = balance   # "protegido" (convenção)
        self.__pin: str = "1234"         # "privado" (name mangling)
    
    @property
    def balance(self) -> float:
        """Get the current balance."""
        return self._balance
    
    @balance.setter
    def balance(self, value: float) -> None:
        """Set balance with validation."""
        if value < 0:
            raise ValueError("Balance cannot be negative")
        self._balance = value
    
    def deposit(self, amount: float) -> None:
        """Deposit money into the account."""
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self._balance += amount
    
    def withdraw(self, amount: float) -> bool:
        """Withdraw money from the account."""
        if amount > self._balance:
            return False
        self._balance -= amount
        return True

# Uso
account = BankAccount("João", 1000)
print(account.balance)   # 1000 (usa @property)
account.deposit(500)
print(account.balance)   # 1500
account.balance = 2000   # usa @balance.setter
```

### 4.4 Polimorfismo

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    """Abstract base class for shapes."""
    
    @abstractmethod
    def area(self) -> float:
        """Calculate the area of the shape."""
        pass
    
    @abstractmethod
    def perimeter(self) -> float:
        """Calculate the perimeter of the shape."""
        pass

class Rectangle(Shape):
    """A rectangle shape."""
    
    def __init__(self, width: float, height: float) -> None:
        self.width: float = width
        self.height: float = height
    
    def area(self) -> float:
        return self.width * self.height
    
    def perimeter(self) -> float:
        return 2 * (self.width + self.height)

class Circle(Shape):
    """A circle shape."""
    
    def __init__(self, radius: float) -> None:
        self.radius: float = radius
    
    def area(self) -> float:
        from math import pi
        return pi * self.radius ** 2
    
    def perimeter(self) -> float:
        from math import pi
        return 2 * pi * self.radius

# Polimorfismo em ação
def print_shape_info(shape: Shape) -> None:
    """Print information about any shape."""
    print(f"Area: {shape.area():.2f}")
    print(f"Perimeter: {shape.perimeter():.2f}")

# Funciona com qualquer Shape
rect = Rectangle(5, 3)
circle = Circle(4)

print_shape_info(rect)    # Area: 15.00, Perimeter: 16.00
print_shape_info(circle)  # Area: 50.27, Perimeter: 25.13
```

### 4.5 Métodos Especiais (Dunder Methods)

```python
class Vector:
    """A 2D vector with operator overloading."""
    
    def __init__(self, x: float, y: float) -> None:
        self.x: float = x
        self.y: float = y
    
    def __str__(self) -> str:
        """String representation for users."""
        return f"Vector({self.x}, {self.y})"
    
    def __repr__(self) -> str:
        """String representation for developers."""
        return f"Vector(x={self.x}, y={self.y})"
    
    def __add__(self, other: "Vector") -> "Vector":
        """Add two vectors."""
        return Vector(self.x + other.x, self.y + other.y)
    
    def __sub__(self, other: "Vector") -> "Vector":
        """Subtract two vectors."""
        return Vector(self.x - other.x, self.y - other.y)
    
    def __mul__(self, scalar: float) -> "Vector":
        """Multiply vector by scalar."""
        return Vector(self.x * scalar, self.y * scalar)
    
    def __eq__(self, other: "Vector") -> bool:
        """Check equality."""
        return self.x == other.x and self.y == other.y
    
    def __len__(self) -> int:
        """Return dimension."""
        return 2

# Uso
v1 = Vector(1, 2)
v2 = Vector(3, 4)

print(v1)           # "Vector(1, 2)"
print(v1 + v2)      # "Vector(4, 6)"
print(v2 - v1)      # "Vector(2, 2)"
print(v1 * 3)       # "Vector(3, 6)"
print(v1 == v2)     # False
print(len(v1))      # 2
```

---

## 5. Tratamento de Exceções

### 5.1 try, except, else, finally

```python
def divide(a: float, b: float) -> float:
    """Divide a by b with exception handling."""
    try:
        result = a / b
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
        return 0
    except TypeError as e:
        print(f"Error: Invalid types - {e}")
        return 0
    else:
        # Executa se não houver exceção
        print("Division successful!")
        return result
    finally:
        # Sempre executa
        print("Operation completed.")

# Uso
divide(10, 2)   # Division successful! Operation completed. -> 5.0
divide(10, 0)   # Error: Cannot divide by zero! Operation completed. -> 0
```

### 5.2 raise - Lançando Exceções

```python
def validate_age(age: int) -> None:
    """Validate that age is positive."""
    if age < 0:
        raise ValueError(f"Age cannot be negative: {age}")
    if age > 150:
        raise ValueError(f"Age seems unrealistic: {age}")

# Uso
try:
    validate_age(-5)
except ValueError as e:
    print(f"Validation error: {e}")

# Re-raising exceptions
def process_data(data: str) -> dict:
    try:
        return json.loads(data)
    except json.JSONDecodeError:
        print("Invalid JSON, logging error...")
        raise  # Re-lança a mesma exceção
```

### 5.3 assert - Verificações

```python
def calculate_average(numbers: list[float]) -> float:
    """Calculate the average of a list of numbers."""
    assert len(numbers) > 0, "List cannot be empty"
    assert all(isinstance(n, (int, float)) for n in numbers), "All items must be numbers"
    
    return sum(numbers) / len(numbers)

# Uso
calculate_average([1, 2, 3])  # 2.0
calculate_average([])          # AssertionError: List cannot be empty

# Nota: assert pode ser desabilitado com python -O
# Use apenas para debugging, não para validação em produção
```

### 5.4 Criando Exceções Personalizadas

```python
class ValidationError(Exception):
    """Custom exception for validation errors."""
    
    def __init__(self, field: str, message: str) -> None:
        self.field: str = field
        self.message: str = message
        super().__init__(f"{field}: {message}")

class AuthenticationError(Exception):
    """Custom exception for authentication failures."""
    pass

# Uso
def validate_email(email: str) -> None:
    if "@" not in email:
        raise ValidationError("email", "Invalid email format")

try:
    validate_email("invalid-email")
except ValidationError as e:
    print(f"Field: {e.field}, Error: {e.message}")
```

---

## 6. Context Managers (with)

### 6.1 Uso Básico

```python
# Arquivos - fecha automaticamente
with open("file.txt", "r") as file:
    content = file.read()
# arquivo fechado automaticamente aqui

# Múltiplos contextos
with open("input.txt", "r") as infile, open("output.txt", "w") as outfile:
    content = infile.read()
    outfile.write(content.upper())
```

### 6.2 Criando Context Managers

```python
from contextlib import contextmanager

# Usando classe
class Timer:
    """Context manager to measure execution time."""
    
    def __enter__(self):
        import time
        self.start = time.time()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        self.end = time.time()
        self.elapsed = self.end - self.start
        print(f"Elapsed time: {self.elapsed:.4f} seconds")
        return False  # Não suprime exceções

# Uso
with Timer() as t:
    # código a ser medido
    result = sum(range(1000000))

# Usando decorator
@contextmanager
def timer():
    """Context manager using decorator."""
    import time
    start = time.time()
    yield
    end = time.time()
    print(f"Elapsed: {end - start:.4f}s")

# Uso
with timer():
    result = sum(range(1000000))
```

---

## 7. Importações

### 7.1 Formas de Importar

```python
# Importar módulo inteiro
import os
os.getcwd()

# Importar com alias
import pandas as pd
import numpy as np
df = pd.DataFrame()

# Importar itens específicos
from datetime import datetime, timedelta
now = datetime.now()

# Importar com alias
from datetime import datetime as dt
now = dt.now()

# Importar tudo (evitar!)
from os import *  # Não recomendado - polui namespace
```

### 7.2 Importações Relativas

```python
# Estrutura de projeto:
# myproject/
#   __init__.py
#   module_a.py
#   subpackage/
#       __init__.py
#       module_b.py

# Em module_b.py:
from . import something           # importa do mesmo pacote
from .. import module_a           # importa do pacote pai
from ..module_a import function   # importa função do módulo pai
```

### 7.3 Importação Condicional

```python
# Importar apenas se disponível
try:
    import pandas as pd
    HAS_PANDAS = True
except ImportError:
    HAS_PANDAS = False

# Uso
if HAS_PANDAS:
    df = pd.DataFrame()
else:
    print("Pandas not available")
```

---

## 8. Resumo Rápido

| Conceito | Sintaxe |
|----------|---------|
| Variável | `name: str = "value"` |
| Lista | `items: list[int] = [1, 2, 3]` |
| Dicionário | `data: dict[str, int] = {"a": 1}` |
| Função | `def func(x: int) -> int:` |
| Classe | `class MyClass:` |
| Herança | `class Child(Parent):` |
| try-except | `try: ... except Error: ...` |
| with | `with open(f) as file:` |
| Lambda | `lambda x: x * 2` |
| Generator | `yield value` |

---

[← Boas Práticas](BoasPraticas.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Pandas →](Pandas.md)

