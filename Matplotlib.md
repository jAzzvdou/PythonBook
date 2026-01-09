# 📊 Matplotlib

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Matplotlib?

**Matplotlib** é a biblioteca fundamental para criação de visualizações em Python. É a base para muitas outras bibliotecas de visualização (como Seaborn) e oferece controle completo sobre todos os aspectos de um gráfico.

### Instalação

```bash
pip install matplotlib
```

### Importação Padrão

```python
import matplotlib.pyplot as plt
import numpy as np
```

---

## 1. Conceitos Básicos

### 1.1 Estrutura de um Gráfico

```python
import matplotlib.pyplot as plt

# Figure: janela/container do gráfico
# Axes: área onde os dados são plotados
# Axis: eixos x e y

# Criar figura e eixos
fig, ax = plt.subplots()

# Plotar dados
ax.plot([1, 2, 3, 4], [1, 4, 2, 3])

# Exibir
plt.show()
```

### 1.2 Duas Interfaces

```python
import matplotlib.pyplot as plt

# Interface PYPLOT (implícita) - mais simples
plt.plot([1, 2, 3], [1, 4, 9])
plt.xlabel("X")
plt.ylabel("Y")
plt.title("Meu Gráfico")
plt.show()

# Interface ORIENTADA A OBJETOS (explícita) - mais controle
fig, ax = plt.subplots()
ax.plot([1, 2, 3], [1, 4, 9])
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_title("Meu Gráfico")
plt.show()
```

> 💡 **Recomendação**: Use a interface orientada a objetos para gráficos mais complexos.

---

## 2. Gráficos de Linha

### 2.1 Linha Simples

```python
import matplotlib.pyplot as plt
import numpy as np

# Dados
x: np.ndarray = np.linspace(0, 10, 100)
y: np.ndarray = np.sin(x)

# Criar gráfico
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Personalizar
ax.set_xlabel("Tempo (s)")
ax.set_ylabel("Amplitude")
ax.set_title("Onda Senoidal")
ax.grid(True)

plt.show()
```

### 2.2 Múltiplas Linhas

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(0, 10, 100)

fig, ax = plt.subplots(figsize=(10, 6))

# Múltiplas linhas com estilos diferentes
ax.plot(x, np.sin(x), label="sin(x)", color="blue", linestyle="-")
ax.plot(x, np.cos(x), label="cos(x)", color="red", linestyle="--")
ax.plot(x, np.sin(x) + np.cos(x), label="sin(x)+cos(x)", color="green", linestyle="-.")

# Legenda
ax.legend(loc="upper right")

ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_title("Funções Trigonométricas")
ax.grid(True, alpha=0.3)

plt.show()
```

### 2.3 Estilos de Linha e Marcadores

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

fig, ax = plt.subplots(figsize=(10, 6))

# Estilos de linha: '-', '--', '-.', ':'
# Marcadores: 'o', 's', '^', 'v', 'd', '*', 'x', '+'

ax.plot(x, y, 
        color="blue",           # cor
        linewidth=2,            # espessura da linha
        linestyle="--",         # estilo da linha
        marker="o",             # marcador
        markersize=10,          # tamanho do marcador
        markerfacecolor="red",  # cor do marcador
        markeredgecolor="black", # cor da borda do marcador
        alpha=0.7)              # transparência

plt.show()
```

---

## 3. Gráficos de Barra

### 3.1 Barras Verticais

```python
import matplotlib.pyplot as plt

# Dados
categories: list[str] = ["A", "B", "C", "D", "E"]
values: list[int] = [23, 45, 56, 78, 32]

fig, ax = plt.subplots(figsize=(10, 6))

# Criar barras
bars = ax.bar(categories, values, color="steelblue", edgecolor="black")

# Adicionar valores acima das barras
for bar, value in zip(bars, values):
    ax.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 1,
            str(value), ha="center", va="bottom", fontsize=10)

ax.set_xlabel("Categorias")
ax.set_ylabel("Valores")
ax.set_title("Gráfico de Barras")

plt.show()
```

### 3.2 Barras Horizontais

```python
import matplotlib.pyplot as plt

categories: list[str] = ["Python", "JavaScript", "Java", "C++", "Go"]
values: list[int] = [85, 78, 65, 55, 45]

fig, ax = plt.subplots(figsize=(10, 6))

# Barras horizontais
bars = ax.barh(categories, values, color="coral")

# Valores ao lado das barras
for bar, value in zip(bars, values):
    ax.text(bar.get_width() + 1, bar.get_y() + bar.get_height()/2,
            str(value), va="center")

ax.set_xlabel("Popularidade")
ax.set_title("Linguagens de Programação")

plt.show()
```

### 3.3 Barras Agrupadas

