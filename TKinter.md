# 🖼️ TKinter

[← Voltar ao Índice](PythonBook.md)

---

## O que é o TKinter?

**TKinter** é a biblioteca padrão do Python para criar interfaces gráficas (GUI). Vem instalada por padrão com o Python e é ideal para criar aplicações desktop simples.

### Por que usar TKinter?

- **Padrão**: Já vem com Python, sem instalação extra
- **Simples**: Fácil de aprender e usar
- **Multiplataforma**: Funciona em Windows, macOS e Linux
- **Leve**: Não requer dependências externas

### Importação

```python
import tkinter as tk
from tkinter import ttk, messagebox, filedialog
```

---

## 1. Janela Básica

```python
import tkinter as tk

# Criar janela principal
root = tk.Tk()
root.title("Minha Aplicação")
root.geometry("400x300")  # largura x altura

# Iniciar loop principal
root.mainloop()
```

---

## 2. Widgets Básicos

### 2.1 Label (Texto)

```python
import tkinter as tk

root = tk.Tk()
root.title("Labels")

# Label simples
label1 = tk.Label(root, text="Olá, mundo!")
label1.pack()

# Label com formatação
label2 = tk.Label(
    root,
    text="Texto Formatado",
    font=("Arial", 16, "bold"),
    fg="blue",  # cor do texto
    bg="yellow"  # cor de fundo
)
label2.pack()

root.mainloop()
```

### 2.2 Button (Botão)

```python
import tkinter as tk

def on_click():
    print("Botão clicado!")

root = tk.Tk()

button = tk.Button(
    root,
    text="Clique Aqui",
    command=on_click,
    width=20,
    height=2
)
button.pack(pady=10)

root.mainloop()
```

### 2.3 Entry (Campo de Texto)

```python
import tkinter as tk

def get_text():
    text = entry.get()
    print(f"Texto digitado: {text}")

root = tk.Tk()

label = tk.Label(root, text="Digite seu nome:")
label.pack()

entry = tk.Entry(root, width=30)
entry.pack()

button = tk.Button(root, text="Mostrar", command=get_text)
button.pack()

root.mainloop()
```

### 2.4 Text (Área de Texto Multilinha)

```python
import tkinter as tk

root = tk.Tk()

text = tk.Text(root, height=10, width=40)
text.pack()

# Inserir texto
text.insert(tk.END, "Texto inicial...")

# Obter texto
def get_all_text():
    content = text.get("1.0", tk.END)
    print(content)

button = tk.Button(root, text="Obter Texto", command=get_all_text)
button.pack()

root.mainloop()
```

### 2.5 Checkbutton

```python
import tkinter as tk

root = tk.Tk()

# Variável para armazenar estado
var1 = tk.BooleanVar()
var2 = tk.BooleanVar()

check1 = tk.Checkbutton(root, text="Opção 1", variable=var1)
check1.pack()

check2 = tk.Checkbutton(root, text="Opção 2", variable=var2)
check2.pack()

def show_selection():
    print(f"Opção 1: {var1.get()}")
    print(f"Opção 2: {var2.get()}")

button = tk.Button(root, text="Mostrar", command=show_selection)
button.pack()

root.mainloop()
```

### 2.6 Radiobutton

```python
import tkinter as tk

root = tk.Tk()

var = tk.StringVar(value="opcao1")

radio1 = tk.Radiobutton(root, text="Opção 1", variable=var, value="opcao1")
radio1.pack()

radio2 = tk.Radiobutton(root, text="Opção 2", variable=var, value="opcao2")
radio2.pack()

radio3 = tk.Radiobutton(root, text="Opção 3", variable=var, value="opcao3")
radio3.pack()

def show_selection():
    print(f"Selecionado: {var.get()}")

button = tk.Button(root, text="Mostrar", command=show_selection)
button.pack()

root.mainloop()
```

### 2.7 Combobox (Dropdown)

