# 🌐 Requests

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Requests?

**Requests** é a biblioteca padrão para fazer requisições HTTP em Python. É simples, elegante e poderosa, permitindo interagir com APIs REST, fazer download de arquivos, enviar dados para servidores e muito mais.

### Por que usar Requests?

- **Simplicidade**: API intuitiva e fácil de usar
- **Completa**: Suporta todos os métodos HTTP
- **Sessões**: Mantém cookies e configurações entre requisições
- **Autenticação**: Suporte a vários métodos de autenticação
- **Timeouts**: Controle de tempo limite de conexão

### Instalação

```bash
pip install requests
```

### Importação

```python
import requests
```

---

## 1. Métodos HTTP Básicos

### 1.1 GET - Obter Dados

```python
import requests

# GET simples
response = requests.get("https://api.github.com")

# Verificar status
print(response.status_code)  # 200
print(response.ok)           # True (status < 400)

# Obter conteúdo
print(response.text)         # texto da resposta
print(response.json())       # JSON como dicionário
print(response.content)      # bytes (para arquivos binários)

# Headers da resposta
print(response.headers)
print(response.headers["Content-Type"])
```

### 1.2 GET com Parâmetros

```python
import requests

# Parâmetros na URL
params = {
    "q": "python",
    "sort": "stars",
    "order": "desc"
}

response = requests.get(
    "https://api.github.com/search/repositories",
    params=params
)

# URL montada: https://api.github.com/search/repositories?q=python&sort=stars&order=desc
print(response.url)

data = response.json()
print(f"Total: {data['total_count']} repositórios")
```

### 1.3 POST - Enviar Dados

```python
import requests

# POST com dados de formulário
response = requests.post(
    "https://httpbin.org/post",
    data={"username": "user", "password": "pass"}
)

# POST com JSON
response = requests.post(
    "https://httpbin.org/post",
    json={"name": "João", "age": 30}
)

print(response.json())
```

### 1.4 Outros Métodos HTTP

```python
import requests

# PUT - Atualizar recurso completo
response = requests.put(
    "https://httpbin.org/put",
    json={"id": 1, "name": "João Atualizado"}
)

# PATCH - Atualizar parcialmente
response = requests.patch(
    "https://httpbin.org/patch",
    json={"name": "Novo Nome"}
)

# DELETE - Remover recurso
response = requests.delete("https://httpbin.org/delete")

# HEAD - Apenas headers (sem body)
response = requests.head("https://httpbin.org/get")
print(response.headers)

# OPTIONS - Métodos permitidos
response = requests.options("https://httpbin.org/get")
```

---

## 2. Headers e Autenticação

### 2.1 Headers Personalizados

```python
import requests

headers = {
    "User-Agent": "MeuApp/1.0",
    "Accept": "application/json",
    "Authorization": "Bearer meu_token_aqui",
    "X-Custom-Header": "valor_customizado"
}

response = requests.get(
    "https://api.github.com/user",
    headers=headers
)
```

### 2.2 Autenticação Básica

```python
import requests
from requests.auth import HTTPBasicAuth

# Forma 1: tuple
response = requests.get(
    "https://httpbin.org/basic-auth/user/pass",
    auth=("user", "pass")
)

# Forma 2: HTTPBasicAuth
response = requests.get(
    "https://httpbin.org/basic-auth/user/pass",
    auth=HTTPBasicAuth("user", "pass")
)

print(response.status_code)  # 200 se credenciais corretas
```

### 2.3 Token Bearer

```python
import requests

token = "seu_token_jwt_aqui"

headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.exemplo.com/dados",
    headers=headers
)
```

### 2.4 API Key

```python
import requests

# Via header
headers = {"X-API-Key": "sua_api_key"}
response = requests.get("https://api.exemplo.com/dados", headers=headers)

# Via parâmetro
params = {"api_key": "sua_api_key"}
response = requests.get("https://api.exemplo.com/dados", params=params)
```

---

## 3. Tratamento de Erros

### 3.1 Verificação de Status

```python
import requests

response = requests.get("https://httpbin.org/status/404")

# Verificar manualmente
if response.status_code == 200:
    print("Sucesso!")
elif response.status_code == 404:
    print("Não encontrado")
elif response.status_code >= 500:
    print("Erro do servidor")

# Usando ok
if response.ok:
    data = response.json()
else:
    print(f"Erro: {response.status_code}")
```

### 3.2 Exceções

```python
import requests
from requests.exceptions import (
    RequestException,
    ConnectionError,
    Timeout,
    HTTPError
)

def fetch_data(url: str) -> dict | None:
    """Fetch data from URL with error handling."""
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()  # Lança exceção se status >= 400
        return response.json()
    
    except ConnectionError:
        print("Erro de conexão - verifique sua internet")
    except Timeout:
        print("Timeout - servidor demorou muito para responder")
    except HTTPError as e:
        print(f"Erro HTTP: {e.response.status_code}")
    except RequestException as e:
        print(f"Erro na requisição: {e}")
    
    return None

# Uso
data = fetch_data("https://api.github.com")
if data:
    print("Dados recebidos com sucesso!")
```

