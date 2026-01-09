# 📈 Plotly

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Plotly?

**Plotly** é uma biblioteca para criação de gráficos interativos. Os gráficos podem ser explorados com zoom, pan, hover (informações ao passar o mouse) e são ideais para dashboards e aplicações web.

### Por que usar Plotly?

- **Interatividade**: Zoom, pan, hover, seleção de dados
- **Web**: Gráficos exportáveis para HTML
- **Dashboards**: Integração com Dash para criar apps
- **Variedade**: Grande variedade de tipos de gráficos
- **3D**: Suporte nativo a gráficos 3D

### Instalação

```bash
pip install plotly
```

### Importação Padrão

```python
import plotly.express as px          # Interface simples (recomendada)
import plotly.graph_objects as go    # Interface detalhada
```

---

## 1. Plotly Express (Interface Simples)

### 1.1 Gráfico de Linha

```python
import plotly.express as px
import pandas as pd

# Dados
df = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=30, freq="D"),
    "value": [10, 12, 15, 14, 18, 20, 22, 19, 25, 28,
              30, 32, 29, 35, 38, 40, 42, 39, 45, 48,
              50, 52, 49, 55, 58, 60, 62, 59, 65, 68]
})

# Gráfico de linha
fig = px.line(df, x="date", y="value", 
              title="Evolução Diária",
              labels={"date": "Data", "value": "Valor"})

fig.show()  # abre no navegador

# Salvar como HTML
fig.write_html("grafico.html")
```

### 1.2 Múltiplas Linhas

```python
import plotly.express as px
import pandas as pd

# Dados no formato "long"
df = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=30, freq="D").tolist() * 2,
    "value": list(range(30)) + [x * 1.5 for x in range(30)],
    "category": ["A"] * 30 + ["B"] * 30
})

fig = px.line(df, x="date", y="value", color="category",
              title="Comparação de Categorias")

fig.show()
```

### 1.3 Gráfico de Barras

```python
import plotly.express as px
import pandas as pd

df = pd.DataFrame({
    "fruit": ["Maçã", "Banana", "Laranja", "Uva", "Manga"],
    "quantity": [45, 32, 28, 15, 12]
})

# Barras verticais
fig = px.bar(df, x="fruit", y="quantity", 
             title="Vendas de Frutas",
             color="fruit",
             text="quantity")  # valor na barra

fig.update_traces(textposition="outside")
fig.show()

# Barras horizontais
fig = px.bar(df, x="quantity", y="fruit", orientation="h",
             title="Vendas de Frutas (Horizontal)")
fig.show()
```

### 1.4 Barras Agrupadas e Empilhadas

```python
import plotly.express as px
import pandas as pd

df = pd.DataFrame({
    "quarter": ["Q1", "Q2", "Q3", "Q4"] * 2,
    "sales": [100, 120, 90, 150, 80, 110, 95, 130],
    "product": ["A", "A", "A", "A", "B", "B", "B", "B"]
})

# Agrupadas
fig = px.bar(df, x="quarter", y="sales", color="product",
             barmode="group", title="Vendas Agrupadas")
fig.show()

# Empilhadas
fig = px.bar(df, x="quarter", y="sales", color="product",
             barmode="stack", title="Vendas Empilhadas")
fig.show()
```

### 1.5 Gráfico de Dispersão (Scatter)

```python
import plotly.express as px
import pandas as pd
import numpy as np

np.random.seed(42)
df = pd.DataFrame({
    "x": np.random.randn(100),
    "y": np.random.randn(100),
    "size": np.random.rand(100) * 50,
    "category": np.random.choice(["A", "B", "C"], 100)
})

fig = px.scatter(df, x="x", y="y", 
                 color="category",      # cor por categoria
                 size="size",           # tamanho variável
                 hover_data=["size"],   # dados no hover
                 title="Gráfico de Dispersão Interativo")

fig.show()
```

### 1.6 Histograma

