# 🔍 re (Expressões Regulares)

[← Voltar ao Índice](PythonBook.md)

---

## O que é o módulo re?

O módulo **re** fornece suporte a expressões regulares (regex) em Python. Expressões regulares são padrões de busca poderosos para encontrar, validar e manipular texto.

### Importação

```python
import re
```

---

## 1. Funções Básicas

### 1.1 search - Encontrar Padrão

```python
import re

text = "O telefone é 11-99999-8888"

# Buscar padrão (retorna Match object ou None)
match = re.search(r"\d{2}-\d{5}-\d{4}", text)

if match:
    print(f"Encontrado: {match.group()}")  # 11-99999-8888
    print(f"Posição: {match.start()} - {match.end()}")  # 14 - 27
```

### 1.2 match - Início da String

```python
import re

# match verifica apenas o início da string
text = "Python é incrível"

match = re.match(r"Python", text)
if match:
    print("Começa com Python!")

# Isso não funciona (não está no início)
match = re.match(r"incrível", text)
print(match)  # None
```

### 1.3 findall - Todas as Ocorrências

```python
import re

text = "Emails: joao@email.com, maria@empresa.org, pedro@site.net"

# Encontrar todos os emails
emails = re.findall(r"\S+@\S+", text)
print(emails)  # ['joao@email.com,', 'maria@empresa.org,', 'pedro@site.net']

# Padrão melhor para emails
emails = re.findall(r"[\w.]+@[\w.]+\.\w+", text)
print(emails)  # ['joao@email.com', 'maria@empresa.org', 'pedro@site.net']
```

### 1.4 finditer - Iterador de Matches

```python
import re

text = "Valores: 100, 250, 375, 500"

for match in re.finditer(r"\d+", text):
    print(f"{match.group()} na posição {match.start()}")

# 100 na posição 9
# 250 na posição 14
# 375 na posição 19
# 500 na posição 24
```

### 1.5 sub - Substituir

```python
import re

text = "O preço é R$ 100,00"

# Substituir padrão
new_text = re.sub(r"\d+,\d+", "XXX", text)
print(new_text)  # "O preço é R$ XXX"

# Substituir com função
def double(match):
    return str(int(match.group()) * 2)

text = "Valores: 10, 20, 30"
new_text = re.sub(r"\d+", double, text)
print(new_text)  # "Valores: 20, 40, 60"

# Limitar substituições
text = "a a a a a"
new_text = re.sub(r"a", "b", text, count=2)
print(new_text)  # "b b a a a"
```

### 1.6 split - Dividir

```python
import re

text = "palavra1, palavra2; palavra3  palavra4"

# Dividir por vírgula, ponto-e-vírgula ou espaços
parts = re.split(r"[,;\s]+", text)
print(parts)  # ['palavra1', 'palavra2', 'palavra3', 'palavra4']

# Manter delimitadores
parts = re.split(r"([,;])", "a,b;c,d")
print(parts)  # ['a', ',', 'b', ';', 'c', ',', 'd']
```

---

## 2. Sintaxe de Padrões

### 2.1 Caracteres Especiais

| Padrão | Descrição |
|--------|-----------|
| `.` | Qualquer caractere (exceto \n) |
| `^` | Início da string |
| `$` | Fim da string |
| `\d` | Dígito [0-9] |
| `\D` | Não-dígito |
| `\w` | Alfanumérico [a-zA-Z0-9_] |
| `\W` | Não-alfanumérico |
| `\s` | Espaço em branco |
| `\S` | Não-espaço |
| `\b` | Limite de palavra |

```python
import re

text = "Python3 é a versão 3.11"

print(re.findall(r"\d", text))   # ['3', '3', '1', '1']
print(re.findall(r"\d+", text))  # ['3', '3', '11']
print(re.findall(r"\w+", text))  # ['Python3', 'é', 'a', 'versão', '3', '11']
```

### 2.2 Quantificadores

| Padrão | Descrição |
|--------|-----------|
| `*` | 0 ou mais |
| `+` | 1 ou mais |
| `?` | 0 ou 1 |
| `{n}` | Exatamente n |
| `{n,}` | n ou mais |
| `{n,m}` | Entre n e m |