```python
import matplotlib.pyplot as plt
import numpy as np

# Dados
categories: list[str] = ["Q1", "Q2", "Q3", "Q4"]
product_a: list[int] = [20, 35, 30, 35]
product_b: list[int] = [25, 32, 34, 20]

x = np.arange(len(categories))
width: float = 0.35

fig, ax = plt.subplots(figsize=(10, 6))

# Duas séries de barras lado a lado
bars1 = ax.bar(x - width/2, product_a, width, label="Produto A", color="steelblue")
bars2 = ax.bar(x + width/2, product_b, width, label="Produto B", color="coral")

ax.set_xlabel("Trimestre")
ax.set_ylabel("Vendas")
ax.set_title("Vendas por Trimestre")
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.legend()

plt.show()
```

### 3.4 Barras Empilhadas

```python
import matplotlib.pyplot as plt

categories: list[str] = ["Q1", "Q2", "Q3", "Q4"]
product_a: list[int] = [20, 35, 30, 35]
product_b: list[int] = [25, 32, 34, 20]

fig, ax = plt.subplots(figsize=(10, 6))

# Barras empilhadas
ax.bar(categories, product_a, label="Produto A", color="steelblue")
ax.bar(categories, product_b, bottom=product_a, label="Produto B", color="coral")

ax.set_xlabel("Trimestre")
ax.set_ylabel("Vendas")
ax.set_title("Vendas Totais por Trimestre")
ax.legend()

plt.show()
```

---

## 4. Gráficos de Dispersão (Scatter)

```python
import matplotlib.pyplot as plt
import numpy as np

# Dados aleatórios
np.random.seed(42)
x: np.ndarray = np.random.randn(100)
y: np.ndarray = x + np.random.randn(100) * 0.5
colors: np.ndarray = np.random.rand(100)
sizes: np.ndarray = np.random.rand(100) * 500

fig, ax = plt.subplots(figsize=(10, 6))

# Scatter plot
scatter = ax.scatter(x, y, 
                     c=colors,      # cor baseada em valores
                     s=sizes,       # tamanho baseado em valores
                     alpha=0.6,     # transparência
                     cmap="viridis") # mapa de cores

# Barra de cores
plt.colorbar(scatter, ax=ax, label="Intensidade")

ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_title("Gráfico de Dispersão")

plt.show()
```

---

## 5. Histograma

```python
import matplotlib.pyplot as plt
import numpy as np

# Dados
np.random.seed(42)
data: np.ndarray = np.random.randn(1000)

fig, ax = plt.subplots(figsize=(10, 6))

# Histograma
n, bins, patches = ax.hist(data, 
                           bins=30,           # número de bins
                           color="steelblue",
                           edgecolor="black",
                           alpha=0.7)

# Linha de densidade (opcional)
from scipy import stats
x = np.linspace(data.min(), data.max(), 100)
ax.plot(x, stats.norm.pdf(x, data.mean(), data.std()) * len(data) * (bins[1] - bins[0]),
        color="red", linewidth=2, label="Distribuição Normal")

ax.set_xlabel("Valores")
ax.set_ylabel("Frequência")
ax.set_title("Histograma com Distribuição Normal")
ax.legend()

plt.show()
```

---

## 6. Gráfico de Pizza (Pie)

```python
import matplotlib.pyplot as plt

# Dados
labels: list[str] = ["Python", "JavaScript", "Java", "C++", "Outros"]
sizes: list[int] = [35, 25, 20, 10, 10]
colors: list[str] = ["#3776ab", "#f7df1e", "#f89820", "#00599C", "#gray"]
explode: tuple = (0.1, 0, 0, 0, 0)  # destaque para Python

fig, ax = plt.subplots(figsize=(10, 8))

# Gráfico de pizza
wedges, texts, autotexts = ax.pie(
    sizes,
    labels=labels,
    colors=colors,
    explode=explode,
    autopct="%1.1f%%",      # formato da porcentagem
    startangle=90,          # ângulo inicial
    shadow=True,
    textprops={"fontsize": 12}
)

ax.set_title("Popularidade das Linguagens", fontsize=14)

# Deixar circular
ax.axis("equal")

plt.show()
```

---

## 7. Box Plot

```python
import matplotlib.pyplot as plt
import numpy as np

# Dados
np.random.seed(42)
data: list[np.ndarray] = [
    np.random.normal(100, 10, 200),
    np.random.normal(90, 20, 200),
    np.random.normal(80, 30, 200),
    np.random.normal(70, 10, 200)
]

fig, ax = plt.subplots(figsize=(10, 6))

# Box plot
bp = ax.boxplot(data, 
                labels=["A", "B", "C", "D"],
                patch_artist=True,     # permite preencher as caixas
                notch=True)            # notch para intervalo de confiança

# Cores para cada caixa
colors = ["lightblue", "lightgreen", "lightyellow", "lightcoral"]
for patch, color in zip(bp["boxes"], colors):
    patch.set_facecolor(color)

ax.set_xlabel("Grupos")
ax.set_ylabel("Valores")
ax.set_title("Box Plot Comparativo")
ax.grid(True, alpha=0.3)

plt.show()
```

