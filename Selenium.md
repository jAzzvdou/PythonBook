# 🤖 Selenium

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Selenium?

**Selenium** é uma ferramenta para automação de navegadores web. Permite controlar um navegador programaticamente, simulando ações de um usuário real como clicar, digitar, navegar e extrair dados de páginas dinâmicas.

### Por que usar Selenium?

- **Páginas dinâmicas**: Funciona com JavaScript/AJAX
- **Interação real**: Simula ações humanas no navegador
- **Testes**: Automação de testes de interface
- **Screenshots**: Captura de tela de páginas
- **Múltiplos navegadores**: Chrome, Firefox, Edge, Safari

### Quando usar Selenium vs BeautifulSoup?

| Situação | Ferramenta |
|----------|------------|
| HTML estático | BeautifulSoup |
| Conteúdo carregado por JavaScript | Selenium |
| Precisa clicar/interagir | Selenium |
| Apenas extrair dados | BeautifulSoup |
| Login com captcha | Selenium |
| Performance crítica | BeautifulSoup |

### Instalação

```bash
pip install selenium
pip install webdriver-manager  # gerencia drivers automaticamente
```

---

## 1. Configuração Básica

### 1.1 Chrome

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

# Configurar driver (webdriver-manager baixa automaticamente)
service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service)

# Acessar página
driver.get("https://www.google.com")

# Fechar navegador
driver.quit()
```

### 1.2 Chrome Headless (Sem Interface)

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
from webdriver_manager.chrome import ChromeDriverManager

# Configurar opções
options = Options()
options.add_argument("--headless")  # sem interface gráfica
options.add_argument("--no-sandbox")
options.add_argument("--disable-dev-shm-usage")
options.add_argument("--window-size=1920,1080")

# Criar driver
service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service, options=options)

driver.get("https://www.google.com")
print(driver.title)
driver.quit()
```

### 1.3 Firefox

```python
from selenium import webdriver
from selenium.webdriver.firefox.service import Service
from webdriver_manager.firefox import GeckoDriverManager

service = Service(GeckoDriverManager().install())
driver = webdriver.Firefox(service=service)

driver.get("https://www.google.com")
driver.quit()
```

### 1.4 Context Manager (Recomendado)

```python
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
from contextlib import contextmanager

@contextmanager
def get_driver():
    """Context manager for Selenium driver."""
    service = Service(ChromeDriverManager().install())
    driver = webdriver.Chrome(service=service)
    try:
        yield driver
    finally:
        driver.quit()

# Uso - fecha automaticamente
with get_driver() as driver:
    driver.get("https://www.google.com")
    print(driver.title)
```

---

## 2. Localizando Elementos

### 2.1 By - Estratégias de Localização

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager

service = Service(ChromeDriverManager().install())
driver = webdriver.Chrome(service=service)
driver.get("https://www.exemplo.com")

# Por ID
element = driver.find_element(By.ID, "meu-id")

# Por nome
element = driver.find_element(By.NAME, "username")

# Por classe
element = driver.find_element(By.CLASS_NAME, "btn-primary")

# Por tag
elements = driver.find_elements(By.TAG_NAME, "a")

# Por link text
element = driver.find_element(By.LINK_TEXT, "Clique aqui")
element = driver.find_element(By.PARTIAL_LINK_TEXT, "Clique")

# Por CSS selector
element = driver.find_element(By.CSS_SELECTOR, "div.container > p.intro")
element = driver.find_element(By.CSS_SELECTOR, "#menu a[href='/home']")

# Por XPath
element = driver.find_element(By.XPATH, "//div[@class='container']//p")
element = driver.find_element(By.XPATH, "//button[contains(text(), 'Enviar')]")

driver.quit()
```

### 2.2 find_element vs find_elements

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

# find_element - retorna primeiro elemento ou erro
element = driver.find_element(By.CSS_SELECTOR, ".item")

# find_elements - retorna lista (vazia se não encontrar)
elements = driver.find_elements(By.CSS_SELECTOR, ".item")

for item in elements:
    print(item.text)
```

### 2.3 XPath Úteis

```python
# Por texto exato
driver.find_element(By.XPATH, "//button[text()='Enviar']")

# Por texto parcial
driver.find_element(By.XPATH, "//button[contains(text(), 'Enviar')]")

# Por atributo
driver.find_element(By.XPATH, "//input[@type='email']")

# Múltiplos atributos
driver.find_element(By.XPATH, "//input[@type='text' and @name='usuario']")

# Pai de um elemento
driver.find_element(By.XPATH, "//span[@class='icon']/parent::button")

# Irmão seguinte
driver.find_element(By.XPATH, "//label[text()='Nome']/following-sibling::input")

# N-ésimo elemento
driver.find_element(By.XPATH, "(//div[@class='item'])[3]")  # terceiro item
```