```python
import plotly.express as px
import numpy as np

# Dados
data = np.random.randn(1000)

fig = px.histogram(x=data, nbins=30,
                   title="Distribuição Normal",
                   labels={"x": "Valor", "count": "Frequência"})

fig.show()

# Com categorias
import pandas as pd
df = pd.DataFrame({
    "value": np.concatenate([np.random.randn(500), np.random.randn(500) + 2]),
    "group": ["A"] * 500 + ["B"] * 500
})

fig = px.histogram(df, x="value", color="group", 
                   barmode="overlay", opacity=0.7,
                   title="Distribuições Sobrepostas")
fig.show()
```

### 1.7 Box Plot

```python
import plotly.express as px
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "value": np.random.randn(400),
    "category": np.repeat(["A", "B", "C", "D"], 100)
})

fig = px.box(df, x="category", y="value",
             title="Box Plot por Categoria",
             color="category",
             notched=True)  # com notch

fig.show()
```

### 1.8 Gráfico de Pizza

```python
import plotly.express as px

df = pd.DataFrame({
    "language": ["Python", "JavaScript", "Java", "C++", "Outros"],
    "percentage": [35, 25, 20, 10, 10]
})

fig = px.pie(df, values="percentage", names="language",
             title="Popularidade das Linguagens",
             hole=0.3)  # 0 para pizza, >0 para donut

fig.show()
```

### 1.9 Heatmap

```python
import plotly.express as px
import pandas as pd
import numpy as np

# Matriz de correlação simulada
np.random.seed(42)
data = np.random.rand(10, 10)
df = pd.DataFrame(data, 
                  columns=[f"Col{i}" for i in range(10)],
                  index=[f"Row{i}" for i in range(10)])

fig = px.imshow(df, 
                text_auto=True,  # mostrar valores
                color_continuous_scale="Viridis",
                title="Heatmap")

fig.show()
```

---

## 2. Gráficos Avançados

### 2.1 Treemap

```python
import plotly.express as px

df = pd.DataFrame({
    "category": ["Eletrônicos", "Eletrônicos", "Eletrônicos",
                 "Roupas", "Roupas", "Alimentos", "Alimentos"],
    "subcategory": ["Celulares", "TVs", "Notebooks",
                    "Camisetas", "Calças", "Frutas", "Laticínios"],
    "sales": [150, 80, 120, 60, 40, 90, 70]
})

fig = px.treemap(df, path=["category", "subcategory"], values="sales",
                 title="Vendas por Categoria")

fig.show()
```

### 2.2 Sunburst

```python
import plotly.express as px

df = pd.DataFrame({
    "category": ["Eletrônicos", "Eletrônicos", "Eletrônicos",
                 "Roupas", "Roupas", "Alimentos", "Alimentos"],
    "subcategory": ["Celulares", "TVs", "Notebooks",
                    "Camisetas", "Calças", "Frutas", "Laticínios"],
    "sales": [150, 80, 120, 60, 40, 90, 70]
})

fig = px.sunburst(df, path=["category", "subcategory"], values="sales",
                  title="Vendas - Sunburst")

fig.show()
```

### 2.3 Mapa de Coordenadas Paralelas

```python
import plotly.express as px
import pandas as pd

df = px.data.iris()

fig = px.parallel_coordinates(df, 
                              dimensions=["sepal_length", "sepal_width", 
                                         "petal_length", "petal_width"],
                              color="species_id",
                              title="Coordenadas Paralelas - Iris")

fig.show()
```

### 2.4 Funnel (Funil)

```python
import plotly.express as px

df = pd.DataFrame({
    "stage": ["Visitantes", "Leads", "Qualificados", "Propostas", "Clientes"],
    "number": [5000, 2500, 1000, 500, 200]
})

fig = px.funnel(df, x="number", y="stage",
                title="Funil de Vendas")

fig.show()
```

---

## 3. Gráficos 3D

### 3.1 Scatter 3D

```python
import plotly.express as px
import numpy as np

np.random.seed(42)
n = 200

df = pd.DataFrame({
    "x": np.random.randn(n),
    "y": np.random.randn(n),
    "z": np.random.randn(n),
    "category": np.random.choice(["A", "B", "C"], n)
})

fig = px.scatter_3d(df, x="x", y="y", z="z", 
                    color="category",
                    title="Dispersão 3D")

fig.show()
```

