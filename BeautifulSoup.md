# 🍲 BeautifulSoup

[← Voltar ao Índice](PythonBook.md)

---

## O que é o BeautifulSoup?

**BeautifulSoup** é uma biblioteca para extrair dados de arquivos HTML e XML. É perfeita para web scraping, permitindo navegar, buscar e modificar a árvore de elementos de uma página web.

### Por que usar BeautifulSoup?

- **Simplicidade**: API intuitiva e pythonic
- **Parsers flexíveis**: Suporta vários parsers (html.parser, lxml, html5lib)
- **Tolerância**: Lida bem com HTML malformado
- **Navegação**: Fácil navegação na árvore DOM
- **Busca poderosa**: CSS selectors e métodos de busca

### Instalação

```bash
pip install beautifulsoup4
pip install lxml  # parser mais rápido (opcional, recomendado)
```

### Importação

```python
from bs4 import BeautifulSoup
import requests
```

---

## 1. Criando o Soup

### 1.1 A partir de String HTML

```python
from bs4 import BeautifulSoup

html = """
<html>
<head><title>Minha Página</title></head>
<body>
    <h1>Bem-vindo!</h1>
    <p class="intro">Isso é um parágrafo.</p>
    <p class="content">Outro parágrafo aqui.</p>
</body>
</html>
"""

# Criar soup (usa html.parser por padrão)
soup = BeautifulSoup(html, "html.parser")

# Com lxml (mais rápido)
soup = BeautifulSoup(html, "lxml")

print(soup.prettify())  # HTML formatado
```

### 1.2 A partir de Arquivo

```python
from bs4 import BeautifulSoup

# Ler arquivo local
with open("pagina.html", "r", encoding="utf-8") as file:
    soup = BeautifulSoup(file, "html.parser")
```

### 1.3 A partir de URL (com Requests)

```python
from bs4 import BeautifulSoup
import requests

# Baixar página
response = requests.get("https://www.example.com")
response.encoding = "utf-8"  # garantir encoding correto

# Criar soup
soup = BeautifulSoup(response.text, "html.parser")

print(soup.title.string)  # título da página
```

---

## 2. Navegação Básica

### 2.1 Acessando Tags

```python
from bs4 import BeautifulSoup

html = """
<html>
<head><title>Título</title></head>
<body>
    <div id="container">
        <h1>Cabeçalho</h1>
        <p class="intro">Primeiro parágrafo</p>
        <p class="content">Segundo parágrafo</p>
    </div>
</body>
</html>
"""

soup = BeautifulSoup(html, "html.parser")

# Acessar primeira tag
print(soup.title)           # <title>Título</title>
print(soup.title.string)    # Título
print(soup.title.name)      # title

print(soup.h1)              # <h1>Cabeçalho</h1>
print(soup.h1.string)       # Cabeçalho

print(soup.p)               # primeiro <p> encontrado
print(soup.p["class"])      # ['intro'] (atributo class)
```

### 2.2 Navegando na Árvore

```python
from bs4 import BeautifulSoup

html = """
<div id="pai">
    <p>Filho 1</p>
    <p>Filho 2</p>
    <span>Filho 3</span>
</div>
"""

soup = BeautifulSoup(html, "html.parser")
div = soup.div

# Filhos
for child in div.children:
    if child.name:  # ignora espaços em branco
        print(child.name, "-", child.string)

# Filhos (lista)
print(list(div.children))

# Descendentes (todos os níveis)
for descendant in div.descendants:
    print(descendant)

# Pai
p = soup.p
print(p.parent.name)  # div

# Irmãos
print(p.next_sibling.next_sibling)  # próximo <p>
print(p.previous_sibling)           # anterior
```

---

## 3. Buscando Elementos

### 3.1 find() - Primeiro Elemento