---

## 3. Interagindo com Elementos

### 3.1 Cliques

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

# Clicar em elemento
button = driver.find_element(By.ID, "submit-btn")
button.click()

# Double click
from selenium.webdriver.common.action_chains import ActionChains

element = driver.find_element(By.ID, "element")
ActionChains(driver).double_click(element).perform()

# Right click (context menu)
ActionChains(driver).context_click(element).perform()
```

### 3.2 Digitando Texto

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys

# Digitar texto
input_field = driver.find_element(By.NAME, "username")
input_field.send_keys("meu_usuario")

# Limpar e digitar
input_field.clear()
input_field.send_keys("novo_texto")

# Teclas especiais
input_field.send_keys(Keys.ENTER)
input_field.send_keys(Keys.TAB)
input_field.send_keys(Keys.ESCAPE)

# Combinações de teclas
input_field.send_keys(Keys.CONTROL + "a")  # Selecionar tudo
input_field.send_keys(Keys.CONTROL + "c")  # Copiar
```

### 3.3 Formulários

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import Select

# Input de texto
driver.find_element(By.NAME, "email").send_keys("email@exemplo.com")
driver.find_element(By.NAME, "senha").send_keys("minhasenha123")

# Checkbox
checkbox = driver.find_element(By.ID, "aceito-termos")
if not checkbox.is_selected():
    checkbox.click()

# Radio button
radio = driver.find_element(By.CSS_SELECTOR, "input[value='opcao1']")
radio.click()

# Select/Dropdown
select_element = driver.find_element(By.ID, "pais")
select = Select(select_element)

select.select_by_visible_text("Brasil")     # por texto visível
select.select_by_value("BR")                # por value
select.select_by_index(0)                   # por índice

# Obter opção selecionada
print(select.first_selected_option.text)

# Todas as opções
for option in select.options:
    print(option.text)

# Submeter formulário
form = driver.find_element(By.ID, "meu-form")
form.submit()
```

### 3.4 Hover e Drag & Drop

```python
from selenium.webdriver.common.action_chains import ActionChains

# Hover
element = driver.find_element(By.ID, "menu")
ActionChains(driver).move_to_element(element).perform()

# Drag and Drop
source = driver.find_element(By.ID, "draggable")
target = driver.find_element(By.ID, "droppable")
ActionChains(driver).drag_and_drop(source, target).perform()
```

---

## 4. Esperas (Waits)

### 4.1 Implicit Wait

```python
from selenium import webdriver

driver = webdriver.Chrome()

# Espera implícita global (máximo de 10 segundos para encontrar elementos)
driver.implicitly_wait(10)

# Agora todos os find_element esperam até 10s
element = driver.find_element(By.ID, "elemento-dinamico")
```

### 4.2 Explicit Wait (Recomendado)

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
wait = WebDriverWait(driver, 10)  # máximo 10 segundos

# Esperar elemento estar presente
element = wait.until(
    EC.presence_of_element_located((By.ID, "meu-elemento"))
)

# Esperar elemento estar clicável
button = wait.until(
    EC.element_to_be_clickable((By.CSS_SELECTOR, "button.submit"))
)
button.click()

# Esperar elemento estar visível
element = wait.until(
    EC.visibility_of_element_located((By.ID, "resultado"))
)

# Esperar texto específico
wait.until(
    EC.text_to_be_present_in_element((By.ID, "status"), "Completo")
)

# Esperar elemento desaparecer
wait.until(
    EC.invisibility_of_element_located((By.ID, "loading"))
)

# Esperar URL conter texto
wait.until(EC.url_contains("/dashboard"))

# Esperar título conter texto
wait.until(EC.title_contains("Home"))
```

### 4.3 Expected Conditions Comuns

```python
from selenium.webdriver.support import expected_conditions as EC

# Elemento presente no DOM
EC.presence_of_element_located((By.ID, "id"))

# Elemento visível
EC.visibility_of_element_located((By.ID, "id"))

# Elemento clicável
EC.element_to_be_clickable((By.ID, "id"))

# Elemento invisível
EC.invisibility_of_element_located((By.ID, "id"))

# Texto presente no elemento
EC.text_to_be_present_in_element((By.ID, "id"), "texto")

# Valor presente no elemento
EC.text_to_be_present_in_element_value((By.ID, "id"), "valor")

# Alert presente
EC.alert_is_present()

# Frame disponível
EC.frame_to_be_available_and_switch_to_it((By.ID, "frame-id"))

# Número de janelas
EC.number_of_windows_to_be(2)
```

---

## 5. Navegação

### 5.1 Navegação Básica