### 3.2 Surface 3D

```python
import plotly.graph_objects as go
import numpy as np

# Criar superfície
x = np.linspace(-5, 5, 50)
y = np.linspace(-5, 5, 50)
X, Y = np.meshgrid(x, y)
Z = np.sin(np.sqrt(X**2 + Y**2))

fig = go.Figure(data=[go.Surface(z=Z, x=X, y=Y)])

fig.update_layout(
    title="Superfície 3D",
    scene=dict(
        xaxis_title="X",
        yaxis_title="Y",
        zaxis_title="Z"
    )
)

fig.show()
```

---

## 4. Graph Objects (Interface Detalhada)

### 4.1 Controle Total

```python
import plotly.graph_objects as go

# Criar figura
fig = go.Figure()

# Adicionar traces
fig.add_trace(go.Scatter(
    x=[1, 2, 3, 4, 5],
    y=[10, 15, 13, 17, 22],
    mode="lines+markers",
    name="Série A",
    line=dict(color="blue", width=2),
    marker=dict(size=10, symbol="circle")
))

fig.add_trace(go.Scatter(
    x=[1, 2, 3, 4, 5],
    y=[12, 14, 11, 18, 20],
    mode="lines+markers",
    name="Série B",
    line=dict(color="red", width=2, dash="dash"),
    marker=dict(size=10, symbol="square")
))

# Layout
fig.update_layout(
    title="Gráfico Personalizado",
    xaxis_title="X",
    yaxis_title="Y",
    legend_title="Séries",
    template="plotly_white"
)

fig.show()
```

### 4.2 Subplots

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import numpy as np

# Criar subplots
fig = make_subplots(rows=2, cols=2,
                    subplot_titles=("Linha", "Barras", "Scatter", "Histograma"))

x = np.linspace(0, 10, 50)

# Gráfico 1
fig.add_trace(go.Scatter(x=x, y=np.sin(x), mode="lines", name="sin"),
              row=1, col=1)

# Gráfico 2
fig.add_trace(go.Bar(x=["A", "B", "C"], y=[10, 20, 15], name="Categorias"),
              row=1, col=2)

# Gráfico 3
fig.add_trace(go.Scatter(x=np.random.randn(100), y=np.random.randn(100),
                         mode="markers", name="Pontos"),
              row=2, col=1)

# Gráfico 4
fig.add_trace(go.Histogram(x=np.random.randn(500), name="Distribuição"),
              row=2, col=2)

fig.update_layout(title="Dashboard com Subplots", height=800)

fig.show()
```

### 4.3 Gráficos Combinados

```python
import plotly.graph_objects as go

# Dados
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
revenue = [120, 135, 150, 145, 160, 175]
expenses = [80, 85, 95, 90, 100, 105]

fig = go.Figure()

# Barras
fig.add_trace(go.Bar(
    x=months, y=revenue,
    name="Receita",
    marker_color="green"
))

fig.add_trace(go.Bar(
    x=months, y=expenses,
    name="Despesas",
    marker_color="red"
))

# Linha (lucro)
profit = [r - e for r, e in zip(revenue, expenses)]
fig.add_trace(go.Scatter(
    x=months, y=profit,
    name="Lucro",
    mode="lines+markers",
    line=dict(color="blue", width=3),
    yaxis="y2"  # eixo Y secundário
))

# Layout com dois eixos Y
fig.update_layout(
    title="Receita, Despesas e Lucro",
    xaxis_title="Mês",
    yaxis_title="Valor (R$)",
    yaxis2=dict(
        title="Lucro (R$)",
        overlaying="y",
        side="right"
    ),
    barmode="group",
    legend=dict(x=0, y=1.1, orientation="h")
)

fig.show()
```

---

## 5. Personalização

### 5.1 Templates

```python
import plotly.express as px
import plotly.io as pio