---

## 8. Subplots (Múltiplos Gráficos)

### 8.1 Grid de Subplots

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(0, 10, 100)

# Criar grid 2x2
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# Gráfico 1 (superior esquerdo)
axes[0, 0].plot(x, np.sin(x), color="blue")
axes[0, 0].set_title("Seno")

# Gráfico 2 (superior direito)
axes[0, 1].plot(x, np.cos(x), color="red")
axes[0, 1].set_title("Cosseno")

# Gráfico 3 (inferior esquerdo)
axes[1, 0].plot(x, np.tan(x), color="green")
axes[1, 0].set_ylim(-5, 5)  # limitar eixo y
axes[1, 0].set_title("Tangente")

# Gráfico 4 (inferior direito)
axes[1, 1].plot(x, np.exp(-x/5) * np.sin(x), color="purple")
axes[1, 1].set_title("Onda Amortecida")

# Ajustar espaçamento
plt.tight_layout()
plt.show()
```

### 8.2 Subplots com Tamanhos Diferentes

```python
import matplotlib.pyplot as plt
import numpy as np

fig = plt.figure(figsize=(12, 8))

# Criar grid personalizado
ax1 = fig.add_subplot(2, 2, 1)  # superior esquerdo
ax2 = fig.add_subplot(2, 2, 2)  # superior direito
ax3 = fig.add_subplot(2, 1, 2)  # linha inferior inteira

x = np.linspace(0, 10, 100)

ax1.plot(x, np.sin(x))
ax1.set_title("Gráfico 1")

ax2.plot(x, np.cos(x))
ax2.set_title("Gráfico 2")

ax3.plot(x, np.sin(x) * np.cos(x))
ax3.set_title("Gráfico 3 (mais largo)")

plt.tight_layout()
plt.show()
```

---

## 9. Personalização

### 9.1 Títulos e Labels

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(0, 10, 100)
y: np.ndarray = np.sin(x)

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Título
ax.set_title("Função Seno", fontsize=16, fontweight="bold", color="navy")

# Labels dos eixos
ax.set_xlabel("Tempo (segundos)", fontsize=12)
ax.set_ylabel("Amplitude", fontsize=12)

# Limites dos eixos
ax.set_xlim(0, 10)
ax.set_ylim(-1.5, 1.5)

# Ticks personalizados
ax.set_xticks([0, 2, 4, 6, 8, 10])
ax.set_yticks([-1, -0.5, 0, 0.5, 1])

plt.show()
```

### 9.2 Grid e Spines

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(-5, 5, 100)
y: np.ndarray = x ** 2

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y, linewidth=2)

# Grid
ax.grid(True, linestyle="--", alpha=0.5)

# Remover bordas superiores e direita
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

# Mover eixos para o centro
ax.spines["bottom"].set_position("zero")
ax.spines["left"].set_position("zero")

ax.set_title("Parábola y = x²")

plt.show()
```

### 9.3 Anotações

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(0, 10, 100)
y: np.ndarray = np.sin(x)

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Anotação simples
ax.annotate("Máximo", 
            xy=(np.pi/2, 1),           # ponto a anotar
            xytext=(np.pi/2 + 1, 1.2),  # posição do texto
            fontsize=12,
            arrowprops=dict(arrowstyle="->", color="black"))

# Texto simples
ax.text(7, 0.5, "Onda Senoidal", fontsize=14, style="italic")

# Linha horizontal de referência
ax.axhline(y=0, color="gray", linestyle="--", alpha=0.5)

# Linha vertical de referência
ax.axvline(x=np.pi, color="red", linestyle=":", alpha=0.7, label="π")

ax.legend()
plt.show()
```

### 9.4 Estilos Predefinidos

```python
import matplotlib.pyplot as plt

# Ver estilos disponíveis
print(plt.style.available)
# ['seaborn', 'ggplot', 'dark_background', 'fivethirtyeight', ...]

# Usar um estilo
plt.style.use("seaborn-v0_8-whitegrid")

# Ou temporariamente
with plt.style.context("dark_background"):
    plt.plot([1, 2, 3], [1, 4, 9])
    plt.show()

# Voltar ao padrão
plt.style.use("default")
```

---

## 10. Salvando Figuras