```python
import tkinter as tk
from tkinter import ttk

root = tk.Tk()

label = tk.Label(root, text="Selecione uma cidade:")
label.pack()

combo = ttk.Combobox(
    root,
    values=["São Paulo", "Rio de Janeiro", "Belo Horizonte", "Curitiba"]
)
combo.pack()
combo.current(0)  # Selecionar primeiro item

def show_selection():
    print(f"Selecionado: {combo.get()}")

button = tk.Button(root, text="Mostrar", command=show_selection)
button.pack()

root.mainloop()
```

### 2.8 Listbox

```python
import tkinter as tk

root = tk.Tk()

listbox = tk.Listbox(root, height=5, selectmode=tk.SINGLE)
listbox.pack()

# Adicionar itens
items = ["Item 1", "Item 2", "Item 3", "Item 4", "Item 5"]
for item in items:
    listbox.insert(tk.END, item)

def show_selection():
    selection = listbox.curselection()
    if selection:
        print(f"Selecionado: {listbox.get(selection[0])}")

button = tk.Button(root, text="Mostrar Seleção", command=show_selection)
button.pack()

root.mainloop()
```

---

## 3. Layout

### 3.1 Pack

```python
import tkinter as tk

root = tk.Tk()

# Pack básico (empilha verticalmente)
tk.Label(root, text="Topo", bg="red").pack()
tk.Label(root, text="Meio", bg="green").pack()
tk.Label(root, text="Baixo", bg="blue").pack()

# Com opções
tk.Label(root, text="Esquerda", bg="yellow").pack(side=tk.LEFT)
tk.Label(root, text="Direita", bg="cyan").pack(side=tk.RIGHT)

# Com padding
tk.Button(root, text="Botão").pack(padx=20, pady=10)

root.mainloop()
```

### 3.2 Grid

```python
import tkinter as tk

root = tk.Tk()

# Criar grid
tk.Label(root, text="Nome:").grid(row=0, column=0, padx=5, pady=5)
tk.Entry(root).grid(row=0, column=1, padx=5, pady=5)

tk.Label(root, text="Email:").grid(row=1, column=0, padx=5, pady=5)
tk.Entry(root).grid(row=1, column=1, padx=5, pady=5)

tk.Label(root, text="Telefone:").grid(row=2, column=0, padx=5, pady=5)
tk.Entry(root).grid(row=2, column=1, padx=5, pady=5)

tk.Button(root, text="Enviar").grid(row=3, column=0, columnspan=2, pady=10)

root.mainloop()
```

### 3.3 Place (Posição Absoluta)

```python
import tkinter as tk

root = tk.Tk()
root.geometry("400x300")

# Posição absoluta
tk.Button(root, text="Botão 1").place(x=50, y=50)
tk.Button(root, text="Botão 2").place(x=150, y=100)

# Posição relativa (0.0 a 1.0)
tk.Button(root, text="Centro").place(relx=0.5, rely=0.5, anchor=tk.CENTER)

root.mainloop()
```

---

## 4. Frames (Containers)

```python
import tkinter as tk

root = tk.Tk()
root.title("Frames")

# Frame esquerdo
left_frame = tk.Frame(root, bg="lightblue", width=200, height=300)
left_frame.pack(side=tk.LEFT, fill=tk.Y)

tk.Label(left_frame, text="Menu", bg="lightblue").pack(pady=10)
tk.Button(left_frame, text="Opção 1").pack(pady=5)
tk.Button(left_frame, text="Opção 2").pack(pady=5)

# Frame direito
right_frame = tk.Frame(root, bg="white")
right_frame.pack(side=tk.RIGHT, fill=tk.BOTH, expand=True)

tk.Label(right_frame, text="Conteúdo Principal", bg="white").pack(pady=50)

root.mainloop()
```

---

## 5. Diálogos

### 5.1 Messagebox

```python
import tkinter as tk
from tkinter import messagebox

root = tk.Tk()

def show_info():
    messagebox.showinfo("Informação", "Esta é uma mensagem informativa.")

def show_warning():
    messagebox.showwarning("Aviso", "Esta é uma mensagem de aviso!")

def show_error():
    messagebox.showerror("Erro", "Ocorreu um erro!")

def ask_question():
    result = messagebox.askyesno("Pergunta", "Deseja continuar?")
    print(f"Resposta: {result}")

tk.Button(root, text="Info", command=show_info).pack(pady=5)
tk.Button(root, text="Aviso", command=show_warning).pack(pady=5)
tk.Button(root, text="Erro", command=show_error).pack(pady=5)
tk.Button(root, text="Pergunta", command=ask_question).pack(pady=5)

root.mainloop()
```