---

## 4. Sessões

Sessões mantêm configurações, cookies e conexões entre requisições.

```python
import requests

# Criar sessão
session = requests.Session()

# Configurar headers padrão
session.headers.update({
    "User-Agent": "MeuApp/1.0",
    "Accept": "application/json"
})

# Configurar autenticação padrão
session.auth = ("user", "pass")

# Fazer requisições (cookies são mantidos automaticamente)
response1 = session.get("https://httpbin.org/cookies/set/nome/valor")
response2 = session.get("https://httpbin.org/cookies")

print(response2.json())  # {"cookies": {"nome": "valor"}}

# Fechar sessão
session.close()

# Ou usar context manager
with requests.Session() as session:
    session.headers.update({"Authorization": "Bearer token"})
    response = session.get("https://api.exemplo.com/dados")
```

---

## 5. Timeout e Retry

### 5.1 Timeout

```python
import requests

# Timeout único (connect e read)
response = requests.get("https://api.github.com", timeout=5)

# Timeout separado (connect, read)
response = requests.get(
    "https://api.github.com",
    timeout=(3.05, 27)  # 3.05s para conectar, 27s para ler
)
```

### 5.2 Retry com Backoff

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def create_session_with_retry(
    retries: int = 3,
    backoff_factor: float = 0.3,
    status_forcelist: tuple = (500, 502, 503, 504)
) -> requests.Session:
    """Create a session with automatic retry."""
    session = requests.Session()
    
    retry = Retry(
        total=retries,
        read=retries,
        connect=retries,
        backoff_factor=backoff_factor,
        status_forcelist=status_forcelist
    )
    
    adapter = HTTPAdapter(max_retries=retry)
    session.mount("http://", adapter)
    session.mount("https://", adapter)
    
    return session

# Uso
session = create_session_with_retry()
response = session.get("https://api.github.com")
```

---

## 6. Upload e Download de Arquivos

### 6.1 Download de Arquivo

```python
import requests

def download_file(url: str, filename: str) -> bool:
    """Download a file from URL."""
    try:
        response = requests.get(url, stream=True)
        response.raise_for_status()
        
        with open(filename, "wb") as file:
            for chunk in response.iter_content(chunk_size=8192):
                file.write(chunk)
        
        print(f"Arquivo salvo: {filename}")
        return True
    
    except requests.RequestException as e:
        print(f"Erro no download: {e}")
        return False

# Uso
download_file(
    "https://www.python.org/static/img/python-logo.png",
    "python_logo.png"
)
```

### 6.2 Download com Progresso

```python
import requests
from tqdm import tqdm  # pip install tqdm

def download_with_progress(url: str, filename: str) -> None:
    """Download file with progress bar."""
    response = requests.get(url, stream=True)
    total_size = int(response.headers.get("content-length", 0))
    
    with open(filename, "wb") as file:
        with tqdm(total=total_size, unit="B", unit_scale=True) as pbar:
            for chunk in response.iter_content(chunk_size=8192):
                file.write(chunk)
                pbar.update(len(chunk))

# Uso
download_with_progress("https://exemplo.com/arquivo.zip", "arquivo.zip")
```

### 6.3 Upload de Arquivo

```python
import requests

# Upload simples
with open("documento.pdf", "rb") as file:
    response = requests.post(
        "https://httpbin.org/post",
        files={"file": file}
    )

# Upload com nome e tipo
with open("imagem.jpg", "rb") as file:
    response = requests.post(
        "https://httpbin.org/post",
        files={"file": ("foto.jpg", file, "image/jpeg")}
    )

# Upload múltiplos arquivos
files = [
    ("files", ("doc1.pdf", open("doc1.pdf", "rb"), "application/pdf")),
    ("files", ("doc2.pdf", open("doc2.pdf", "rb"), "application/pdf"))
]
response = requests.post("https://httpbin.org/post", files=files)
```

---

## 7. Trabalhando com APIs REST

### 7.1 CRUD Completo

```python
import requests
from typing import Optional

class APIClient:
    """Simple REST API client."""
    
    def __init__(self, base_url: str, api_key: str) -> None:
        self.base_url = base_url.rstrip("/")
        self.session = requests.Session()
        self.session.headers.update({
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        })
    
    def _request(self, method: str, endpoint: str, **kwargs) -> dict:
        """Make HTTP request."""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = self.session.request(method, url, **kwargs)
        response.raise_for_status()
        return response.json()
    
    def get(self, endpoint: str, params: dict = None) -> dict:
        """GET request."""
        return self._request("GET", endpoint, params=params)
    
    def post(self, endpoint: str, data: dict) -> dict:
        """POST request."""
        return self._request("POST", endpoint, json=data)
    
    def put(self, endpoint: str, data: dict) -> dict:
        """PUT request."""
        return self._request("PUT", endpoint, json=data)
    
    def delete(self, endpoint: str) -> dict:
        """DELETE request."""
        return self._request("DELETE", endpoint)