```python
import matplotlib.pyplot as plt
import numpy as np

x: np.ndarray = np.linspace(0, 10, 100)
y: np.ndarray = np.sin(x)

fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)
ax.set_title("Meu Gráfico")

# Salvar em diferentes formatos
fig.savefig("grafico.png", dpi=300, bbox_inches="tight")
fig.savefig("grafico.pdf", bbox_inches="tight")
fig.savefig("grafico.svg", bbox_inches="tight")

# Parâmetros úteis:
# dpi: resolução (dots per inch)
# bbox_inches="tight": remove espaço em branco extra
# facecolor: cor de fundo
# transparent: fundo transparente (para PNG)

fig.savefig("grafico_transparente.png", 
            dpi=300, 
            bbox_inches="tight", 
            transparent=True)

plt.close(fig)  # fechar figura após salvar
```

---

## 11. Exemplo Completo: Dashboard

```python
import matplotlib.pyplot as plt
import numpy as np

# Configurar estilo
plt.style.use("seaborn-v0_8-whitegrid")

# Dados
np.random.seed(42)
months: list[str] = ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun"]
revenue: list[int] = [120, 135, 150, 145, 160, 175]
expenses: list[int] = [80, 85, 95, 90, 100, 105]
profit: list[int] = [r - e for r, e in zip(revenue, expenses)]

# Criar figura com subplots
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
fig.suptitle("Dashboard Financeiro - 1º Semestre 2024", fontsize=16, fontweight="bold")

# 1. Gráfico de linha - Evolução
ax1 = axes[0, 0]
ax1.plot(months, revenue, marker="o", label="Receita", color="green", linewidth=2)
ax1.plot(months, expenses, marker="s", label="Despesas", color="red", linewidth=2)
ax1.fill_between(months, revenue, expenses, alpha=0.3, color="green")
ax1.set_title("Receita vs Despesas")
ax1.set_ylabel("Valor (mil R$)")
ax1.legend()
ax1.grid(True, alpha=0.3)

# 2. Gráfico de barras - Lucro
ax2 = axes[0, 1]
colors = ["green" if p > 50 else "orange" for p in profit]
bars = ax2.bar(months, profit, color=colors, edgecolor="black")
ax2.axhline(y=50, color="red", linestyle="--", label="Meta")
ax2.set_title("Lucro Mensal")
ax2.set_ylabel("Lucro (mil R$)")
ax2.legend()

# Adicionar valores nas barras
for bar, value in zip(bars, profit):
    ax2.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 1,
             f"{value}", ha="center", fontsize=10)

# 3. Gráfico de pizza - Distribuição
ax3 = axes[1, 0]
total_revenue = sum(revenue)
total_expenses = sum(expenses)
total_profit = total_revenue - total_expenses

ax3.pie([total_expenses, total_profit], 
        labels=["Despesas", "Lucro"],
        colors=["#ff6b6b", "#51cf66"],
        autopct="%1.1f%%",
        startangle=90,
        explode=(0, 0.05))
ax3.set_title("Distribuição da Receita Total")

# 4. Gráfico de área - Acumulado
ax4 = axes[1, 1]
cumulative_revenue = np.cumsum(revenue)
cumulative_expenses = np.cumsum(expenses)

ax4.fill_between(months, cumulative_revenue, alpha=0.5, label="Receita Acum.", color="green")
ax4.fill_between(months, cumulative_expenses, alpha=0.5, label="Despesas Acum.", color="red")
ax4.plot(months, cumulative_revenue, color="darkgreen", linewidth=2)
ax4.plot(months, cumulative_expenses, color="darkred", linewidth=2)
ax4.set_title("Valores Acumulados")
ax4.set_ylabel("Valor (mil R$)")
ax4.legend()

# Ajustar layout
plt.tight_layout()
plt.subplots_adjust(top=0.92)

plt.show()
```

---

## 12. Referência Rápida

| Tipo de Gráfico | Código |
|-----------------|--------|
| Linha | `ax.plot(x, y)` |
| Barras verticais | `ax.bar(x, y)` |
| Barras horizontais | `ax.barh(x, y)` |
| Dispersão | `ax.scatter(x, y)` |
| Histograma | `ax.hist(data, bins=30)` |
| Pizza | `ax.pie(sizes, labels=labels)` |
| Box plot | `ax.boxplot(data)` |
| Área | `ax.fill_between(x, y)` |

| Personalização | Código |
|----------------|--------|
| Título | `ax.set_title("Título")` |
| Label X | `ax.set_xlabel("X")` |
| Label Y | `ax.set_ylabel("Y")` |
| Legenda | `ax.legend()` |
| Grid | `ax.grid(True)` |
| Limites | `ax.set_xlim(0, 10)` |
| Salvar | `fig.savefig("fig.png", dpi=300)` |

---

## Referências

- [Documentação Oficial](https://matplotlib.org/stable/contents.html)
- [Galeria de Exemplos](https://matplotlib.org/stable/gallery/index.html)
- [Cheat Sheet](https://matplotlib.org/cheatsheets/)

---

[← Polars](Polars.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Seaborn →](Seaborn.md)

