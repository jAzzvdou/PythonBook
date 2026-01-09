# PythonBook - Projeto LaTeX

Este diretório contém o projeto LaTeX para compilar o livro **PythonBook - Uma Enciclopédia Prática de Python** em formato PDF.

## Estrutura do Projeto

```
latex/
├── main.tex              # Documento principal
├── chapters/             # Capítulos do livro
│   ├── boaspraticas.tex
│   ├── fundamentos.tex
│   ├── pandas.tex
│   ├── numpy.tex
│   ├── polars.tex
│   ├── matplotlib.tex
│   ├── seaborn.tex
│   ├── plotly.tex
│   ├── bokeh.tex
│   ├── requests.tex
│   ├── beautifulsoup.tex
│   ├── selenium.tex
│   ├── pyautogui.tex
│   ├── sqlalchemy.tex
│   ├── arrow.tex
│   ├── pathlib.tex
│   ├── docx.tex
│   ├── docxtpl.tex
│   ├── docx2pdf.tex
│   ├── pypdf2.tex
│   ├── pywin32.tex
│   ├── tkinter.tex
│   ├── scipy.tex
│   ├── os.tex
│   ├── sys.tex
│   ├── subprocess.tex
│   ├── re.tex
│   ├── json.tex
│   ├── datetime.tex
│   ├── time.tex
│   ├── logging.tex
│   └── threading.tex
└── README.md             # Este arquivo
```

## Requisitos

Para compilar o livro, você precisa de uma distribuição LaTeX instalada:

### Windows
- [MiKTeX](https://miktex.org/download)
- Ou [TeX Live](https://www.tug.org/texlive/)

### Linux
```bash
sudo apt-get install texlive-full
```

### macOS
```bash
brew install --cask mactex
```

## Pacotes LaTeX Necessários

O documento utiliza os seguintes pacotes (a maioria vem nas distribuições completas):

- `babel` (brazilian)
- `listings` (código fonte)
- `tcolorbox` (caixas de destaque)
- `tikz` (gráficos)
- `fontawesome5` (ícones)
- `hyperref` (links)
- `booktabs` (tabelas)

## Como Compilar

### Via Linha de Comando

```bash
cd latex
pdflatex main.tex
pdflatex main.tex  # executar 2x para índice
```

### Via Latexmk (recomendado)

```bash
cd latex
latexmk -pdf main.tex
```

### Via Editor

Use um editor LaTeX como:
- **TeXstudio**
- **VS Code** com extensão LaTeX Workshop
- **Overleaf** (online)

## Estrutura do Livro

O livro está dividido em 6 partes:

1. **Fundamentos** - Boas práticas e conceitos básicos de Python
2. **Manipulação de Dados** - Pandas, NumPy, Polars
3. **Visualização** - Matplotlib, Seaborn, Plotly, Bokeh
4. **Automação** - Requests, BeautifulSoup, Selenium, PyAutoGUI
5. **Utilitárias** - SQLAlchemy, Arrow, pathlib, documentos, etc.
6. **Built-in** - os, sys, subprocess, re, json, datetime, time, logging, threading

## Personalização

### Cores
As cores do tema estão definidas no início do `main.tex`:
- `pythonblue` - Azul do logo Python
- `pythonyellow` - Amarelo do logo Python
- `codebg` - Fundo de código

### Estilos de Código
O estilo do código Python está configurado em `lstdefinestyle{pythonstyle}`.

## Saída

O arquivo PDF gerado será `main.pdf` com:
- Capa estilizada
- Sumário interativo
- Links clicáveis
- Código com syntax highlighting
- Caixas de dicas e avisos

## Problemas Comuns

### Caracteres especiais
Se houver problemas com acentos, certifique-se de que o arquivo está em UTF-8.

### Pacotes faltando
O MiKTeX instala pacotes automaticamente. No TeX Live, use:
```bash
tlmgr install <pacote>
```

### Erros de compilação
Execute `pdflatex` duas vezes para resolver referências cruzadas.

