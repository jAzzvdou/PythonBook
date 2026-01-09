# ⚡ Polars

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Polars?

**Polars** é uma biblioteca de DataFrames extremamente rápida, escrita em Rust e com bindings para Python. É uma alternativa moderna ao Pandas, especialmente eficiente para grandes volumes de dados.

### Por que usar Polars?

- **Performance**: 10-100x mais rápido que Pandas em muitas operações
- **Memória**: Uso eficiente de memória com processamento lazy
- **Paralelismo**: Utiliza múltiplos núcleos automaticamente
- **API moderna**: Sintaxe expressiva e encadeamento de métodos
- **Sem índice**: Não usa índice como Pandas, simplificando a API

### Instalação

```bash
pip install polars
```

### Importação Padrão

```python
import polars as pl
```

---

## 1. Estruturas de Dados

### 1.1 Series

```python
import polars as pl

# Criar Series
numbers: pl.Series = pl.Series("values", [1, 2, 3, 4, 5])
print(numbers)
# shape: (5,)
# Series: 'values' [i64]
# [
#     1
#     2
#     3
#     4
#     5
# ]

# Series com tipo específico
floats: pl.Series = pl.Series("prices", [10.5, 20.3, 30.1], dtype=pl.Float64)

# Operações básicas
print(numbers.sum())       # 15
print(numbers.mean())      # 3.0
print(numbers.max())       # 5
print(numbers.min())       # 1
```

### 1.2 DataFrame

```python
import polars as pl

# Criar DataFrame a partir de dicionário
df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "salary": [5000.0, 6000.0, 7000.0]
})
print(df)
# shape: (3, 3)
# ┌───────┬─────┬────────┐
# │ name  ┆ age ┆ salary │
# │ ---   ┆ --- ┆ ---    │
# │ str   ┆ i64 ┆ f64    │
# ╞═══════╪═════╪════════╡
# │ Ana   ┆ 25  ┆ 5000.0 │
# │ Bob   ┆ 30  ┆ 6000.0 │
# │ Carol ┆ 35  ┆ 7000.0 │
# └───────┴─────┴────────┘

# Informações básicas
print(df.shape)      # (3, 3)
print(df.columns)    # ['name', 'age', 'salary']
print(df.dtypes)     # [String, Int64, Float64]
print(df.schema)     # {'name': String, 'age': Int64, 'salary': Float64}
print(df.describe()) # estatísticas
```

---

## 2. Leitura e Escrita de Dados

### 2.1 CSV

```python
import polars as pl

# Ler CSV
df: pl.DataFrame = pl.read_csv("data.csv")

# Parâmetros úteis
df = pl.read_csv(
    "data.csv",
    separator=";",              # separador
    has_header=True,            # tem cabeçalho?
    columns=["name", "age"],    # colunas específicas
    n_rows=100,                 # primeiras N linhas
    skip_rows=5,                # pular linhas iniciais
    null_values=["N/A", ""],    # valores nulos
    infer_schema_length=1000,   # linhas para inferir tipos
    encoding="utf8"             # codificação
)

# Ler com schema específico
df = pl.read_csv(
    "data.csv",
    schema={"name": pl.Utf8, "age": pl.Int32, "salary": pl.Float64}
)

# Salvar CSV
df.write_csv("output.csv")
```

### 2.2 Excel

```python
import polars as pl

# Requer: pip install xlsx2csv ou openpyxl
df: pl.DataFrame = pl.read_excel("data.xlsx")

# Ler aba específica
df = pl.read_excel("data.xlsx", sheet_name="Sheet2")

# Salvar Excel (requer xlsxwriter)
# pip install xlsxwriter
df.write_excel("output.xlsx")
```

### 2.3 Parquet (Recomendado para Big Data)

```python
import polars as pl

# Ler Parquet (muito mais rápido que CSV)
df: pl.DataFrame = pl.read_parquet("data.parquet")

# Salvar Parquet
df.write_parquet("output.parquet")

# Ler apenas colunas específicas (muito eficiente)
df = pl.read_parquet("data.parquet", columns=["name", "age"])
```