```python
from bs4 import BeautifulSoup

html = """
<div>
    <p class="intro">Parágrafo 1</p>
    <p class="content" id="p2">Parágrafo 2</p>
    <a href="https://exemplo.com">Link</a>
</div>
"""

soup = BeautifulSoup(html, "html.parser")

# Por tag
p = soup.find("p")
print(p.string)  # Parágrafo 1

# Por classe
intro = soup.find("p", class_="intro")
print(intro.string)  # Parágrafo 1

# Por id
p2 = soup.find(id="p2")
print(p2.string)  # Parágrafo 2

# Por atributos
link = soup.find("a", href="https://exemplo.com")
print(link.string)  # Link

# Por múltiplos atributos
p = soup.find("p", {"class": "content", "id": "p2"})
print(p.string)  # Parágrafo 2
```

### 3.2 find_all() - Todos os Elementos

```python
from bs4 import BeautifulSoup

html = """
<ul>
    <li class="item">Item 1</li>
    <li class="item">Item 2</li>
    <li class="item special">Item 3</li>
</ul>
"""

soup = BeautifulSoup(html, "html.parser")

# Todos os <li>
items = soup.find_all("li")
for item in items:
    print(item.string)

# Por classe
items = soup.find_all("li", class_="item")
print(len(items))  # 3

# Limitar resultados
items = soup.find_all("li", limit=2)
print(len(items))  # 2

# Múltiplas tags
elements = soup.find_all(["li", "ul"])
print(len(elements))  # 4

# Com expressão regular
import re
items = soup.find_all("li", class_=re.compile("special"))
print(len(items))  # 1
```

### 3.3 CSS Selectors

```python
from bs4 import BeautifulSoup

html = """
<div class="container">
    <header>
        <nav id="menu">
            <a href="/home">Home</a>
            <a href="/about">Sobre</a>
        </nav>
    </header>
    <main>
        <article class="post">
            <h2>Título</h2>
            <p>Conteúdo</p>
        </article>
    </main>
</div>
"""

soup = BeautifulSoup(html, "html.parser")

# Por tag
soup.select("a")                    # todos os <a>

# Por classe
soup.select(".container")           # elementos com classe "container"
soup.select(".post")                # elementos com classe "post"

# Por ID
soup.select("#menu")                # elemento com id "menu"

# Combinações
soup.select("nav a")                # <a> dentro de <nav>
soup.select("div.container > main") # <main> filho direto de <div.container>
soup.select("article.post h2")      # <h2> dentro de <article.post>

# Atributos
soup.select('a[href="/home"]')      # <a> com href específico
soup.select('a[href^="/"]')         # <a> com href começando com "/"
soup.select('a[href$=".html"]')     # <a> com href terminando em ".html"

# Primeiro resultado
soup.select_one("a")                # apenas o primeiro <a>
```

---

## 4. Extraindo Dados

### 4.1 Texto

```python
from bs4 import BeautifulSoup

html = """
<div>
    <h1>Título <span>Principal</span></h1>
    <p>Parágrafo com <strong>texto em negrito</strong>.</p>
</div>
"""

soup = BeautifulSoup(html, "html.parser")

# .string - texto direto (None se tiver filhos)
print(soup.h1.string)        # None (tem filho <span>)
print(soup.h1.span.string)   # Principal

# .get_text() - todo o texto (incluindo filhos)
print(soup.h1.get_text())    # Título Principal

# .get_text() com separador
print(soup.h1.get_text(" | "))  # Título | Principal

# .get_text() com strip
print(soup.div.get_text(strip=True))

# .strings - gerador de strings
for string in soup.div.strings:
    print(repr(string))

# .stripped_strings - sem espaços extras
for string in soup.div.stripped_strings:
    print(string)
```

### 4.2 Atributos

```python
from bs4 import BeautifulSoup

html = """
<a href="https://exemplo.com" class="btn btn-primary" data-id="123">
    Clique aqui
</a>
<img src="imagem.jpg" alt="Descrição" width="100">
"""

soup = BeautifulSoup(html, "html.parser")

link = soup.a
img = soup.img

# Acessar atributo
print(link["href"])          # https://exemplo.com
print(link["class"])         # ['btn', 'btn-primary']
print(link["data-id"])       # 123

# get() - retorna None se não existir
print(link.get("id"))        # None
print(link.get("id", "default"))  # default

# Todos os atributos
print(link.attrs)            # {'href': '...', 'class': [...], 'data-id': '123'}

# Verificar se atributo existe
print("href" in link.attrs)  # True

# Atributos de imagem
print(img["src"])            # imagem.jpg
print(img["alt"])            # Descrição
```