```python
from selenium import webdriver

driver = webdriver.Chrome()

# Navegar para URL
driver.get("https://www.google.com")

# Atualizar página
driver.refresh()

# Voltar
driver.back()

# Avançar
driver.forward()

# URL atual
print(driver.current_url)

# Título da página
print(driver.title)
```

### 5.2 Janelas e Abas

```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("https://www.google.com")

# Janela/aba atual
original_window = driver.current_window_handle

# Abrir nova aba
driver.execute_script("window.open('https://www.github.com', '_blank');")

# Todas as janelas/abas
all_windows = driver.window_handles

# Trocar para nova aba
for window in all_windows:
    if window != original_window:
        driver.switch_to.window(window)
        break

print(driver.title)  # título da nova aba

# Voltar para aba original
driver.switch_to.window(original_window)

# Fechar aba atual
driver.close()

# Fechar navegador inteiro
driver.quit()
```

### 5.3 Frames e iFrames

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://exemplo.com")

# Entrar em frame por índice
driver.switch_to.frame(0)

# Entrar em frame por nome ou ID
driver.switch_to.frame("nome-do-frame")

# Entrar em frame por elemento
frame_element = driver.find_element(By.CSS_SELECTOR, "iframe.meu-frame")
driver.switch_to.frame(frame_element)

# Interagir com elementos dentro do frame
element = driver.find_element(By.ID, "elemento-no-frame")

# Voltar para o conteúdo principal
driver.switch_to.default_content()

# Voltar para o frame pai
driver.switch_to.parent_frame()
```

### 5.4 Alerts e Pop-ups

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()

# Esperar alert aparecer
wait = WebDriverWait(driver, 10)
alert = wait.until(EC.alert_is_present())

# Obter texto do alert
print(alert.text)

# Aceitar (OK)
alert.accept()

# Recusar (Cancel)
# alert.dismiss()

# Digitar em prompt
# alert.send_keys("minha resposta")
# alert.accept()
```

---

## 6. Screenshots e PDF

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

# Screenshot da página inteira
driver = webdriver.Chrome()
driver.get("https://www.google.com")
driver.save_screenshot("screenshot.png")

# Screenshot de elemento específico
element = driver.find_element(By.ID, "logo")
element.screenshot("logo.png")

# Salvar como PDF (Chrome headless)
options = Options()
options.add_argument("--headless")
options.add_argument("--print-to-pdf=pagina.pdf")

driver = webdriver.Chrome(options=options)
driver.get("https://www.exemplo.com")
```

---

## 7. Scroll

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://www.exemplo.com")

# Scroll para baixo (pixels)
driver.execute_script("window.scrollBy(0, 500);")

# Scroll para cima
driver.execute_script("window.scrollBy(0, -500);")

# Scroll até o final da página
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

# Scroll até elemento
element = driver.find_element(By.ID, "footer")
driver.execute_script("arguments[0].scrollIntoView();", element)

# Scroll suave até elemento
driver.execute_script("arguments[0].scrollIntoView({behavior: 'smooth'});", element)
```

---

## 8. Executando JavaScript

```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("https://www.exemplo.com")

# Executar JS simples
driver.execute_script("alert('Hello!');")

# Obter valor
title = driver.execute_script("return document.title;")
print(title)

# Manipular elemento
element = driver.find_element(By.ID, "meu-elemento")
driver.execute_script("arguments[0].style.border = '2px solid red';", element)

# Clicar via JS (útil para elementos ocultos)
driver.execute_script("arguments[0].click();", element)

# Remover elemento
driver.execute_script("arguments[0].remove();", element)

# Obter dados do localStorage
data = driver.execute_script("return localStorage.getItem('chave');")
```

---

## 9. Cookies

```python
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("https://www.exemplo.com")

# Obter todos os cookies
cookies = driver.get_cookies()
for cookie in cookies:
    print(f"{cookie['name']}: {cookie['value']}")

# Obter cookie específico
cookie = driver.get_cookie("session_id")

# Adicionar cookie
driver.add_cookie({
    "name": "meu_cookie",
    "value": "valor123",
    "domain": "exemplo.com"
})

# Deletar cookie
driver.delete_cookie("meu_cookie")

# Deletar todos os cookies
driver.delete_all_cookies()
```

---

## 10. Exemplo Completo: Automação de Login

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
from webdriver_manager.chrome import ChromeDriverManager
from contextlib import contextmanager
import time

@contextmanager
def get_chrome_driver(headless: bool = False):
    """Create Chrome driver with options."""
    options = Options()
    if headless:
        options.add_argument("--headless")
    options.add_argument("--no-sandbox")
    options.add_argument("--disable-dev-shm-usage")
    
    service = Service(ChromeDriverManager().install())
    driver = webdriver.Chrome(service=service, options=options)
    driver.implicitly_wait(5)
    
    try:
        yield driver
    finally:
        driver.quit()