### 2.4 JSON

```python
import polars as pl

# Ler JSON
df: pl.DataFrame = pl.read_json("data.json")

# Ler JSON Lines (um objeto por linha)
df = pl.read_ndjson("data.jsonl")

# Salvar JSON
df.write_json("output.json")
df.write_ndjson("output.jsonl")  # JSON Lines
```

---

## 3. Seleção e Filtragem

### 3.1 Seleção de Colunas

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "salary": [5000, 6000, 7000],
    "department": ["IT", "HR", "IT"]
})

# Uma coluna (retorna Series)
names: pl.Series = df["name"]

# Múltiplas colunas com select
subset: pl.DataFrame = df.select(["name", "age"])
subset = df.select("name", "age")  # também funciona

# Seleção com expressões
subset = df.select(
    pl.col("name"),
    pl.col("salary") * 1.1  # com transformação
)

# Selecionar por padrão
numeric: pl.DataFrame = df.select(pl.col(pl.NUMERIC_DTYPES))
strings: pl.DataFrame = df.select(pl.col(pl.Utf8))

# Excluir colunas
without_salary: pl.DataFrame = df.select(pl.all().exclude("salary"))
```

### 3.2 Seleção de Linhas

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol", "David"],
    "age": [25, 30, 35, 28]
})

# Por índice
first_row: pl.DataFrame = df.head(1)
last_row: pl.DataFrame = df.tail(1)
rows_2_to_4: pl.DataFrame = df.slice(1, 3)  # offset, length

# Amostra aleatória
sample: pl.DataFrame = df.sample(n=2)
sample = df.sample(fraction=0.5)
```

### 3.3 Filtragem Condicional

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol", "David"],
    "age": [25, 30, 35, 28],
    "department": ["IT", "HR", "IT", "HR"]
})

# Filtro simples
adults: pl.DataFrame = df.filter(pl.col("age") >= 30)

# Múltiplas condições
it_seniors: pl.DataFrame = df.filter(
    (pl.col("department") == "IT") & (pl.col("age") >= 30)
)

# OR condicional
it_or_senior: pl.DataFrame = df.filter(
    (pl.col("department") == "IT") | (pl.col("age") >= 30)
)

# is_in - verificar se está em lista
selected: pl.DataFrame = df.filter(pl.col("name").is_in(["Ana", "Bob"]))

# between - intervalo
age_range: pl.DataFrame = df.filter(pl.col("age").is_between(25, 30))

# Strings
df.filter(pl.col("name").str.contains("a"))
df.filter(pl.col("name").str.starts_with("A"))
df.filter(pl.col("name").str.ends_with("l"))

# Nulos
df.filter(pl.col("name").is_null())
df.filter(pl.col("name").is_not_null())
```

---

## 4. Manipulação de Dados

### 4.1 Adicionar e Modificar Colunas

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob"],
    "salary": [5000, 6000]
})

# Adicionar coluna com with_columns
df = df.with_columns(
    bonus=pl.col("salary") * 0.1,
    department=pl.lit("IT")  # valor literal
)

# Múltiplas colunas de uma vez
df = df.with_columns(
    pl.col("salary").alias("base_salary"),
    (pl.col("salary") * 1.2).alias("total"),
    pl.col("name").str.to_uppercase().alias("name_upper")
)

# Renomear colunas
df = df.rename({"name": "employee_name"})

# Remover colunas
df = df.drop("bonus")
df = df.drop(["bonus", "department"])
```

### 4.2 Adicionar e Remover Linhas