# Uso
api = APIClient("https://api.exemplo.com", "seu_token")

# Listar recursos
users = api.get("/users")

# Obter um recurso
user = api.get("/users/1")

# Criar recurso
new_user = api.post("/users", {"name": "João", "email": "joao@email.com"})

# Atualizar recurso
updated = api.put("/users/1", {"name": "João Silva"})

# Deletar recurso
api.delete("/users/1")
```

### 7.2 Paginação

```python
import requests
from typing import Generator

def fetch_all_pages(
    url: str, 
    params: dict = None
) -> Generator[dict, None, None]:
    """Fetch all pages from paginated API."""
    params = params or {}
    page = 1
    
    while True:
        params["page"] = page
        response = requests.get(url, params=params)
        response.raise_for_status()
        
        data = response.json()
        
        if not data.get("results"):
            break
        
        yield from data["results"]
        
        if not data.get("next"):
            break
        
        page += 1

# Uso
for item in fetch_all_pages("https://api.exemplo.com/items"):
    print(item)
```

---

## 8. Proxy e SSL

### 8.1 Usando Proxy

```python
import requests

proxies = {
    "http": "http://10.10.1.10:3128",
    "https": "http://10.10.1.10:1080"
}

response = requests.get("https://httpbin.org/ip", proxies=proxies)

# Proxy com autenticação
proxies = {
    "http": "http://user:pass@10.10.1.10:3128"
}
```

### 8.2 SSL/TLS

```python
import requests

# Desabilitar verificação SSL (não recomendado em produção!)
response = requests.get("https://exemplo.com", verify=False)

# Usar certificado customizado
response = requests.get("https://exemplo.com", verify="/path/to/certfile")

# Certificado do cliente
response = requests.get(
    "https://exemplo.com",
    cert=("/path/client.cert", "/path/client.key")
)
```

---

## 9. Exemplos Práticos

### 9.1 Consumir API de CEP

```python
import requests

def get_address(cep: str) -> dict | None:
    """Get address from CEP using ViaCEP API."""
    cep_clean = cep.replace("-", "").replace(".", "")
    
    try:
        response = requests.get(
            f"https://viacep.com.br/ws/{cep_clean}/json/",
            timeout=5
        )
        response.raise_for_status()
        
        data = response.json()
        
        if "erro" in data:
            return None
        
        return {
            "cep": data["cep"],
            "street": data["logradouro"],
            "neighborhood": data["bairro"],
            "city": data["localidade"],
            "state": data["uf"]
        }
    
    except requests.RequestException:
        return None

# Uso
address = get_address("01310-100")
if address:
    print(f"{address['street']}, {address['city']}-{address['state']}")
```

### 9.2 Verificador de Sites

```python
import requests
from concurrent.futures import ThreadPoolExecutor
from typing import List, Tuple

def check_site(url: str) -> Tuple[str, bool, int]:
    """Check if a site is online."""
    try:
        response = requests.get(url, timeout=5)
        return (url, True, response.status_code)
    except requests.RequestException:
        return (url, False, 0)

def check_multiple_sites(urls: List[str]) -> List[Tuple[str, bool, int]]:
    """Check multiple sites in parallel."""
    with ThreadPoolExecutor(max_workers=10) as executor:
        results = list(executor.map(check_site, urls))
    return results

# Uso
sites = [
    "https://www.google.com",
    "https://www.github.com",
    "https://www.python.org",
    "https://site-inexistente-xyz.com"
]

for url, online, status in check_multiple_sites(sites):
    status_text = f"✅ Online ({status})" if online else "❌ Offline"
    print(f"{url}: {status_text}")
```

---

## 10. Referência Rápida

| Método | Código |
|--------|--------|
| GET | `requests.get(url)` |
| POST | `requests.post(url, json=data)` |
| PUT | `requests.put(url, json=data)` |
| PATCH | `requests.patch(url, json=data)` |
| DELETE | `requests.delete(url)` |

| Parâmetro | Descrição |
|-----------|-----------|
| `params` | Query string |
| `data` | Form data |
| `json` | JSON body |
| `headers` | Headers HTTP |
| `auth` | Autenticação |
| `timeout` | Tempo limite |
| `files` | Upload de arquivos |
| `verify` | Verificação SSL |

| Resposta | Descrição |
|----------|-----------|
| `.status_code` | Código HTTP |
| `.ok` | True se < 400 |
| `.text` | Corpo como string |
| `.json()` | Corpo como dict |
| `.content` | Corpo como bytes |
| `.headers` | Headers da resposta |

---

## Referências

- [Documentação Oficial](https://docs.python-requests.org/)
- [HTTP Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
- [Status Codes](https://httpstatuses.com/)

---

[← Bokeh](Bokeh.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: BeautifulSoup →](BeautifulSoup.md)