def login_to_site(
    driver, 
    url: str, 
    username: str, 
    password: str
) -> bool:
    """Login to a website."""
    try:
        driver.get(url)
        
        wait = WebDriverWait(driver, 10)
        
        # Esperar campo de usuário e preencher
        username_field = wait.until(
            EC.presence_of_element_located((By.NAME, "username"))
        )
        username_field.clear()
        username_field.send_keys(username)
        
        # Preencher senha
        password_field = driver.find_element(By.NAME, "password")
        password_field.clear()
        password_field.send_keys(password)
        
        # Clicar no botão de login
        login_button = wait.until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, "button[type='submit']"))
        )
        login_button.click()
        
        # Verificar se login foi bem-sucedido
        wait.until(EC.url_contains("/dashboard"))
        
        return True
    
    except Exception as e:
        print(f"Erro no login: {e}")
        return False

# Uso
with get_chrome_driver(headless=False) as driver:
    success = login_to_site(
        driver,
        "https://exemplo.com/login",
        "meu_usuario",
        "minha_senha"
    )
    
    if success:
        print("Login realizado com sucesso!")
        # Continuar automação...
        time.sleep(3)
    else:
        print("Falha no login")
```

---

## 11. Exemplo: Web Scraping de Página Dinâmica

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
from bs4 import BeautifulSoup
from dataclasses import dataclass
from typing import List

@dataclass
class Product:
    name: str
    price: str
    url: str

def scrape_dynamic_page(url: str) -> List[Product]:
    """Scrape products from a dynamic page."""
    service = Service(ChromeDriverManager().install())
    driver = webdriver.Chrome(service=service)
    products = []
    
    try:
        driver.get(url)
        wait = WebDriverWait(driver, 10)
        
        # Esperar produtos carregarem
        wait.until(
            EC.presence_of_all_elements_located(
                (By.CSS_SELECTOR, ".product-card")
            )
        )
        
        # Scroll para carregar mais itens (se houver lazy loading)
        last_height = driver.execute_script(
            "return document.body.scrollHeight"
        )
        
        while True:
            driver.execute_script(
                "window.scrollTo(0, document.body.scrollHeight);"
            )
            
            # Esperar novos itens carregarem
            wait.until(lambda d: d.execute_script(
                "return document.body.scrollHeight"
            ) > last_height or True)
            
            new_height = driver.execute_script(
                "return document.body.scrollHeight"
            )
            
            if new_height == last_height:
                break
            
            last_height = new_height
        
        # Extrair dados com BeautifulSoup (mais eficiente para parsing)
        soup = BeautifulSoup(driver.page_source, "html.parser")
        
        for card in soup.select(".product-card"):
            name = card.select_one(".product-name").get_text(strip=True)
            price = card.select_one(".product-price").get_text(strip=True)
            link = card.select_one("a")["href"]
            
            products.append(Product(name, price, link))
    
    finally:
        driver.quit()
    
    return products

# Uso
# products = scrape_dynamic_page("https://loja.exemplo.com/produtos")
# for p in products:
#     print(f"{p.name}: {p.price}")
```

---

## 12. Referência Rápida

### Localização de Elementos

| Método | Código |
|--------|--------|
| ID | `By.ID, "id"` |
| Nome | `By.NAME, "name"` |
| Classe | `By.CLASS_NAME, "class"` |
| Tag | `By.TAG_NAME, "tag"` |
| CSS | `By.CSS_SELECTOR, "css"` |
| XPath | `By.XPATH, "xpath"` |
| Link | `By.LINK_TEXT, "text"` |

### Ações Comuns

| Ação | Código |
|------|--------|
| Clicar | `element.click()` |
| Digitar | `element.send_keys("texto")` |
| Limpar | `element.clear()` |
| Obter texto | `element.text` |
| Obter atributo | `element.get_attribute("attr")` |
| Está visível? | `element.is_displayed()` |
| Está habilitado? | `element.is_enabled()` |

### Navegação

| Ação | Código |
|------|--------|
| Acessar URL | `driver.get(url)` |
| Atualizar | `driver.refresh()` |
| Voltar | `driver.back()` |
| Avançar | `driver.forward()` |
| URL atual | `driver.current_url` |
| Título | `driver.title` |

---

## Referências

- [Documentação Oficial](https://selenium-python.readthedocs.io/)
- [WebDriver Manager](https://github.com/SergeyPirogov/webdriver_manager)
- [Selenium IDE](https://www.selenium.dev/selenium-ide/)

---

[← BeautifulSoup](BeautifulSoup.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: SQLAlchemy →](SQLAlchemy.md)

