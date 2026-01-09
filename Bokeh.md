# 🌟 Bokeh

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Bokeh?

**Bokeh** é uma biblioteca para criação de gráficos interativos focada em aplicações web modernas. É ideal para criar visualizações de dados elegantes e interativas que podem ser incorporadas em páginas web ou servidas como aplicações standalone.

### Por que usar Bokeh?

- **Interatividade**: Zoom, pan, hover, seleção nativa
- **Web**: Gera HTML/JavaScript sem dependências
- **Streaming**: Suporte a dados em tempo real
- **Servidor**: Pode criar aplicações web interativas
- **Big Data**: Eficiente com grandes volumes de dados

### Instalação

```bash
pip install bokeh
```

### Importação Padrão

```python
from bokeh.plotting import figure, show, output_file, output_notebook
from bokeh.io import export_png  # requer selenium e webdriver
```

---

## 1. Conceitos Básicos

### 1.1 Primeiro Gráfico

```python
from bokeh.plotting import figure, show, output_file

# Definir saída (arquivo HTML)
output_file("primeiro_grafico.html")

# Criar figura
p = figure(title="Meu Primeiro Gráfico", 
           x_axis_label="X", 
           y_axis_label="Y",
           width=800, height=400)

# Adicionar linha
p.line([1, 2, 3, 4, 5], [6, 7, 2, 4, 5], line_width=2)

# Mostrar
show(p)
```

### 1.2 No Jupyter Notebook

```python
from bokeh.plotting import figure, show, output_notebook

# Habilitar saída no notebook
output_notebook()

p = figure(title="Gráfico no Notebook", width=600, height=400)
p.circle([1, 2, 3, 4], [4, 3, 2, 1], size=15, color="navy")
show(p)
```

---

## 2. Gráficos Básicos

### 2.1 Linha

```python
from bokeh.plotting import figure, show, output_file
import numpy as np

output_file("linha.html")

x = np.linspace(0, 10, 100)
y = np.sin(x)

p = figure(title="Função Seno", width=800, height=400)

# Linha simples
p.line(x, y, line_width=2, color="blue", legend_label="sin(x)")

# Múltiplas linhas
p.line(x, np.cos(x), line_width=2, color="red", legend_label="cos(x)")

# Configurar legenda
p.legend.location = "top_right"
p.legend.click_policy = "hide"  # clique para esconder

show(p)
```

### 2.2 Dispersão (Scatter)

```python
from bokeh.plotting import figure, show, output_file
import numpy as np

output_file("scatter.html")

np.random.seed(42)
x = np.random.randn(100)
y = np.random.randn(100)
colors = np.random.choice(["red", "blue", "green"], 100)
sizes = np.random.randint(5, 20, 100)

p = figure(title="Dispersão", width=800, height=600)

# Círculos
p.circle(x, y, size=sizes, color=colors, alpha=0.6)

# Outros marcadores disponíveis:
# p.square(), p.triangle(), p.diamond(), p.cross(), p.x()

show(p)
```

### 2.3 Barras

```python
from bokeh.plotting import figure, show, output_file

output_file("barras.html")

# Dados
categories = ["Python", "JavaScript", "Java", "C++", "Go"]
values = [85, 78, 65, 55, 45]

p = figure(x_range=categories, title="Popularidade",
           width=800, height=400)

# Barras verticais
p.vbar(x=categories, top=values, width=0.8, color="steelblue")

# Personalizar
p.xgrid.grid_line_color = None
p.y_range.start = 0

show(p)

# Barras horizontais
p2 = figure(y_range=categories, title="Popularidade (Horizontal)",
            width=800, height=400)
p2.hbar(y=categories, right=values, height=0.8, color="coral")
show(p2)
```

### 2.4 Barras Agrupadas

```python
from bokeh.plotting import figure, show, output_file
from bokeh.transform import dodge

output_file("barras_agrupadas.html")

quarters = ["Q1", "Q2", "Q3", "Q4"]
product_a = [100, 120, 90, 150]
product_b = [80, 110, 95, 130]

p = figure(x_range=quarters, title="Vendas por Trimestre",
           width=800, height=400)

# Barras lado a lado
p.vbar(x=dodge("x", -0.15, range=p.x_range), top=product_a, 
       width=0.25, color="steelblue", legend_label="Produto A",
       source={"x": quarters})

p.vbar(x=dodge("x", 0.15, range=p.x_range), top=product_b,
       width=0.25, color="coral", legend_label="Produto B",
       source={"x": quarters})

p.legend.location = "top_left"
p.xgrid.grid_line_color = None

show(p)
```