```python
import re

text = "aaa ab abbb a"

print(re.findall(r"ab*", text))   # ['a', 'a', 'a', 'ab', 'abbb', 'a']
print(re.findall(r"ab+", text))   # ['ab', 'abbb']
print(re.findall(r"ab?", text))   # ['a', 'a', 'a', 'ab', 'ab', 'a']
print(re.findall(r"ab{2}", text)) # ['abb']
print(re.findall(r"ab{1,3}", text)) # ['ab', 'abbb']
```

### 2.3 Classes de Caracteres

```python
import re

text = "abc ABC 123 !@#"

# Classe personalizada
print(re.findall(r"[abc]", text))      # ['a', 'b', 'c']
print(re.findall(r"[a-z]", text))      # ['a', 'b', 'c']
print(re.findall(r"[a-zA-Z]", text))   # ['a', 'b', 'c', 'A', 'B', 'C']
print(re.findall(r"[^a-zA-Z0-9\s]", text))  # ['!', '@', '#']

# Negação
print(re.findall(r"[^0-9]", "abc123"))  # ['a', 'b', 'c']
```

### 2.4 Grupos

```python
import re

text = "João tem 25 anos e Maria tem 30 anos"

# Grupos de captura
pattern = r"(\w+) tem (\d+) anos"
matches = re.findall(pattern, text)
print(matches)  # [('João', '25'), ('Maria', '30')]

# Acessar grupos
match = re.search(pattern, text)
if match:
    print(match.group(0))  # "João tem 25 anos" (match completo)
    print(match.group(1))  # "João"
    print(match.group(2))  # "25"
    print(match.groups())  # ('João', '25')

# Grupos nomeados
pattern = r"(?P<nome>\w+) tem (?P<idade>\d+) anos"
match = re.search(pattern, text)
if match:
    print(match.group("nome"))   # "João"
    print(match.group("idade"))  # "25"
    print(match.groupdict())     # {'nome': 'João', 'idade': '25'}
```

### 2.5 Alternância e Lookahead

```python
import re

# Alternância (OR)
text = "gato, cachorro, pássaro"
print(re.findall(r"gato|cachorro", text))  # ['gato', 'cachorro']

# Lookahead positivo (?=...)
text = "arquivo.txt arquivo.pdf arquivo.doc"
print(re.findall(r"\w+(?=\.txt)", text))  # ['arquivo']

# Lookahead negativo (?!...)
print(re.findall(r"\w+(?!\.txt)\.\w+", text))  # ['arquivo.pdf', 'arquivo.doc']

# Lookbehind positivo (?<=...)
text = "R$ 100 USD 50"
print(re.findall(r"(?<=R\$ )\d+", text))  # ['100']

# Lookbehind negativo (?<!...)
print(re.findall(r"(?<!R\$ )\d+", text))  # ['50']
```

---

## 3. Flags (Modificadores)

```python
import re

text = "Python PYTHON python"

# Case insensitive
print(re.findall(r"python", text, re.IGNORECASE))  # ['Python', 'PYTHON', 'python']

# Multiline (^ e $ por linha)
text = "linha1\nlinha2\nlinha3"
print(re.findall(r"^\w+", text, re.MULTILINE))  # ['linha1', 'linha2', 'linha3']

# DOTALL (. inclui \n)
text = "linha1\nlinha2"
print(re.search(r".+", text, re.DOTALL).group())  # "linha1\nlinha2"

# Verbose (permite comentários)
pattern = re.compile(r"""
    \d{3}      # DDD
    [-.\s]?    # separador opcional
    \d{5}      # primeira parte
    [-.\s]?    # separador opcional
    \d{4}      # segunda parte
""", re.VERBOSE)

# Combinar flags
flags = re.IGNORECASE | re.MULTILINE
```

---

## 4. Compilar Padrões

```python
import re

# Compilar para reutilização (mais eficiente)
phone_pattern = re.compile(r"\d{2}[-.\s]?\d{5}[-.\s]?\d{4}")

text1 = "Ligue: 11-99999-8888"
text2 = "Contato: 21 98888 7777"

print(phone_pattern.search(text1).group())  # 11-99999-8888
print(phone_pattern.search(text2).group())  # 21 98888 7777
```

