# 🖱️ PyAutoGUI

[← Voltar ao Índice](PythonBook.md)

---

## O que é o PyAutoGUI?

**PyAutoGUI** é uma biblioteca Python para automação de interface gráfica (GUI). Permite controlar o mouse, teclado e fazer capturas de tela programaticamente, automatizando tarefas repetitivas no desktop.

### Por que usar PyAutoGUI?

- **Automação de tarefas**: Automatiza cliques, digitação e interações
- **Cross-platform**: Funciona em Windows, Mac e Linux
- **Captura de tela**: Screenshots e localização de imagens
- **Simples**: API intuitiva e fácil de usar
- **Fail-safe**: Mecanismo de segurança integrado

### Quando usar PyAutoGUI vs Selenium?

| Situação | Ferramenta |
|----------|------------|
| Automação de navegador | Selenium |
| Automação de desktop | PyAutoGUI |
| Aplicativos nativos | PyAutoGUI |
| Web scraping | Selenium |
| Preencher formulários web | Selenium |
| Controlar qualquer aplicativo | PyAutoGUI |

### Instalação

```bash
pip install pyautogui
```

No Linux, pode ser necessário:

```bash
sudo apt-get install scrot python3-tk python3-dev
```

---

## 1. Configuração Básica

```python
import pyautogui

# Configurações de segurança
pyautogui.FAILSAFE = True   # mover mouse para canto superior esquerdo para parar
pyautogui.PAUSE = 0.1       # pausa de 100ms entre cada comando

# Informações da tela
width, height = pyautogui.size()
print(f"Resolução: {width}x{height}")

# Posição atual do mouse
x, y = pyautogui.position()
print(f"Mouse em: ({x}, {y})")

# Verificar se posição está na tela
print(pyautogui.onScreen(500, 500))  # True ou False
```

---

## 2. Controle do Mouse

### 2.1 Movimentação

```python
import pyautogui

# Mover para posição absoluta
pyautogui.moveTo(100, 200)
pyautogui.moveTo(100, 200, duration=0.5)  # com animação

# Mover relativo à posição atual
pyautogui.move(50, 0)    # 50 pixels para direita
pyautogui.move(-50, 0)   # 50 pixels para esquerda
pyautogui.move(0, 100, duration=0.25)
```

### 2.2 Cliques

```python
import pyautogui

# Clique simples
pyautogui.click()
pyautogui.click(100, 200)  # clicar em posição específica

# Clique duplo
pyautogui.doubleClick()
pyautogui.doubleClick(100, 200)

# Clique triplo (selecionar parágrafo)
pyautogui.tripleClick()

# Clique direito
pyautogui.rightClick()
pyautogui.rightClick(100, 200)

# Clique do meio (scroll click)
pyautogui.middleClick()

# Múltiplos cliques
pyautogui.click(clicks=3, interval=0.1)
```

### 2.3 Arrastar (Drag)

```python
import pyautogui

# Arrastar relativo à posição atual
pyautogui.drag(100, 0)   # arrastar 100px para direita
pyautogui.drag(0, 100, duration=0.5)

# Arrastar até posição absoluta
pyautogui.dragTo(500, 500, duration=1)
pyautogui.dragTo(500, 500, button='right')  # arrastar com botão direito
```

### 2.4 Scroll

```python
import pyautogui

# Scroll vertical
pyautogui.scroll(3)    # scroll para cima
pyautogui.scroll(-3)   # scroll para baixo

# Scroll em posição específica
pyautogui.scroll(5, x=100, y=200)

# Scroll horizontal (se suportado)
pyautogui.hscroll(3)   # scroll para direita
pyautogui.hscroll(-3)  # scroll para esquerda
```

---

## 3. Controle do Teclado

### 3.1 Digitação

```python
import pyautogui

# Digitar texto
pyautogui.write("Ola, mundo!")
pyautogui.write("texto rapido", interval=0.05)  # com intervalo entre teclas

# Digitar com caracteres ASCII
pyautogui.typewrite("hello", interval=0.1)
```

> ⚠️ **Atenção**: A função `write()` funciona apenas com caracteres ASCII. Para caracteres especiais e acentos, use `pyperclip` com `hotkey('ctrl', 'v')`.

### 3.2 Teclas Especiais

```python
import pyautogui

# Pressionar tecla
pyautogui.press("enter")
pyautogui.press("tab")
pyautogui.press("escape")
pyautogui.press("space")

# Teclas de função
pyautogui.press("f1")
pyautogui.press("f5")

# Teclas de navegação
pyautogui.press("up")
pyautogui.press("down")
pyautogui.press("left")
pyautogui.press("right")
pyautogui.press("home")
pyautogui.press("end")
pyautogui.press("pageup")
pyautogui.press("pagedown")

# Pressionar múltiplas vezes
pyautogui.press("tab", presses=3)
pyautogui.press("down", presses=5, interval=0.1)
```