---

## 5. Exemplos de Web Scraping

### 5.1 Extrair Links de uma Página

```python
from bs4 import BeautifulSoup
import requests
from urllib.parse import urljoin

def extract_links(url: str) -> list[dict]:
    """Extract all links from a webpage."""
    response = requests.get(url)
    soup = BeautifulSoup(response.text, "html.parser")
    
    links = []
    for a in soup.find_all("a", href=True):
        href = a["href"]
        # Converter para URL absoluta
        absolute_url = urljoin(url, href)
        
        links.append({
            "text": a.get_text(strip=True),
            "url": absolute_url
        })
    
    return links

# Uso
links = extract_links("https://www.python.org")
for link in links[:10]:
    print(f"{link['text']}: {link['url']}")
```

### 5.2 Extrair Tabela HTML

```python
from bs4 import BeautifulSoup
import pandas as pd

html = """
<table id="dados">
    <thead>
        <tr><th>Nome</th><th>Idade</th><th>Cidade</th></tr>
    </thead>
    <tbody>
        <tr><td>Ana</td><td>25</td><td>São Paulo</td></tr>
        <tr><td>Bob</td><td>30</td><td>Rio de Janeiro</td></tr>
        <tr><td>Carol</td><td>28</td><td>Belo Horizonte</td></tr>
    </tbody>
</table>
"""

def extract_table(html: str, table_id: str) -> pd.DataFrame:
    """Extract HTML table to DataFrame."""
    soup = BeautifulSoup(html, "html.parser")
    table = soup.find("table", id=table_id)
    
    # Extrair headers
    headers = [th.get_text(strip=True) for th in table.find_all("th")]
    
    # Extrair linhas
    rows = []
    for tr in table.find("tbody").find_all("tr"):
        row = [td.get_text(strip=True) for td in tr.find_all("td")]
        rows.append(row)
    
    return pd.DataFrame(rows, columns=headers)

# Uso
df = extract_table(html, "dados")
print(df)
```

### 5.3 Scraping de E-commerce (Exemplo)

```python
from bs4 import BeautifulSoup
import requests
from dataclasses import dataclass
from typing import List

@dataclass
class Product:
    name: str
    price: float
    image_url: str
    link: str

def scrape_products(html: str) -> List[Product]:
    """Scrape products from HTML."""
    soup = BeautifulSoup(html, "html.parser")
    products = []
    
    for item in soup.select(".product-item"):
        name = item.select_one(".product-name").get_text(strip=True)
        
        price_text = item.select_one(".product-price").get_text(strip=True)
        price = float(price_text.replace("R$", "").replace(",", ".").strip())
        
        image_url = item.select_one("img")["src"]
        link = item.select_one("a")["href"]
        
        products.append(Product(name, price, image_url, link))
    
    return products

# Exemplo de HTML
html_example = """
<div class="product-list">
    <div class="product-item">
        <a href="/produto/1">
            <img src="/img/produto1.jpg">
            <span class="product-name">Produto 1</span>
            <span class="product-price">R$ 99,90</span>
        </a>
    </div>
    <div class="product-item">
        <a href="/produto/2">
            <img src="/img/produto2.jpg">
            <span class="product-name">Produto 2</span>
            <span class="product-price">R$ 149,90</span>
        </a>
    </div>
</div>
"""

products = scrape_products(html_example)
for p in products:
    print(f"{p.name}: R$ {p.price:.2f}")
```

### 5.4 Scraping com Paginação