# Templates disponíveis
# "plotly", "plotly_white", "plotly_dark", "ggplot2", 
# "seaborn", "simple_white", "none"

fig = px.line(x=[1, 2, 3], y=[1, 4, 9], template="plotly_dark")
fig.show()

# Definir template padrão
pio.templates.default = "plotly_white"
```

### 5.2 Layout Detalhado

```python
import plotly.express as px

fig = px.scatter(x=[1, 2, 3], y=[1, 4, 9])

fig.update_layout(
    # Título
    title=dict(
        text="Meu Gráfico",
        font=dict(size=24, color="navy"),
        x=0.5  # centralizado
    ),
    
    # Eixos
    xaxis=dict(
        title="Eixo X",
        showgrid=True,
        gridcolor="lightgray",
        zeroline=True,
        zerolinecolor="black"
    ),
    yaxis=dict(
        title="Eixo Y",
        showgrid=True,
        gridcolor="lightgray"
    ),
    
    # Fundo
    plot_bgcolor="white",
    paper_bgcolor="white",
    
    # Legenda
    legend=dict(
        orientation="h",
        x=0.5,
        y=-0.1,
        xanchor="center"
    ),
    
    # Tamanho
    width=800,
    height=500,
    
    # Margens
    margin=dict(l=50, r=50, t=80, b=50)
)

fig.show()
```

### 5.3 Anotações

```python
import plotly.express as px
import plotly.graph_objects as go

fig = px.line(x=[1, 2, 3, 4, 5], y=[10, 15, 13, 17, 22])

# Adicionar anotação
fig.add_annotation(
    x=3, y=13,
    text="Ponto importante!",
    showarrow=True,
    arrowhead=2,
    arrowsize=1,
    arrowwidth=2,
    arrowcolor="red",
    font=dict(size=14, color="red")
)

# Adicionar linha horizontal
fig.add_hline(y=15, line_dash="dash", line_color="gray",
              annotation_text="Média")

# Adicionar linha vertical
fig.add_vline(x=4, line_dash="dot", line_color="blue",
              annotation_text="Marco")

# Adicionar forma (retângulo)
fig.add_vrect(x0=2, x1=4, fillcolor="green", opacity=0.1,
              annotation_text="Período especial")

fig.show()
```

---

## 6. Animações

```python
import plotly.express as px
import pandas as pd
import numpy as np

# Criar dados para animação
np.random.seed(42)
dates = pd.date_range("2024-01-01", periods=12, freq="M")
df = pd.DataFrame({
    "date": dates.tolist() * 3,
    "value": np.random.randn(36).cumsum() + np.repeat([0, 5, 10], 12),
    "category": np.repeat(["A", "B", "C"], 12)
})
df["month"] = df["date"].dt.strftime("%Y-%m")

# Gráfico animado
fig = px.bar(df, x="category", y="value", color="category",
             animation_frame="month",
             range_y=[df["value"].min() - 2, df["value"].max() + 2],
             title="Evolução Mensal")

fig.show()

# Scatter animado (tipo Gapminder)
gapminder = px.data.gapminder()

fig = px.scatter(gapminder, x="gdpPercap", y="lifeExp",
                 size="pop", color="continent",
                 hover_name="country",
                 log_x=True,
                 animation_frame="year",
                 range_y=[25, 90],
                 title="Gapminder Animation")

fig.show()
```

---

## 7. Mapas

### 7.1 Choropleth (Mapa de Cores)

```python
import plotly.express as px

# Dados do Gapminder
gapminder = px.data.gapminder()
df_2007 = gapminder[gapminder["year"] == 2007]

fig = px.choropleth(df_2007, 
                    locations="iso_alpha",
                    color="gdpPercap",
                    hover_name="country",
                    color_continuous_scale="Viridis",
                    title="PIB per Capita (2007)")

fig.show()
```

### 7.2 Scatter no Mapa

```python
import plotly.express as px

# Usando dados de exemplo
df = px.data.carshare()