```python
import polars as pl

df1: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob"],
    "age": [25, 30]
})

df2: pl.DataFrame = pl.DataFrame({
    "name": ["Carol"],
    "age": [35]
})

# Concatenar DataFrames (adicionar linhas)
combined: pl.DataFrame = pl.concat([df1, df2])

# Remover duplicatas
df_unique: pl.DataFrame = df.unique()
df_unique = df.unique(subset=["name"])  # baseado em coluna específica

# Ordenar e manter primeiros/últimos
df_first: pl.DataFrame = df.unique(subset=["name"], keep="first")
df_last: pl.DataFrame = df.unique(subset=["name"], keep="last")
```

### 4.3 Ordenação

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [35, 25, 30],
    "salary": [7000, 5000, 6000]
})

# Ordenar por uma coluna
df_sorted: pl.DataFrame = df.sort("age")

# Ordenar decrescente
df_sorted = df.sort("age", descending=True)

# Ordenar por múltiplas colunas
df_sorted = df.sort(["age", "salary"], descending=[True, False])

# Top N
top_3: pl.DataFrame = df.sort("salary", descending=True).head(3)
```

### 4.4 Valores Nulos

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", None],
    "age": [25, None, 35],
    "salary": [5000, 6000, None]
})

# Verificar nulos
print(df.null_count())  # contagem por coluna

# Remover linhas com nulos
df_clean: pl.DataFrame = df.drop_nulls()
df_clean = df.drop_nulls(subset=["name"])  # apenas se name for nulo

# Preencher nulos
df_filled: pl.DataFrame = df.with_columns(
    pl.col("age").fill_null(0),
    pl.col("salary").fill_null(pl.col("salary").mean())
)

# Preencher com valor anterior/posterior
df_filled = df.with_columns(
    pl.col("age").fill_null(strategy="forward"),  # valor anterior
    pl.col("salary").fill_null(strategy="backward")  # valor posterior
)
```

---

## 5. Expressões (O Poder do Polars)

A grande vantagem do Polars está nas **expressões** - uma forma poderosa e encadeável de manipular dados.

### 5.1 Expressões Básicas

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "salary": [5000, 6000, 7000]
})

# Expressões em select
result: pl.DataFrame = df.select(
    pl.col("name"),                          # coluna simples
    pl.col("age") + 1,                       # operação matemática
    pl.col("salary").mean().alias("avg"),    # agregação
    pl.lit(100).alias("constant")            # valor literal
)

# Expressões em with_columns
result = df.with_columns(
    (pl.col("salary") / pl.col("age")).alias("salary_per_year"),
    pl.when(pl.col("age") > 30)
      .then(pl.lit("Senior"))
      .otherwise(pl.lit("Junior"))
      .alias("level")
)
```

### 5.2 Expressões Condicionais

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "score": [85, 92, 78]
})

# when-then-otherwise (similar a CASE WHEN do SQL)
result: pl.DataFrame = df.with_columns(
    pl.when(pl.col("score") >= 90)
      .then(pl.lit("A"))
      .when(pl.col("score") >= 80)
      .then(pl.lit("B"))
      .when(pl.col("score") >= 70)
      .then(pl.lit("C"))
      .otherwise(pl.lit("F"))
      .alias("grade")
)

# Condição com múltiplas colunas
result = df.with_columns(
    pl.when((pl.col("age") > 30) & (pl.col("score") > 80))
      .then(pl.lit("Experienced High Performer"))
      .otherwise(pl.lit("Other"))
      .alias("category")
)
```

### 5.3 Expressões de String

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["  Ana Silva  ", "bob jones", "CAROL SMITH"],
    "email": ["ana@email.com", "bob@company.org", "carol@test.net"]
})

result: pl.DataFrame = df.with_columns(
    # Limpeza e formatação
    pl.col("name").str.strip_chars().alias("name_clean"),
    pl.col("name").str.to_lowercase().alias("name_lower"),
    pl.col("name").str.to_uppercase().alias("name_upper"),
    pl.col("name").str.to_titlecase().alias("name_title"),
    
    # Extração
    pl.col("email").str.split("@").list.get(0).alias("username"),
    pl.col("email").str.extract(r"@(.+)\.").alias("domain"),
    
    # Verificação
    pl.col("email").str.contains("@").alias("has_at"),
    pl.col("email").str.ends_with(".com").alias("is_com"),
    
    # Substituição
    pl.col("name").str.replace_all(" ", "_").alias("name_underscore")
)
```

### 5.4 Expressões de Data/Hora

```python
import polars as pl
from datetime import datetime