---

## 5. Exemplos Práticos

### 5.1 Validar Email

```python
import re

def is_valid_email(email: str) -> bool:
    """Validate email format."""
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return bool(re.match(pattern, email))

# Testes
emails = [
    "user@example.com",       # válido
    "user.name@domain.org",   # válido
    "invalid-email",          # inválido
    "user@.com",              # inválido
]

for email in emails:
    status = "✓" if is_valid_email(email) else "✗"
    print(f"{status} {email}")
```

### 5.2 Validar CPF

```python
import re

def validate_cpf_format(cpf: str) -> bool:
    """Validate CPF format (XXX.XXX.XXX-XX)."""
    pattern = r"^\d{3}\.\d{3}\.\d{3}-\d{2}$"
    return bool(re.match(pattern, cpf))

def extract_cpf_numbers(cpf: str) -> str:
    """Extract only numbers from CPF."""
    return re.sub(r"\D", "", cpf)

# Testes
cpf = "123.456.789-00"
print(f"Formato válido: {validate_cpf_format(cpf)}")
print(f"Apenas números: {extract_cpf_numbers(cpf)}")
```

### 5.3 Extrair URLs

```python
import re

def extract_urls(text: str) -> list:
    """Extract all URLs from text."""
    pattern = r"https?://[^\s<>\"']+"
    return re.findall(pattern, text)

text = """
Visite nosso site: https://www.exemplo.com
Documentação em http://docs.exemplo.com/guide
Contato: https://exemplo.com/contact?ref=email
"""

urls = extract_urls(text)
for url in urls:
    print(url)
```

### 5.4 Limpar Texto

```python
import re

def clean_text(text: str) -> str:
    """Clean and normalize text."""
    # Remover HTML tags
    text = re.sub(r"<[^>]+>", "", text)
    
    # Remover caracteres especiais
    text = re.sub(r"[^\w\s.,!?-]", "", text)
    
    # Normalizar espaços
    text = re.sub(r"\s+", " ", text)
    
    return text.strip()

html = "<p>Olá,   mundo!  <b>Teste</b> @#$ abc</p>"
print(clean_text(html))  # "Olá, mundo! Teste abc"
```

### 5.5 Parser de Log

```python
import re
from typing import List, Dict

def parse_log_line(line: str) -> Dict | None:
    """Parse a log line in common format."""
    pattern = r"""
        (?P<ip>\d+\.\d+\.\d+\.\d+)\s+
        \[(?P<date>[^\]]+)\]\s+
        "(?P<method>\w+)\s+(?P<path>[^\s]+)[^"]*"\s+
        (?P<status>\d+)\s+
        (?P<size>\d+)
    """
    match = re.match(pattern, line, re.VERBOSE)
    
    if match:
        return match.groupdict()
    return None

# Exemplo de log Apache
log_line = '192.168.1.1 [15/Jan/2024:10:30:00] "GET /api/users HTTP/1.1" 200 1234'
parsed = parse_log_line(log_line)
print(parsed)
# {'ip': '192.168.1.1', 'date': '15/Jan/2024:10:30:00', 'method': 'GET', ...}
```

---

## 6. Referência Rápida

### Funções

| Função | Descrição |
|--------|-----------|
| `re.search(p, s)` | Primeira ocorrência |
| `re.match(p, s)` | Match no início |
| `re.findall(p, s)` | Todas as ocorrências |
| `re.finditer(p, s)` | Iterador de matches |
| `re.sub(p, r, s)` | Substituir |
| `re.split(p, s)` | Dividir |
| `re.compile(p)` | Compilar padrão |

### Padrões Comuns

| Padrão | Match |
|--------|-------|
| `\d+` | Números |
| `\w+` | Palavras |
| `[a-z]+` | Letras minúsculas |
| `[A-Z]+` | Letras maiúsculas |
| `\s+` | Espaços |
| `.+` | Qualquer coisa |
| `^...$` | String completa |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/re.html)
- [Regex101 - Tester Online](https://regex101.com/)

---

[← sys](sys.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: json →](json.md)

