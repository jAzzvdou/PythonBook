# 🎨 Seaborn

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Seaborn?

**Seaborn** é uma biblioteca de visualização estatística construída sobre o Matplotlib. Ela oferece uma interface de alto nível para criar gráficos estatísticos atraentes e informativos com menos código.

### Por que usar Seaborn?

- **Simplicidade**: Gráficos complexos com poucas linhas de código
- **Estética**: Estilos modernos e paletas de cores atraentes
- **Estatística**: Gráficos estatísticos prontos (distribuições, regressões)
- **Integração**: Funciona perfeitamente com Pandas DataFrames

### Instalação

```bash
pip install seaborn
```

### Importação Padrão

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
```

---

## 1. Configuração e Estilos

### 1.1 Estilos Predefinidos

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Definir estilo
sns.set_style("whitegrid")  # white, dark, whitegrid, darkgrid, ticks

# Definir contexto (escala)
sns.set_context("notebook")  # paper, notebook, talk, poster

# Definir paleta de cores
sns.set_palette("husl")  # deep, muted, pastel, bright, dark, colorblind

# Configuração completa
sns.set_theme(style="whitegrid", palette="muted", font_scale=1.2)
```

### 1.2 Paletas de Cores

```python
import seaborn as sns
import matplotlib.pyplot as plt

# Paletas categóricas
sns.color_palette("deep")
sns.color_palette("pastel")
sns.color_palette("bright")
sns.color_palette("Set2")

# Paletas sequenciais
sns.color_palette("Blues")
sns.color_palette("viridis")

# Paletas divergentes
sns.color_palette("coolwarm")
sns.color_palette("RdBu")

# Visualizar paleta
sns.palplot(sns.color_palette("husl", 8))
plt.show()

# Usar paleta personalizada
custom_palette = ["#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4", "#FFEAA7"]
sns.set_palette(custom_palette)
```

---

## 2. Datasets de Exemplo

```python
import seaborn as sns

# Seaborn vem com datasets de exemplo
tips = sns.load_dataset("tips")          # gorjetas em restaurante
iris = sns.load_dataset("iris")          # flores iris
titanic = sns.load_dataset("titanic")    # passageiros do Titanic
flights = sns.load_dataset("flights")    # voos de avião
penguins = sns.load_dataset("penguins")  # pinguins

# Ver dados
print(tips.head())
#    total_bill   tip     sex smoker  day    time  size
# 0       16.99  1.01  Female     No  Sun  Dinner     2
# 1       10.34  1.66    Male     No  Sun  Dinner     3
# ...
```

---

## 3. Gráficos de Distribuição

### 3.1 Histograma (histplot)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# Histograma simples
sns.histplot(data=tips, x="total_bill", ax=axes[0])
axes[0].set_title("Histograma Simples")

# Com curva de densidade (KDE)
sns.histplot(data=tips, x="total_bill", kde=True, ax=axes[1])
axes[1].set_title("Com KDE")

# Separado por categoria
sns.histplot(data=tips, x="total_bill", hue="sex", ax=axes[2])
axes[2].set_title("Por Sexo")

plt.tight_layout()
plt.show()
```

### 3.2 KDE Plot (Densidade)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# KDE simples
sns.kdeplot(data=tips, x="total_bill", ax=axes[0])
axes[0].set_title("Densidade")

# KDE 2D
sns.kdeplot(data=tips, x="total_bill", y="tip", ax=axes[1], fill=True)
axes[1].set_title("Densidade 2D")

plt.tight_layout()
plt.show()
```

### 3.3 Displot (Figura completa)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# displot cria sua própria figura
g = sns.displot(data=tips, x="total_bill", hue="day", kind="kde", fill=True)
g.fig.suptitle("Distribuição por Dia", y=1.02)
plt.show()