```python
from bs4 import BeautifulSoup
import requests
from typing import Generator

def scrape_all_pages(base_url: str) -> Generator[dict, None, None]:
    """Scrape all pages from a paginated site."""
    page = 1
    
    while True:
        url = f"{base_url}?page={page}"
        print(f"Scraping: {url}")
        
        response = requests.get(url)
        soup = BeautifulSoup(response.text, "html.parser")
        
        items = soup.select(".item")
        
        if not items:
            break
        
        for item in items:
            yield {
                "title": item.select_one(".title").get_text(strip=True),
                "description": item.select_one(".desc").get_text(strip=True)
            }
        
        # Verificar se há próxima página
        next_btn = soup.select_one(".pagination .next")
        if not next_btn or "disabled" in next_btn.get("class", []):
            break
        
        page += 1

# Uso
# for item in scrape_all_pages("https://exemplo.com/listagem"):
#     print(item)
```

---

## 6. Modificando HTML

```python
from bs4 import BeautifulSoup

html = "<p>Texto original</p>"
soup = BeautifulSoup(html, "html.parser")

# Modificar texto
soup.p.string = "Texto modificado"

# Modificar atributo
soup.p["class"] = "novo-estilo"
soup.p["id"] = "paragrafo1"

# Adicionar novo elemento
from bs4 import Tag

new_tag = soup.new_tag("span")
new_tag.string = "novo conteúdo"
soup.p.append(new_tag)

# Inserir antes/depois
another_tag = soup.new_tag("strong")
another_tag.string = "Importante: "
soup.p.insert(0, another_tag)

# Remover elemento
# soup.p.span.decompose()  # remove completamente
# soup.p.span.extract()    # remove e retorna

print(soup.prettify())
```

---

## 7. Boas Práticas de Web Scraping

```python
import requests
from bs4 import BeautifulSoup
import time
from typing import Optional

class WebScraper:
    """Web scraper with best practices."""
    
    def __init__(self, delay: float = 1.0) -> None:
        self.session = requests.Session()
        self.delay = delay
        
        # Headers para simular navegador
        self.session.headers.update({
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9",
            "Accept-Language": "pt-BR,pt;q=0.9,en;q=0.8"
        })
    
    def get_soup(self, url: str) -> Optional[BeautifulSoup]:
        """Fetch URL and return BeautifulSoup object."""
        try:
            response = self.session.get(url, timeout=10)
            response.raise_for_status()
            
            # Delay entre requisições (respeitar o servidor)
            time.sleep(self.delay)
            
            return BeautifulSoup(response.text, "html.parser")
        
        except requests.RequestException as e:
            print(f"Erro ao acessar {url}: {e}")
            return None
    
    def check_robots_txt(self, url: str) -> str:
        """Check robots.txt of a site."""
        from urllib.parse import urlparse
        
        parsed = urlparse(url)
        robots_url = f"{parsed.scheme}://{parsed.netloc}/robots.txt"
        
        try:
            response = self.session.get(robots_url)
            return response.text
        except:
            return ""

# Uso
scraper = WebScraper(delay=2.0)  # 2 segundos entre requisições
soup = scraper.get_soup("https://exemplo.com")
```

---

## 8. Referência Rápida

### Métodos de Busca

| Método | Descrição |
|--------|-----------|
| `find(tag)` | Primeiro elemento |
| `find_all(tag)` | Todos os elementos |
| `find(class_="x")` | Por classe |
| `find(id="x")` | Por ID |
| `find(attrs={...})` | Por atributos |
| `select("css")` | CSS selector (todos) |
| `select_one("css")` | CSS selector (primeiro) |

### CSS Selectors

| Selector | Descrição |
|----------|-----------|
| `tag` | Por tag |
| `.class` | Por classe |
| `#id` | Por ID |
| `tag.class` | Tag com classe |
| `parent child` | Descendente |
| `parent > child` | Filho direto |
| `[attr="value"]` | Por atributo |

### Extração de Dados

| Propriedade | Descrição |
|-------------|-----------|
| `.string` | Texto direto |
| `.get_text()` | Todo o texto |
| `.attrs` | Dicionário de atributos |
| `["attr"]` | Valor do atributo |
| `.name` | Nome da tag |

---

## Referências

- [Documentação Oficial](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [CSS Selectors Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)

---

[← Requests](Requests.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Selenium →](Selenium.md)