---

## 3. Ferramentas Interativas

### 3.1 Hover Tool

```python
from bokeh.plotting import figure, show, output_file
from bokeh.models import HoverTool, ColumnDataSource

output_file("hover.html")

# Dados como ColumnDataSource
source = ColumnDataSource(data={
    "x": [1, 2, 3, 4, 5],
    "y": [6, 7, 2, 4, 5],
    "name": ["Ana", "Bob", "Carol", "David", "Eve"],
    "value": [100, 200, 150, 300, 250]
})

p = figure(title="Hover para ver detalhes", width=800, height=400)

# Círculos com dados
p.circle("x", "y", size=20, source=source, color="navy")

# Configurar hover
hover = HoverTool(tooltips=[
    ("Nome", "@name"),
    ("Valor", "@value"),
    ("Coordenada", "(@x, @y)")
])
p.add_tools(hover)

show(p)
```

### 3.2 Ferramentas de Navegação

```python
from bokeh.plotting import figure, show, output_file

output_file("ferramentas.html")

# Especificar ferramentas
tools = "pan,wheel_zoom,box_zoom,reset,save,hover"

p = figure(title="Gráfico com Ferramentas",
           tools=tools,
           width=800, height=400)

p.line([1, 2, 3, 4, 5], [5, 4, 3, 2, 1], line_width=2)

show(p)

# Ferramentas disponíveis:
# pan - arrastar para mover
# wheel_zoom - zoom com scroll
# box_zoom - zoom em área selecionada
# reset - voltar ao estado inicial
# save - salvar imagem
# hover - tooltip
# crosshair - linhas de mira
# tap - selecionar pontos
# box_select - selecionar área
# lasso_select - selecionar com laço
```

---

## 4. Layouts e Múltiplos Gráficos

### 4.1 Row e Column

```python
from bokeh.plotting import figure, show, output_file
from bokeh.layouts import row, column
import numpy as np

output_file("layout.html")

x = np.linspace(0, 10, 100)

# Criar múltiplos gráficos
p1 = figure(title="Seno", width=400, height=300)
p1.line(x, np.sin(x), color="blue")

p2 = figure(title="Cosseno", width=400, height=300)
p2.line(x, np.cos(x), color="red")

p3 = figure(title="Tangente", width=400, height=300)
p3.line(x, np.tan(x), color="green")
p3.y_range.start = -5
p3.y_range.end = 5

p4 = figure(title="Exponencial", width=400, height=300)
p4.line(x, np.exp(-x/5), color="purple")

# Layout em grid
layout = column(
    row(p1, p2),
    row(p3, p4)
)

show(layout)
```

### 4.2 Gridplot

```python
from bokeh.plotting import figure, show, output_file
from bokeh.layouts import gridplot
import numpy as np

output_file("gridplot.html")

x = np.linspace(0, 10, 100)

p1 = figure(title="Plot 1", width=300, height=300)
p1.circle(x, np.random.randn(100), size=5)

p2 = figure(title="Plot 2", width=300, height=300)
p2.line(x, np.sin(x))

p3 = figure(title="Plot 3", width=300, height=300)
p3.square(x, np.cos(x), size=5)

p4 = figure(title="Plot 4", width=300, height=300)
p4.triangle(x, np.tan(x), size=5)

# Grid de gráficos
grid = gridplot([[p1, p2], [p3, p4]])

show(grid)
```

### 4.3 Tabs

```python
from bokeh.plotting import figure, show, output_file
from bokeh.models import Panel, Tabs
import numpy as np

output_file("tabs.html")

x = np.linspace(0, 10, 100)

# Tab 1
p1 = figure(title="Seno", width=800, height=400)
p1.line(x, np.sin(x), color="blue", line_width=2)
tab1 = Panel(child=p1, title="Seno")

# Tab 2
p2 = figure(title="Cosseno", width=800, height=400)
p2.line(x, np.cos(x), color="red", line_width=2)
tab2 = Panel(child=p2, title="Cosseno")

# Tab 3
p3 = figure(title="Ambos", width=800, height=400)
p3.line(x, np.sin(x), color="blue", legend_label="sin")
p3.line(x, np.cos(x), color="red", legend_label="cos")
tab3 = Panel(child=p3, title="Ambos")

# Criar tabs
tabs = Tabs(tabs=[tab1, tab2, tab3])

show(tabs)
```