# Com facetas
g = sns.displot(data=tips, x="total_bill", col="time", row="sex", kde=True)
plt.show()
```

---

## 4. Gráficos Categóricos

### 4.1 Countplot (Contagem)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Contagem simples
sns.countplot(data=tips, x="day", ax=axes[0])
axes[0].set_title("Contagem por Dia")

# Com hue (subcategorias)
sns.countplot(data=tips, x="day", hue="sex", ax=axes[1])
axes[1].set_title("Contagem por Dia e Sexo")

plt.tight_layout()
plt.show()
```

### 4.2 Barplot (Média)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Barplot mostra média + intervalo de confiança
sns.barplot(data=tips, x="day", y="total_bill", ax=axes[0])
axes[0].set_title("Média de Conta por Dia")

# Com hue
sns.barplot(data=tips, x="day", y="total_bill", hue="sex", ax=axes[1])
axes[1].set_title("Média por Dia e Sexo")

plt.tight_layout()
plt.show()
```

### 4.3 Boxplot

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Boxplot básico
sns.boxplot(data=tips, x="day", y="total_bill", ax=axes[0])
axes[0].set_title("Box Plot por Dia")

# Com hue e ordem personalizada
order = ["Thur", "Fri", "Sat", "Sun"]
sns.boxplot(data=tips, x="day", y="total_bill", hue="time", 
            order=order, ax=axes[1])
axes[1].set_title("Box Plot por Dia e Período")

plt.tight_layout()
plt.show()
```

### 4.4 Violinplot

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Violin plot básico
sns.violinplot(data=tips, x="day", y="total_bill", ax=axes[0])
axes[0].set_title("Violin Plot")

# Split para comparação
sns.violinplot(data=tips, x="day", y="total_bill", hue="sex", 
               split=True, ax=axes[1])
axes[1].set_title("Violin Plot Dividido")

plt.tight_layout()
plt.show()
```

### 4.5 Swarmplot e Stripplot

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Stripplot - pontos aleatoriamente espalhados
sns.stripplot(data=tips, x="day", y="total_bill", ax=axes[0], alpha=0.6)
axes[0].set_title("Strip Plot")

# Swarmplot - pontos organizados sem sobreposição
sns.swarmplot(data=tips, x="day", y="total_bill", hue="sex", ax=axes[1])
axes[1].set_title("Swarm Plot")

plt.tight_layout()
plt.show()
```

### 4.6 Catplot (Figura completa)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# catplot cria sua própria figura
# kind: "strip", "swarm", "box", "violin", "bar", "count", "point"
g = sns.catplot(data=tips, x="day", y="total_bill", 
                hue="sex", col="time",
                kind="box", height=5, aspect=1.2)
g.fig.suptitle("Conta Total por Dia", y=1.02)
plt.show()
```

---

## 5. Gráficos de Relacionamento

### 5.1 Scatterplot (Dispersão)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Scatter básico
sns.scatterplot(data=tips, x="total_bill", y="tip", ax=axes[0])
axes[0].set_title("Conta vs Gorjeta")

# Com hue e size
sns.scatterplot(data=tips, x="total_bill", y="tip", 
                hue="day", size="size", sizes=(20, 200),
                ax=axes[1])
axes[1].set_title("Com Dimensões Extras")

plt.tight_layout()
plt.show()
```

### 5.2 Lineplot (Linha)

```python
import seaborn as sns
import matplotlib.pyplot as plt

flights = sns.load_dataset("flights")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Linha com intervalo de confiança
sns.lineplot(data=flights, x="year", y="passengers", ax=axes[0])
axes[0].set_title("Passageiros por Ano")

# Múltiplas linhas
flights_pivot = flights.pivot(index="year", columns="month", values="passengers")
sns.lineplot(data=flights_pivot[["Jan", "Jul", "Dec"]], ax=axes[1])
axes[1].set_title("Meses Selecionados")

plt.tight_layout()
plt.show()
```

### 5.3 Regplot (Regressão)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# Regressão linear
sns.regplot(data=tips, x="total_bill", y="tip", ax=axes[0])
axes[0].set_title("Regressão Linear")