### 5.2 Filedialog

```python
import tkinter as tk
from tkinter import filedialog

root = tk.Tk()

def open_file():
    filename = filedialog.askopenfilename(
        title="Selecionar arquivo",
        filetypes=[("Arquivos de texto", "*.txt"), ("Todos os arquivos", "*.*")]
    )
    print(f"Arquivo selecionado: {filename}")

def save_file():
    filename = filedialog.asksaveasfilename(
        title="Salvar como",
        defaultextension=".txt",
        filetypes=[("Arquivos de texto", "*.txt")]
    )
    print(f"Salvar em: {filename}")

def select_folder():
    folder = filedialog.askdirectory(title="Selecionar pasta")
    print(f"Pasta selecionada: {folder}")

tk.Button(root, text="Abrir Arquivo", command=open_file).pack(pady=5)
tk.Button(root, text="Salvar Arquivo", command=save_file).pack(pady=5)
tk.Button(root, text="Selecionar Pasta", command=select_folder).pack(pady=5)

root.mainloop()
```

---

## 6. Menu

```python
import tkinter as tk
from tkinter import messagebox

root = tk.Tk()
root.title("Aplicação com Menu")

# Criar barra de menu
menubar = tk.Menu(root)
root.config(menu=menubar)

# Menu Arquivo
file_menu = tk.Menu(menubar, tearoff=0)
menubar.add_cascade(label="Arquivo", menu=file_menu)
file_menu.add_command(label="Novo", command=lambda: print("Novo"))
file_menu.add_command(label="Abrir", command=lambda: print("Abrir"))
file_menu.add_command(label="Salvar", command=lambda: print("Salvar"))
file_menu.add_separator()
file_menu.add_command(label="Sair", command=root.quit)

# Menu Editar
edit_menu = tk.Menu(menubar, tearoff=0)
menubar.add_cascade(label="Editar", menu=edit_menu)
edit_menu.add_command(label="Copiar")
edit_menu.add_command(label="Colar")
edit_menu.add_command(label="Recortar")

# Menu Ajuda
help_menu = tk.Menu(menubar, tearoff=0)
menubar.add_cascade(label="Ajuda", menu=help_menu)
help_menu.add_command(
    label="Sobre",
    command=lambda: messagebox.showinfo("Sobre", "Minha Aplicação v1.0")
)

root.mainloop()
```

---

## 7. Exemplo Completo: Cadastro