### 3.3 Combinações de Teclas

```python
import pyautogui

# Atalhos de teclado
pyautogui.hotkey("ctrl", "c")      # copiar
pyautogui.hotkey("ctrl", "v")      # colar
pyautogui.hotkey("ctrl", "s")      # salvar
pyautogui.hotkey("ctrl", "a")      # selecionar tudo
pyautogui.hotkey("ctrl", "z")      # desfazer
pyautogui.hotkey("alt", "tab")     # alternar janela
pyautogui.hotkey("alt", "f4")      # fechar janela
pyautogui.hotkey("ctrl", "shift", "esc")  # gerenciador de tarefas

# Manter tecla pressionada
pyautogui.keyDown("shift")
pyautogui.press("a")  # digita A maiúsculo
pyautogui.keyUp("shift")

# Com context manager (recomendado)
with pyautogui.hold("shift"):
    pyautogui.press(["a", "b", "c"])
```

---

## 4. Captura de Tela

### 4.1 Screenshots

```python
import pyautogui

# Capturar tela inteira
screenshot = pyautogui.screenshot()
screenshot.save("tela_completa.png")

# Capturar região específica
region = pyautogui.screenshot(region=(0, 0, 500, 400))
region.save("regiao.png")

# Retorna objeto PIL Image
from PIL import Image
img = pyautogui.screenshot()
print(type(img))  # <class 'PIL.Image.Image'>
```

### 4.2 Localizar Imagem na Tela

```python
import pyautogui

# Encontrar imagem na tela (retorna coordenadas)
location = pyautogui.locateOnScreen("botao.png")
if location:
    print(f"Encontrado em: {location}")
    # Box(left=100, top=200, width=50, height=30)

# Obter centro da imagem encontrada
center = pyautogui.locateCenterOnScreen("botao.png")
if center:
    x, y = center
    pyautogui.click(x, y)

# Com tolerância (grayscale para maior velocidade)
location = pyautogui.locateOnScreen(
    "botao.png",
    grayscale=True,
    confidence=0.9  # requer opencv
)

# Encontrar todas as ocorrências
for location in pyautogui.locateAllOnScreen("icone.png"):
    print(location)
```

> 💡 **Dica**: Para usar o parâmetro `confidence`, instale o OpenCV: `pip install opencv-python`

---

## 5. Caixas de Diálogo

```python
import pyautogui

# Caixa de alerta
pyautogui.alert("Processo concluído!")
pyautogui.alert("Erro encontrado", title="Erro")

# Caixa de confirmação
resposta = pyautogui.confirm("Deseja continuar?")
print(resposta)  # 'OK' ou 'Cancel'

# Com botões personalizados
resposta = pyautogui.confirm(
    "Escolha uma opção:",
    buttons=["Sim", "Não", "Cancelar"]
)

# Caixa de entrada de texto
texto = pyautogui.prompt("Digite seu nome:")
print(texto)

# Caixa de senha
senha = pyautogui.password("Digite a senha:")
print(senha)
```

---

## 6. Exemplos Práticos

### 6.1 Automação de Formulário

```python
import pyautogui
import time

def preencher_formulario(dados: dict) -> None:
    """Preenche formulário automaticamente."""
    time.sleep(2)  # tempo para posicionar
    
    for campo, valor in dados.items():
        pyautogui.write(valor)
        pyautogui.press("tab")
        time.sleep(0.2)
    
    # Submeter
    pyautogui.press("enter")

# Uso
dados = {
    "nome": "Joao Silva",
    "email": "joao@email.com",
    "telefone": "11999999999"
}
preencher_formulario(dados)
```

### 6.2 Clicar em Botão por Imagem

```python
import pyautogui
import time

def clicar_botao(imagem: str, tentativas: int = 5) -> bool:
    """Tenta clicar em botão identificado por imagem."""
    for i in range(tentativas):
        try:
            location = pyautogui.locateCenterOnScreen(
                imagem, 
                confidence=0.9
            )
            if location:
                pyautogui.click(location)
                return True
        except pyautogui.ImageNotFoundException:
            pass
        time.sleep(0.5)
    return False

# Uso
if clicar_botao("botao_enviar.png"):
    print("Botão clicado!")
else:
    print("Botão não encontrado")
```

### 6.3 Automação com Clipboard (Suporte a Unicode)