fig = px.scatter_mapbox(df, lat="centroid_lat", lon="centroid_lon",
                        color="peak_hour", size="car_hours",
                        hover_name="name",
                        mapbox_style="open-street-map",
                        title="Localização de Carros Compartilhados")

fig.show()
```

---

## 8. Salvando e Exportando

```python
import plotly.express as px

fig = px.line(x=[1, 2, 3], y=[1, 4, 9], title="Meu Gráfico")

# Salvar como HTML interativo
fig.write_html("grafico.html")

# Salvar como imagem (requer kaleido)
# pip install -U kaleido
fig.write_image("grafico.png", scale=2)  # scale para maior resolução
fig.write_image("grafico.pdf")
fig.write_image("grafico.svg")

# Obter JSON (para uso em web)
json_str = fig.to_json()
```

---

## 9. Exemplo Completo: Dashboard

```python
import plotly.express as px
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import pandas as pd
import numpy as np

# Dados
np.random.seed(42)
months = ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun"]
sales_a = [100, 120, 110, 140, 160, 180]
sales_b = [80, 90, 100, 110, 130, 150]

# Criar dashboard
fig = make_subplots(
    rows=2, cols=2,
    subplot_titles=("Vendas Mensais", "Distribuição de Vendas",
                    "Composição do Total", "Comparação A vs B"),
    specs=[[{"type": "scatter"}, {"type": "histogram"}],
           [{"type": "pie"}, {"type": "scatter"}]]
)

# 1. Gráfico de linha
fig.add_trace(
    go.Scatter(x=months, y=sales_a, mode="lines+markers", name="Produto A",
               line=dict(color="blue")),
    row=1, col=1
)
fig.add_trace(
    go.Scatter(x=months, y=sales_b, mode="lines+markers", name="Produto B",
               line=dict(color="red")),
    row=1, col=1
)

# 2. Histograma
all_sales = sales_a + sales_b
fig.add_trace(
    go.Histogram(x=all_sales, nbinsx=10, name="Distribuição",
                 marker_color="steelblue"),
    row=1, col=2
)

# 3. Pizza
fig.add_trace(
    go.Pie(labels=["Produto A", "Produto B"], 
           values=[sum(sales_a), sum(sales_b)],
           hole=0.4),
    row=2, col=1
)

# 4. Scatter
fig.add_trace(
    go.Scatter(x=sales_a, y=sales_b, mode="markers+text",
               text=months, textposition="top center",
               marker=dict(size=15, color="purple"),
               name="Correlação"),
    row=2, col=2
)

# Layout
fig.update_layout(
    title_text="Dashboard de Vendas",
    title_x=0.5,
    height=800,
    showlegend=True,
    template="plotly_white"
)

fig.show()
```

---

## 10. Referência Rápida

### Plotly Express

| Gráfico | Código |
|---------|--------|
| Linha | `px.line(df, x="x", y="y")` |
| Barras | `px.bar(df, x="cat", y="val")` |
| Scatter | `px.scatter(df, x="x", y="y")` |
| Histograma | `px.histogram(df, x="val")` |
| Box | `px.box(df, x="cat", y="val")` |
| Pizza | `px.pie(df, values="val", names="cat")` |
| Heatmap | `px.imshow(matrix)` |
| Treemap | `px.treemap(df, path=[...], values="val")` |
| Scatter 3D | `px.scatter_3d(df, x, y, z)` |

### Graph Objects

| Trace | Código |
|-------|--------|
| Linha/Scatter | `go.Scatter(x, y, mode="lines")` |
| Barras | `go.Bar(x, y)` |
| Histograma | `go.Histogram(x)` |
| Pizza | `go.Pie(labels, values)` |
| Heatmap | `go.Heatmap(z)` |
| Surface 3D | `go.Surface(z)` |

---

## Referências

- [Documentação Oficial](https://plotly.com/python/)
- [Plotly Express](https://plotly.com/python/plotly-express/)
- [Graph Objects](https://plotly.com/python/graph-objects/)
- [Galeria](https://plotly.com/python/basic-charts/)

---

[← Seaborn](Seaborn.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Bokeh →](Bokeh.md)