df: pl.DataFrame = pl.DataFrame({
    "date": [
        datetime(2024, 1, 15),
        datetime(2024, 6, 20),
        datetime(2024, 12, 25)
    ],
    "value": [100, 200, 300]
})

result: pl.DataFrame = df.with_columns(
    # Extrair componentes
    pl.col("date").dt.year().alias("year"),
    pl.col("date").dt.month().alias("month"),
    pl.col("date").dt.day().alias("day"),
    pl.col("date").dt.weekday().alias("weekday"),
    pl.col("date").dt.quarter().alias("quarter"),
    
    # Manipulação
    pl.col("date").dt.offset_by("1mo").alias("next_month"),
    pl.col("date").dt.truncate("1mo").alias("month_start")
)

# Criar range de datas
dates: pl.DataFrame = pl.DataFrame({
    "date": pl.date_range(
        datetime(2024, 1, 1),
        datetime(2024, 12, 31),
        interval="1mo",
        eager=True
    )
})
```

---

## 6. Agregação e Agrupamento

### 6.1 Estatísticas Básicas

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "name": ["Ana", "Bob", "Carol", "David"],
    "age": [25, 30, 35, 28],
    "salary": [5000, 6000, 7000, 5500]
})

# Estatísticas de coluna
print(df["salary"].sum())       # 23500
print(df["salary"].mean())      # 5875.0
print(df["salary"].median())    # 5750.0
print(df["salary"].std())       # desvio padrão
print(df["salary"].min())       # 5000
print(df["salary"].max())       # 7000

# Múltiplas estatísticas
stats: pl.DataFrame = df.select(
    pl.col("salary").sum().alias("total"),
    pl.col("salary").mean().alias("avg"),
    pl.col("salary").min().alias("min"),
    pl.col("salary").max().alias("max")
)

# Descrição completa
print(df.describe())
```

### 6.2 GroupBy

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "department": ["IT", "HR", "IT", "HR", "IT"],
    "name": ["Ana", "Bob", "Carol", "David", "Eve"],
    "salary": [5000, 4000, 6000, 4500, 5500]
})

# Agrupar e agregar
by_dept: pl.DataFrame = df.group_by("department").agg(
    pl.col("salary").mean().alias("avg_salary"),
    pl.col("salary").sum().alias("total_salary"),
    pl.col("name").count().alias("employee_count")
)

# Múltiplas agregações na mesma coluna
summary: pl.DataFrame = df.group_by("department").agg(
    pl.col("salary").min().alias("min"),
    pl.col("salary").max().alias("max"),
    pl.col("salary").mean().alias("avg"),
    pl.col("salary").std().alias("std")
)

# Agregação com expressões complexas
summary = df.group_by("department").agg(
    (pl.col("salary").max() - pl.col("salary").min()).alias("salary_range"),
    (pl.col("salary") > 5000).sum().alias("high_earners")
)

# Ordenar resultado
summary = df.group_by("department").agg(
    pl.col("salary").mean().alias("avg_salary")
).sort("avg_salary", descending=True)
```

### 6.3 Window Functions

```python
import polars as pl

df: pl.DataFrame = pl.DataFrame({
    "department": ["IT", "IT", "HR", "HR", "IT"],
    "name": ["Ana", "Bob", "Carol", "David", "Eve"],
    "salary": [5000, 6000, 4000, 4500, 5500]
})

# Adicionar estatísticas do grupo a cada linha
result: pl.DataFrame = df.with_columns(
    pl.col("salary").mean().over("department").alias("dept_avg"),
    pl.col("salary").rank().over("department").alias("dept_rank"),
    pl.col("salary").sum().over("department").alias("dept_total")
)