---

## 5. Gráficos Estatísticos

### 5.1 Histograma

```python
from bokeh.plotting import figure, show, output_file
import numpy as np

output_file("histograma.html")

# Dados
data = np.random.randn(1000)

# Calcular histograma
hist, edges = np.histogram(data, bins=30)

p = figure(title="Histograma", width=800, height=400)

# Barras do histograma
p.quad(top=hist, bottom=0, left=edges[:-1], right=edges[1:],
       fill_color="steelblue", line_color="white", alpha=0.7)

p.y_range.start = 0
p.xaxis.axis_label = "Valor"
p.yaxis.axis_label = "Frequência"

show(p)
```

### 5.2 Box Plot

```python
from bokeh.plotting import figure, show, output_file
import numpy as np
import pandas as pd

output_file("boxplot.html")

# Dados
np.random.seed(42)
df = pd.DataFrame({
    "group": np.repeat(["A", "B", "C", "D"], 100),
    "value": np.concatenate([
        np.random.normal(100, 10, 100),
        np.random.normal(90, 15, 100),
        np.random.normal(110, 20, 100),
        np.random.normal(85, 12, 100)
    ])
})

# Calcular estatísticas
groups = df.groupby("group")["value"]
q1 = groups.quantile(0.25)
q2 = groups.quantile(0.5)
q3 = groups.quantile(0.75)
iqr = q3 - q1
upper = q3 + 1.5 * iqr
lower = q1 - 1.5 * iqr

cats = ["A", "B", "C", "D"]

p = figure(x_range=cats, title="Box Plot", width=800, height=400)

# Caixas
p.vbar(cats, 0.7, q2, q3, fill_color="steelblue", line_color="black")
p.vbar(cats, 0.7, q1, q2, fill_color="steelblue", line_color="black")

# Bigodes
p.segment(cats, upper, cats, q3, line_color="black")
p.segment(cats, lower, cats, q1, line_color="black")

# Caps
p.rect(cats, upper, 0.2, 0.01, line_color="black")
p.rect(cats, lower, 0.2, 0.01, line_color="black")

p.xgrid.grid_line_color = None

show(p)
```

---

## 6. ColumnDataSource

O `ColumnDataSource` é a estrutura de dados central do Bokeh.

```python
from bokeh.plotting import figure, show, output_file
from bokeh.models import ColumnDataSource
import pandas as pd

output_file("columndatasource.html")

# A partir de dicionário
source1 = ColumnDataSource(data={
    "x": [1, 2, 3, 4, 5],
    "y": [6, 7, 2, 4, 5],
    "colors": ["red", "blue", "green", "orange", "purple"],
    "sizes": [10, 15, 20, 25, 30]
})

# A partir de DataFrame
df = pd.DataFrame({
    "x": [1, 2, 3, 4, 5],
    "y": [5, 4, 3, 2, 1],
    "label": ["A", "B", "C", "D", "E"]
})
source2 = ColumnDataSource(df)

p = figure(title="ColumnDataSource", width=800, height=400)

# Usar colunas como referência
p.circle("x", "y", size="sizes", color="colors", source=source1)

show(p)
```

---

## 7. Personalização

### 7.1 Temas

```python
from bokeh.plotting import figure, show, output_file
from bokeh.io import curdoc
from bokeh.themes import Theme

# Tema embutido
curdoc().theme = "dark_minimal"
# Outros: "light_minimal", "night_sky", "contrast"

output_file("tema.html")

p = figure(title="Tema Dark", width=800, height=400)
p.line([1, 2, 3, 4], [1, 4, 2, 3], line_width=2)
show(p)
```

### 7.2 Estilos Detalhados

```python
from bokeh.plotting import figure, show, output_file

output_file("estilos.html")

p = figure(title="Gráfico Personalizado", width=800, height=400)

# Dados
p.line([1, 2, 3, 4, 5], [1, 4, 2, 5, 3], line_width=3, color="navy")

# Título
p.title.text_font_size = "18pt"
p.title.text_color = "navy"
p.title.align = "center"

# Eixos
p.xaxis.axis_label = "Eixo X"
p.yaxis.axis_label = "Eixo Y"
p.xaxis.axis_label_text_font_size = "14pt"
p.yaxis.axis_label_text_font_size = "14pt"

# Grid
p.xgrid.grid_line_color = "lightgray"
p.ygrid.grid_line_color = "lightgray"
p.xgrid.grid_line_dash = "dashed"

# Fundo
p.background_fill_color = "#fafafa"
p.border_fill_color = "white"

# Outline
p.outline_line_color = "navy"
p.outline_line_width = 2

show(p)
```