```python
import pyautogui
import pyperclip  # pip install pyperclip
import time

def copiar_e_colar_lista(itens: list, intervalo: float = 0.5) -> None:
    """Cola uma lista de itens, um por linha."""
    time.sleep(2)  # tempo para posicionar cursor
    
    for item in itens:
        # Usar pyperclip para suportar Unicode
        pyperclip.copy(item)
        pyautogui.hotkey("ctrl", "v")
        pyautogui.press("enter")
        time.sleep(intervalo)

# Uso
emails = [
    "usuário1@email.com",
    "usuário2@email.com",
    "usuário3@email.com"
]
copiar_e_colar_lista(emails)
```

### 6.4 Esperar Elemento Aparecer

```python
import pyautogui
import time

def esperar_imagem(imagem: str, timeout: int = 30) -> tuple:
    """Espera até imagem aparecer na tela."""
    inicio = time.time()
    
    while time.time() - inicio < timeout:
        try:
            location = pyautogui.locateCenterOnScreen(imagem)
            if location:
                return location
        except:
            pass
        time.sleep(0.5)
    
    raise TimeoutError(f"Imagem {imagem} não encontrada")

# Uso
try:
    pos = esperar_imagem("sucesso.png", timeout=60)
    print(f"Processo concluído! Ícone em: {pos}")
except TimeoutError as e:
    print(e)
```

### 6.5 Automação Segura

```python
import pyautogui

def automacao_segura():
    """Exemplo de automação com tratamento de erros."""
    # Sempre habilitar fail-safe
    pyautogui.FAILSAFE = True
    pyautogui.PAUSE = 0.1
    
    try:
        # Validar posições antes de clicar
        x, y = 1000, 500
        if pyautogui.onScreen(x, y):
            pyautogui.click(x, y)
        else:
            print("Posição fora da tela")
            return
        
        # Sua automação aqui
        pyautogui.write("texto")
        pyautogui.press("enter")
        
    except pyautogui.FailSafeException:
        print("Automação interrompida pelo usuário")
    except Exception as e:
        print(f"Erro: {e}")

automacao_segura()
```

---

## 7. Lista de Teclas

```python
# Teclas especiais disponíveis
teclas = [
    'enter', 'return', 'tab', 'space', 'backspace', 'delete',
    'escape', 'esc', 'insert', 'home', 'end', 'pageup', 'pagedown',
    'up', 'down', 'left', 'right',
    'f1', 'f2', 'f3', 'f4', 'f5', 'f6', 'f7', 'f8', 'f9', 'f10', 'f11', 'f12',
    'shift', 'ctrl', 'alt', 'win', 'command',
    'capslock', 'numlock', 'scrolllock',
    'printscreen', 'pause'
]

# Ver todas as teclas disponíveis
print(pyautogui.KEYBOARD_KEYS)
```

---

## 8. Referência Rápida

### Funções do Mouse

| Função | Descrição |
|--------|-----------|
| `moveTo(x, y)` | Move mouse para posição absoluta |
| `move(x, y)` | Move mouse relativamente |
| `click()` | Clique do mouse |
| `doubleClick()` | Clique duplo |
| `tripleClick()` | Clique triplo |
| `rightClick()` | Clique direito |
| `middleClick()` | Clique do meio |
| `drag(x, y)` | Arrastar relativamente |
| `dragTo(x, y)` | Arrastar para posição |
| `scroll(clicks)` | Scroll vertical |
| `hscroll(clicks)` | Scroll horizontal |

### Funções do Teclado

| Função | Descrição |
|--------|-----------|
| `write(text)` | Digitar texto |
| `typewrite(text)` | Digitar (alias) |
| `press(key)` | Pressionar tecla |
| `hotkey(*keys)` | Combinação de teclas |
| `keyDown(key)` | Segurar tecla |
| `keyUp(key)` | Soltar tecla |
| `hold(key)` | Context manager para segurar |

### Funções de Tela

| Função | Descrição |
|--------|-----------|
| `screenshot()` | Capturar tela |
| `locateOnScreen()` | Encontrar imagem |
| `locateCenterOnScreen()` | Centro da imagem |
| `locateAllOnScreen()` | Todas as ocorrências |
| `size()` | Resolução da tela |
| `position()` | Posição do mouse |
| `onScreen(x, y)` | Verificar se está na tela |

### Funções de Diálogo

| Função | Descrição |
|--------|-----------|
| `alert()` | Caixa de alerta |
| `confirm()` | Caixa de confirmação |
| `prompt()` | Entrada de texto |
| `password()` | Entrada de senha |

---

## Referências

- [Documentação Oficial](https://pyautogui.readthedocs.io/)
- [GitHub](https://github.com/asweigart/pyautogui)
- [PyAutoGUI Cheat Sheet](https://pyautogui.readthedocs.io/en/latest/quickstart.html)

---

[← Selenium](Selenium.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: SQLAlchemy →](SQLAlchemy.md)