# Diferença da média do grupo
result = df.with_columns(
    (pl.col("salary") - pl.col("salary").mean().over("department"))
    .alias("diff_from_dept_avg")
)

# Ranking dentro do grupo
result = df.with_columns(
    pl.col("salary")
      .rank(descending=True)
      .over("department")
      .alias("salary_rank_in_dept")
)
```

---

## 7. Lazy Evaluation (Processamento Preguiçoso)

Uma das grandes vantagens do Polars é o modo **lazy**, que otimiza a execução automaticamente.

### 7.1 Criando LazyFrame

```python
import polars as pl

# A partir de DataFrame
df: pl.DataFrame = pl.DataFrame({"a": [1, 2, 3], "b": [4, 5, 6]})
lazy: pl.LazyFrame = df.lazy()

# Ler arquivo diretamente como lazy
lazy = pl.scan_csv("large_file.csv")
lazy = pl.scan_parquet("large_file.parquet")

# Encadear operações (não executa ainda!)
result: pl.LazyFrame = (
    lazy
    .filter(pl.col("a") > 1)
    .with_columns(pl.col("b") * 2)
    .group_by("a").agg(pl.col("b").sum())
)

# Executar (collect)
final: pl.DataFrame = result.collect()

# Ver plano de execução
print(result.explain())
```

### 7.2 Benefícios do Lazy

```python
import polars as pl

# Processamento de arquivo grande (1GB+)
# Polars otimiza para ler apenas as colunas necessárias!
result: pl.DataFrame = (
    pl.scan_csv("huge_file.csv")
    .filter(pl.col("status") == "active")
    .select(["id", "name", "value"])
    .group_by("name")
    .agg(pl.col("value").sum())
    .sort("value", descending=True)
    .head(10)
    .collect()
)

# O Polars automaticamente:
# 1. Lê apenas as colunas necessárias
# 2. Aplica filtros o mais cedo possível
# 3. Paraleliza operações
# 4. Otimiza a ordem das operações
```

---

## 8. Combinação de DataFrames

### 8.1 Concat

```python
import polars as pl

df1: pl.DataFrame = pl.DataFrame({"a": [1, 2], "b": [3, 4]})
df2: pl.DataFrame = pl.DataFrame({"a": [5, 6], "b": [7, 8]})

# Concatenar verticalmente
combined: pl.DataFrame = pl.concat([df1, df2])

# Concatenar horizontalmente
combined = pl.concat([df1, df2], how="horizontal")

# Concatenar diagonalmente (preenche com null)
combined = pl.concat([df1, df2], how="diagonal")
```

### 8.2 Join

```python
import polars as pl

employees: pl.DataFrame = pl.DataFrame({
    "emp_id": [1, 2, 3],
    "name": ["Ana", "Bob", "Carol"],
    "dept_id": [10, 20, 10]
})

departments: pl.DataFrame = pl.DataFrame({
    "dept_id": [10, 20, 30],
    "dept_name": ["IT", "HR", "Finance"]
})

# INNER JOIN
result: pl.DataFrame = employees.join(departments, on="dept_id")

# LEFT JOIN
result = employees.join(departments, on="dept_id", how="left")

# RIGHT JOIN
result = employees.join(departments, on="dept_id", how="right")

# OUTER JOIN
result = employees.join(departments, on="dept_id", how="outer")

# Join com colunas diferentes
result = employees.join(
    departments,
    left_on="dept_id",
    right_on="dept_id"
)

# Join com sufixo para colunas duplicadas
result = employees.join(departments, on="dept_id", suffix="_right")
```

---

## 9. Comparação Polars vs Pandas

```python
# ============ PANDAS ============
import pandas as pd

df_pandas = pd.DataFrame({
    "name": ["Ana", "Bob"],
    "age": [25, 30]
})

# Filtrar
df_pandas[df_pandas["age"] > 25]

# Adicionar coluna
df_pandas["age_plus_10"] = df_pandas["age"] + 10