---

## 8. Salvando Gráficos

```python
from bokeh.plotting import figure, output_file, save
from bokeh.io import export_png, export_svgs

# Criar gráfico
p = figure(title="Gráfico para Salvar", width=800, height=400)
p.line([1, 2, 3, 4, 5], [1, 4, 2, 5, 3])

# Salvar como HTML
output_file("grafico.html")
save(p)

# Salvar como PNG (requer selenium + webdriver)
# pip install selenium webdriver-manager
# export_png(p, filename="grafico.png")

# Salvar como SVG
# p.output_backend = "svg"
# export_svgs(p, filename="grafico.svg")
```

---

## 9. Exemplo Completo: Dashboard

```python
from bokeh.plotting import figure, show, output_file
from bokeh.layouts import column, row
from bokeh.models import ColumnDataSource, HoverTool, Div
import numpy as np
import pandas as pd

output_file("dashboard.html")

# Dados
np.random.seed(42)
months = ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun"]
revenue = [120, 135, 150, 145, 160, 175]
expenses = [80, 85, 95, 90, 100, 105]
profit = [r - e for r, e in zip(revenue, expenses)]

# Título
title = Div(text="<h1 style='text-align:center'>Dashboard Financeiro</h1>")

# Gráfico 1: Linha
p1 = figure(title="Receita vs Despesas", x_range=months, 
            width=500, height=300)
p1.line(months, revenue, line_width=3, color="green", legend_label="Receita")
p1.line(months, expenses, line_width=3, color="red", legend_label="Despesas")
p1.circle(months, revenue, size=10, color="green")
p1.circle(months, expenses, size=10, color="red")
p1.legend.location = "top_left"

# Gráfico 2: Barras (Lucro)
source = ColumnDataSource(data={
    "months": months,
    "profit": profit,
    "color": ["green" if p > 50 else "orange" for p in profit]
})

p2 = figure(title="Lucro Mensal", x_range=months, width=500, height=300)
p2.vbar(x="months", top="profit", width=0.7, color="color", source=source)

hover = HoverTool(tooltips=[("Mês", "@months"), ("Lucro", "@profit")])
p2.add_tools(hover)
p2.xgrid.grid_line_color = None

# Gráfico 3: Scatter
x = np.random.randn(50)
y = x + np.random.randn(50) * 0.5

p3 = figure(title="Correlação", width=500, height=300)
p3.circle(x, y, size=10, alpha=0.6, color="navy")

# Gráfico 4: Histograma
data = np.random.randn(500)
hist, edges = np.histogram(data, bins=20)

p4 = figure(title="Distribuição", width=500, height=300)
p4.quad(top=hist, bottom=0, left=edges[:-1], right=edges[1:],
        fill_color="steelblue", line_color="white")

# Layout
layout = column(
    title,
    row(p1, p2),
    row(p3, p4)
)

show(layout)
```

---

## 10. Referência Rápida

| Glifo | Código |
|-------|--------|
| Linha | `p.line(x, y)` |
| Círculo | `p.circle(x, y, size=10)` |
| Quadrado | `p.square(x, y, size=10)` |
| Triângulo | `p.triangle(x, y, size=10)` |
| Barra vertical | `p.vbar(x, top=y, width=0.8)` |
| Barra horizontal | `p.hbar(y, right=x, height=0.8)` |
| Retângulo | `p.rect(x, y, width, height)` |
| Área | `p.patch(x, y)` |

| Layout | Código |
|--------|--------|
| Linha horizontal | `row(p1, p2)` |
| Coluna vertical | `column(p1, p2)` |
| Grid | `gridplot([[p1, p2], [p3, p4]])` |
| Tabs | `Tabs(tabs=[tab1, tab2])` |

---

## Referências

- [Documentação Oficial](https://docs.bokeh.org/)
- [Galeria](https://docs.bokeh.org/en/latest/docs/gallery.html)
- [Tutorial](https://docs.bokeh.org/en/latest/docs/user_guide.html)

---

[← Plotly](Plotly.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: SciPy →](SciPy.md)