# Regressão polinomial
sns.regplot(data=tips, x="total_bill", y="tip", order=2, ax=axes[1])
axes[1].set_title("Regressão Polinomial (grau 2)")

plt.tight_layout()
plt.show()
```

### 5.4 Relplot (Figura completa)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# relplot cria sua própria figura
g = sns.relplot(data=tips, x="total_bill", y="tip",
                hue="day", style="time", col="sex",
                kind="scatter", height=5, aspect=1)
g.fig.suptitle("Relação Conta x Gorjeta", y=1.02)
plt.show()
```

---

## 6. Heatmaps e Matrizes

### 6.1 Heatmap Básico

```python
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

# Dados
flights = sns.load_dataset("flights")
flights_pivot = flights.pivot(index="month", columns="year", values="passengers")

fig, ax = plt.subplots(figsize=(12, 8))

sns.heatmap(flights_pivot, 
            annot=True,        # mostrar valores
            fmt="d",           # formato inteiro
            cmap="YlGnBu",     # mapa de cores
            linewidths=0.5,    # linhas entre células
            ax=ax)

ax.set_title("Passageiros por Mês/Ano")
plt.show()
```

### 6.2 Matriz de Correlação

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Calcular correlação
corr = tips[["total_bill", "tip", "size"]].corr()

fig, ax = plt.subplots(figsize=(8, 6))

# Máscara para triângulo superior
mask = np.triu(np.ones_like(corr, dtype=bool))

sns.heatmap(corr, 
            mask=mask,
            annot=True, 
            cmap="coolwarm",
            center=0,
            vmin=-1, vmax=1,
            square=True,
            ax=ax)

ax.set_title("Matriz de Correlação")
plt.show()
```

### 6.3 Clustermap

```python
import seaborn as sns
import matplotlib.pyplot as plt

flights = sns.load_dataset("flights")
flights_pivot = flights.pivot(index="month", columns="year", values="passengers")

# Clustermap com dendrogramas
g = sns.clustermap(flights_pivot, 
                   cmap="viridis",
                   standard_scale=1,  # normalizar
                   figsize=(10, 10))

g.fig.suptitle("Clustermap de Passageiros", y=1.02)
plt.show()
```

---

## 7. Pairplot (Matriz de Dispersão)

```python
import seaborn as sns
import matplotlib.pyplot as plt

iris = sns.load_dataset("iris")

# Pairplot básico
g = sns.pairplot(iris, hue="species")
plt.show()

# Personalizado
g = sns.pairplot(iris, 
                 hue="species",
                 diag_kind="kde",     # diagonal: kde ou hist
                 plot_kws={"alpha": 0.6},
                 corner=True)         # apenas triângulo inferior
plt.show()
```

---

## 8. Jointplot (Gráfico Conjunto)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Scatter + histogramas
g = sns.jointplot(data=tips, x="total_bill", y="tip", kind="scatter")
plt.show()

# Com KDE
g = sns.jointplot(data=tips, x="total_bill", y="tip", kind="kde", fill=True)
plt.show()

# Com regressão
g = sns.jointplot(data=tips, x="total_bill", y="tip", kind="reg")
plt.show()

# Hexbin (para muitos pontos)
g = sns.jointplot(data=tips, x="total_bill", y="tip", kind="hex")
plt.show()
```

---

## 9. FacetGrid (Múltiplos Painéis)

```python
import seaborn as sns
import matplotlib.pyplot as plt

tips = sns.load_dataset("tips")

# Criar grid de facetas
g = sns.FacetGrid(tips, col="time", row="sex", height=4, aspect=1.2)

# Aplicar gráfico a cada faceta
g.map(sns.scatterplot, "total_bill", "tip")

# Adicionar títulos
g.fig.suptitle("Gorjetas por Período e Sexo", y=1.02)

plt.show()

# Exemplo com histograma
g = sns.FacetGrid(tips, col="day", col_wrap=2, height=4)
g.map(sns.histplot, "total_bill", kde=True)
g.fig.suptitle("Distribuição por Dia", y=1.02)
plt.show()
```