# GroupBy
df_pandas.groupby("name")["age"].mean()


# ============ POLARS ============
import polars as pl

df_polars = pl.DataFrame({
    "name": ["Ana", "Bob"],
    "age": [25, 30]
})

# Filtrar
df_polars.filter(pl.col("age") > 25)

# Adicionar coluna
df_polars.with_columns(
    (pl.col("age") + 10).alias("age_plus_10")
)

# GroupBy
df_polars.group_by("name").agg(pl.col("age").mean())
```

### Quando usar cada um?

| Situação | Recomendação |
|----------|--------------|
| Arquivos pequenos (< 100MB) | Pandas ou Polars |
| Arquivos grandes (> 1GB) | **Polars** |
| Precisa de todas as libs do ecossistema | Pandas |
| Performance é crítica | **Polars** |
| Precisa de processamento lazy | **Polars** |
| Código legado em Pandas | Pandas |

---

## 10. Exemplo Prático Completo

```python
import polars as pl
from datetime import datetime

# Criar dados de vendas
sales: pl.DataFrame = pl.DataFrame({
    "date": pl.date_range(
        datetime(2024, 1, 1),
        datetime(2024, 12, 31),
        interval="1d",
        eager=True
    )[:100],
    "product": ["A", "B", "C"] * 33 + ["A"],
    "quantity": [10, 15, 8, 20, 12] * 20,
    "unit_price": [100.0, 150.0, 200.0] * 33 + [100.0]
})

# Análise completa usando encadeamento
analysis: pl.DataFrame = (
    sales
    # Adicionar colunas calculadas
    .with_columns(
        (pl.col("quantity") * pl.col("unit_price")).alias("revenue"),
        pl.col("date").dt.month().alias("month"),
        pl.col("date").dt.weekday().alias("weekday")
    )
    # Filtrar apenas dias úteis (0-4 = seg-sex)
    .filter(pl.col("weekday") < 5)
    # Agrupar por produto e mês
    .group_by(["product", "month"])
    .agg(
        pl.col("revenue").sum().alias("total_revenue"),
        pl.col("quantity").sum().alias("total_quantity"),
        pl.col("revenue").mean().alias("avg_revenue")
    )
    # Ordenar
    .sort(["month", "total_revenue"], descending=[False, True])
)

print(analysis)

# Resumo por produto
product_summary: pl.DataFrame = (
    sales
    .with_columns(
        (pl.col("quantity") * pl.col("unit_price")).alias("revenue")
    )
    .group_by("product")
    .agg(
        pl.col("revenue").sum().alias("total"),
        pl.col("revenue").mean().alias("avg"),
        pl.col("quantity").sum().alias("units_sold")
    )
    .with_columns(
        (pl.col("total") / pl.col("total").sum() * 100)
        .round(2)
        .alias("market_share_%")
    )
    .sort("total", descending=True)
)

print(product_summary)
```

---

## 11. Referência Rápida

| Operação | Polars |
|----------|--------|
| Ler CSV | `pl.read_csv("file.csv")` |
| Ler Parquet | `pl.read_parquet("file.parquet")` |
| Ler lazy | `pl.scan_csv("file.csv")` |
| Ver primeiras linhas | `df.head()` |
| Filtrar | `df.filter(pl.col("x") > 10)` |
| Selecionar colunas | `df.select(["col1", "col2"])` |
| Adicionar colunas | `df.with_columns(...)` |
| Agrupar | `df.group_by("x").agg(...)` |
| Ordenar | `df.sort("x")` |
| Join | `df1.join(df2, on="key")` |
| Executar lazy | `lazy_df.collect()` |

---

## Referências

- [Documentação Oficial](https://pola.rs/)
- [User Guide](https://pola-rs.github.io/polars/user-guide/)
- [API Reference](https://pola-rs.github.io/polars/py-polars/html/reference/)

---

[← NumPy](NumPy.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Matplotlib →](Matplotlib.md)