```python
import tkinter as tk
from tkinter import ttk, messagebox

class CadastroApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Sistema de Cadastro")
        self.root.geometry("500x400")
        
        self.create_widgets()
    
    def create_widgets(self):
        # Frame principal
        main_frame = tk.Frame(self.root, padx=20, pady=20)
        main_frame.pack(fill=tk.BOTH, expand=True)
        
        # Título
        title = tk.Label(
            main_frame,
            text="Cadastro de Usuário",
            font=("Arial", 16, "bold")
        )
        title.grid(row=0, column=0, columnspan=2, pady=10)
        
        # Campos
        tk.Label(main_frame, text="Nome:").grid(row=1, column=0, sticky="e", pady=5)
        self.entry_nome = tk.Entry(main_frame, width=30)
        self.entry_nome.grid(row=1, column=1, pady=5)
        
        tk.Label(main_frame, text="Email:").grid(row=2, column=0, sticky="e", pady=5)
        self.entry_email = tk.Entry(main_frame, width=30)
        self.entry_email.grid(row=2, column=1, pady=5)
        
        tk.Label(main_frame, text="Cidade:").grid(row=3, column=0, sticky="e", pady=5)
        self.combo_cidade = ttk.Combobox(
            main_frame,
            values=["São Paulo", "Rio de Janeiro", "Belo Horizonte", "Curitiba"],
            width=27
        )
        self.combo_cidade.grid(row=3, column=1, pady=5)
        
        tk.Label(main_frame, text="Gênero:").grid(row=4, column=0, sticky="e", pady=5)
        self.var_genero = tk.StringVar(value="M")
        frame_genero = tk.Frame(main_frame)
        frame_genero.grid(row=4, column=1, sticky="w")
        tk.Radiobutton(frame_genero, text="Masculino", variable=self.var_genero, value="M").pack(side=tk.LEFT)
        tk.Radiobutton(frame_genero, text="Feminino", variable=self.var_genero, value="F").pack(side=tk.LEFT)
        
        self.var_newsletter = tk.BooleanVar()
        tk.Checkbutton(
            main_frame,
            text="Receber newsletter",
            variable=self.var_newsletter
        ).grid(row=5, column=1, sticky="w", pady=5)
        
        # Botões
        frame_buttons = tk.Frame(main_frame)
        frame_buttons.grid(row=6, column=0, columnspan=2, pady=20)
        
        tk.Button(frame_buttons, text="Cadastrar", command=self.cadastrar, width=12).pack(side=tk.LEFT, padx=5)
        tk.Button(frame_buttons, text="Limpar", command=self.limpar, width=12).pack(side=tk.LEFT, padx=5)
        
        # Lista de cadastrados
        tk.Label(main_frame, text="Cadastrados:").grid(row=7, column=0, sticky="nw")
        self.listbox = tk.Listbox(main_frame, height=5, width=40)
        self.listbox.grid(row=7, column=1, pady=5)
    
    def cadastrar(self):
        nome = self.entry_nome.get()
        email = self.entry_email.get()
        cidade = self.combo_cidade.get()
        genero = self.var_genero.get()
        newsletter = self.var_newsletter.get()
        
        if not nome or not email:
            messagebox.showwarning("Aviso", "Preencha nome e email!")
            return
        
        # Adicionar à lista
        info = f"{nome} | {email} | {cidade} | {genero}"
        self.listbox.insert(tk.END, info)
        
        messagebox.showinfo("Sucesso", f"Usuário {nome} cadastrado!")
        self.limpar()
    
    def limpar(self):
        self.entry_nome.delete(0, tk.END)
        self.entry_email.delete(0, tk.END)
        self.combo_cidade.set("")
        self.var_genero.set("M")
        self.var_newsletter.set(False)

# Executar
if __name__ == "__main__":
    root = tk.Tk()
    app = CadastroApp(root)
    root.mainloop()
```

---

## 8. Referência Rápida

### Widgets

| Widget | Código |
|--------|--------|
| Janela | `tk.Tk()` |
| Label | `tk.Label(root, text="...")` |
| Botão | `tk.Button(root, text="...", command=func)` |
| Entry | `tk.Entry(root)` |
| Text | `tk.Text(root)` |
| Checkbox | `tk.Checkbutton(root, variable=var)` |
| Radiobutton | `tk.Radiobutton(root, variable=var, value="...")` |
| Combobox | `ttk.Combobox(root, values=[...])` |
| Listbox | `tk.Listbox(root)` |
| Frame | `tk.Frame(root)` |

### Layout

| Método | Descrição |
|--------|-----------|
| `.pack()` | Empilha widgets |
| `.grid(row, column)` | Grade de posições |
| `.place(x, y)` | Posição absoluta |

### Diálogos

| Função | Descrição |
|--------|-----------|
| `messagebox.showinfo()` | Informação |
| `messagebox.showwarning()` | Aviso |
| `messagebox.showerror()` | Erro |
| `messagebox.askyesno()` | Sim/Não |
| `filedialog.askopenfilename()` | Abrir arquivo |
| `filedialog.asksaveasfilename()` | Salvar arquivo |

---

## Referências

- [Documentação Oficial](https://docs.python.org/3/library/tkinter.html)
- [TkDocs Tutorial](https://tkdocs.com/tutorial/)

---

[← pywin32](pywin32.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: SciPy →](SciPy.md)