---

## 10. Exemplo Completo: Análise de Dados

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd

# Configurar estilo
sns.set_theme(style="whitegrid", palette="Set2", font_scale=1.1)

# Carregar dados
tips = sns.load_dataset("tips")

# Criar figura com múltiplos gráficos
fig, axes = plt.subplots(2, 3, figsize=(16, 10))
fig.suptitle("Análise Completa de Gorjetas em Restaurante", fontsize=16, fontweight="bold")

# 1. Distribuição das contas
sns.histplot(data=tips, x="total_bill", kde=True, ax=axes[0, 0], color="steelblue")
axes[0, 0].set_title("Distribuição das Contas")

# 2. Contagem por dia
sns.countplot(data=tips, x="day", hue="time", ax=axes[0, 1])
axes[0, 1].set_title("Frequência por Dia")

# 3. Boxplot de gorjetas por dia
sns.boxplot(data=tips, x="day", y="tip", ax=axes[0, 2])
axes[0, 2].set_title("Gorjetas por Dia")

# 4. Scatter com regressão
sns.regplot(data=tips, x="total_bill", y="tip", ax=axes[1, 0])
axes[1, 0].set_title("Correlação Conta x Gorjeta")

# 5. Violin plot por sexo
sns.violinplot(data=tips, x="sex", y="tip", hue="smoker", split=True, ax=axes[1, 1])
axes[1, 1].set_title("Gorjeta por Sexo e Fumante")

# 6. Média de gorjeta por tamanho da mesa
sns.barplot(data=tips, x="size", y="tip", ax=axes[1, 2])
axes[1, 2].set_title("Gorjeta Média por Tamanho da Mesa")

plt.tight_layout()
plt.subplots_adjust(top=0.92)
plt.show()

# Pairplot separado
g = sns.pairplot(tips, hue="time", diag_kind="kde", 
                 vars=["total_bill", "tip", "size"])
g.fig.suptitle("Matriz de Dispersão", y=1.02)
plt.show()
```

---

## 11. Referência Rápida

### Gráficos de Distribuição

| Gráfico | Código |
|---------|--------|
| Histograma | `sns.histplot(data, x="col")` |
| KDE | `sns.kdeplot(data, x="col")` |
| Distribuição | `sns.displot(data, x="col")` |

### Gráficos Categóricos

| Gráfico | Código |
|---------|--------|
| Contagem | `sns.countplot(data, x="col")` |
| Barras (média) | `sns.barplot(data, x="cat", y="num")` |
| Boxplot | `sns.boxplot(data, x="cat", y="num")` |
| Violin | `sns.violinplot(data, x="cat", y="num")` |
| Swarm | `sns.swarmplot(data, x="cat", y="num")` |

### Gráficos de Relacionamento

| Gráfico | Código |
|---------|--------|
| Dispersão | `sns.scatterplot(data, x="x", y="y")` |
| Linha | `sns.lineplot(data, x="x", y="y")` |
| Regressão | `sns.regplot(data, x="x", y="y")` |

### Matrizes

| Gráfico | Código |
|---------|--------|
| Heatmap | `sns.heatmap(matrix)` |
| Clustermap | `sns.clustermap(matrix)` |
| Pairplot | `sns.pairplot(data, hue="cat")` |
| Jointplot | `sns.jointplot(data, x="x", y="y")` |

---

## Referências

- [Documentação Oficial](https://seaborn.pydata.org/)
- [Galeria de Exemplos](https://seaborn.pydata.org/examples/index.html)
- [Tutorial](https://seaborn.pydata.org/tutorial.html)

---

[← Matplotlib](Matplotlib.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Plotly →](Plotly.md)

