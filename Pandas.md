# 🐼 Pandas

[← Voltar ao Índice](PythonBook.md)

---

## O que é o Pandas?

**Pandas** é a biblioteca mais popular para manipulação e análise de dados em Python. Ela oferece estruturas de dados flexíveis e ferramentas poderosas para trabalhar com dados tabulares (como planilhas Excel ou tabelas SQL).

### Instalação

```bash
pip install pandas
```

### Importação Padrão

```python
import pandas as pd
```

---

## 1. Estruturas de Dados

### 1.1 Series

Uma **Series** é uma estrutura unidimensional (como uma coluna de uma planilha).

```python
import pandas as pd

# Criar Series a partir de lista
numbers: pd.Series = pd.Series([10, 20, 30, 40, 50])
print(numbers)
# 0    10
# 1    20
# 2    30
# 3    40
# 4    50
# dtype: int64

# Series com índice personalizado
sales: pd.Series = pd.Series(
    [100, 150, 200],
    index=["Jan", "Feb", "Mar"],
    name="Sales"
)
print(sales)
# Jan    100
# Feb    150
# Mar    200
# Name: Sales, dtype: int64

# Acessando valores
print(sales["Jan"])     # 100
print(sales[0])         # 100
print(sales["Jan":"Feb"])  # Jan e Feb

# Operações
print(sales.sum())      # 450
print(sales.mean())     # 150.0
print(sales.max())      # 200
print(sales.min())      # 100
```

### 1.2 DataFrame

Um **DataFrame** é uma estrutura bidimensional (como uma planilha completa).

```python
import pandas as pd

# Criar DataFrame a partir de dicionário
data: dict = {
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "city": ["SP", "RJ", "MG"]
}
df: pd.DataFrame = pd.DataFrame(data)
print(df)
#     name  age city
# 0    Ana   25   SP
# 1    Bob   30   RJ
# 2  Carol   35   MG

# Criar a partir de lista de dicionários
records: list[dict] = [
    {"name": "Ana", "age": 25},
    {"name": "Bob", "age": 30},
    {"name": "Carol", "age": 35}
]
df: pd.DataFrame = pd.DataFrame(records)

# Informações básicas
print(df.shape)      # (3, 3) - linhas x colunas
print(df.columns)    # Index(['name', 'age', 'city'], dtype='object')
print(df.dtypes)     # tipos de cada coluna
print(df.info())     # resumo completo
print(df.describe()) # estatísticas numéricas
```

---

## 2. Leitura e Escrita de Dados

### 2.1 CSV

```python
# Ler CSV
df: pd.DataFrame = pd.read_csv("data.csv")

# Parâmetros úteis
df = pd.read_csv(
    "data.csv",
    sep=";",                    # separador
    encoding="utf-8",           # codificação
    header=0,                   # linha do cabeçalho
    index_col="id",             # coluna como índice
    usecols=["name", "age"],    # colunas específicas
    nrows=100,                  # primeiras N linhas
    skiprows=5,                 # pular linhas iniciais
    na_values=["N/A", "null"]   # valores para NaN
)

# Salvar CSV
df.to_csv("output.csv", index=False)
```

### 2.2 Excel

```python
# Ler Excel (requer openpyxl)
# pip install openpyxl

df: pd.DataFrame = pd.read_excel("data.xlsx")

# Ler aba específica
df = pd.read_excel("data.xlsx", sheet_name="Sheet2")

# Ler múltiplas abas
sheets: dict = pd.read_excel("data.xlsx", sheet_name=None)
# sheets é um dict com {nome_aba: DataFrame}

# Salvar Excel
df.to_excel("output.xlsx", index=False, sheet_name="Data")

# Salvar múltiplas abas
with pd.ExcelWriter("output.xlsx") as writer:
    df1.to_excel(writer, sheet_name="Sheet1", index=False)
    df2.to_excel(writer, sheet_name="Sheet2", index=False)
```

### 2.3 JSON

```python
# Ler JSON
df: pd.DataFrame = pd.read_json("data.json")

# Ler JSON com orientação específica
df = pd.read_json("data.json", orient="records")

# Salvar JSON
df.to_json("output.json", orient="records", indent=2)
```

### 2.4 SQL

```python
import pandas as pd
from sqlalchemy import create_engine

# Criar conexão
engine = create_engine("sqlite:///database.db")

# Ler de SQL
df: pd.DataFrame = pd.read_sql("SELECT * FROM users", engine)

# Ler tabela inteira
df = pd.read_sql_table("users", engine)

# Salvar no banco
df.to_sql("users", engine, if_exists="replace", index=False)
# if_exists: "fail", "replace", "append"
```

---

## 3. Seleção e Filtragem

### 3.1 Seleção de Colunas

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [25, 30, 35],
    "salary": [5000, 6000, 7000]
})

# Uma coluna (retorna Series)
names: pd.Series = df["name"]

# Múltiplas colunas (retorna DataFrame)
subset: pd.DataFrame = df[["name", "age"]]

# Usando .loc (por rótulo)
df.loc[:, "name"]              # coluna name
df.loc[:, ["name", "age"]]     # colunas name e age

# Usando .iloc (por posição)
df.iloc[:, 0]       # primeira coluna
df.iloc[:, 0:2]     # colunas 0 e 1
```

### 3.2 Seleção de Linhas

```python
# Por índice com .loc (rótulo)
df.loc[0]           # primeira linha
df.loc[0:2]         # linhas 0 a 2 (inclusive!)

# Por posição com .iloc
df.iloc[0]          # primeira linha
df.iloc[0:2]        # linhas 0 e 1 (exclusive!)
df.iloc[-1]         # última linha

# Seleção combinada (linha, coluna)
df.loc[0, "name"]           # "Ana"
df.iloc[0, 0]               # "Ana"
df.loc[0:1, ["name", "age"]]  # subset
```

### 3.3 Filtragem Condicional

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob", "Carol", "David"],
    "age": [25, 30, 35, 28],
    "department": ["IT", "HR", "IT", "HR"]
})

# Filtro simples
adults: pd.DataFrame = df[df["age"] >= 30]

# Múltiplas condições (use & para AND, | para OR)
it_seniors: pd.DataFrame = df[(df["department"] == "IT") & (df["age"] >= 30)]

# Negação
not_hr: pd.DataFrame = df[~(df["department"] == "HR")]

# isin - verificar se está em lista
selected: pd.DataFrame = df[df["name"].isin(["Ana", "Bob"])]

# between - intervalo
age_range: pd.DataFrame = df[df["age"].between(25, 30)]

# Strings - contains, startswith, endswith
df[df["name"].str.contains("a", case=False)]
df[df["name"].str.startswith("A")]

# query - sintaxe SQL-like
df.query("age >= 30 and department == 'IT'")
```

---

## 4. Manipulação de Dados

### 4.1 Adicionar e Remover Colunas

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob"],
    "salary": [5000, 6000]
})

# Adicionar coluna
df["bonus"] = df["salary"] * 0.1
df["department"] = "IT"  # valor único para todas as linhas

# Adicionar com assign (retorna novo DataFrame)
df = df.assign(
    total=df["salary"] + df["bonus"],
    tax=lambda x: x["salary"] * 0.2
)

# Remover colunas
df = df.drop(columns=["bonus"])
df = df.drop(["tax", "total"], axis=1)

# Renomear colunas
df = df.rename(columns={"name": "employee_name"})
```

### 4.2 Adicionar e Remover Linhas

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob"],
    "age": [25, 30]
})

# Adicionar linha
new_row: dict = {"name": "Carol", "age": 35}
df = pd.concat([df, pd.DataFrame([new_row])], ignore_index=True)

# Remover linhas por índice
df = df.drop(index=[0])

# Remover linhas por condição
df = df[df["age"] >= 25]

# Remover duplicatas
df = df.drop_duplicates()
df = df.drop_duplicates(subset=["name"])  # baseado em coluna específica
```

### 4.3 Ordenação

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob", "Carol"],
    "age": [35, 25, 30],
    "salary": [7000, 5000, 6000]
})

# Ordenar por uma coluna
df_sorted: pd.DataFrame = df.sort_values("age")

# Ordenar decrescente
df_sorted = df.sort_values("age", ascending=False)

# Ordenar por múltiplas colunas
df_sorted = df.sort_values(["age", "salary"], ascending=[True, False])

# Ordenar por índice
df_sorted = df.sort_index()

# Resetar índice após ordenação
df_sorted = df.sort_values("age").reset_index(drop=True)
```

### 4.4 Valores Nulos (NaN)

```python
import pandas as pd
import numpy as np

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob", None],
    "age": [25, np.nan, 35],
    "salary": [5000, 6000, None]
})

# Verificar nulos
df.isnull()           # DataFrame de booleans
df.isnull().sum()     # contagem por coluna
df.isnull().any()     # True/False por coluna

# Remover linhas com nulos
df_clean: pd.DataFrame = df.dropna()

# Remover apenas se todas as colunas forem nulas
df_clean = df.dropna(how="all")

# Remover se coluna específica for nula
df_clean = df.dropna(subset=["name"])

# Preencher nulos
df_filled: pd.DataFrame = df.fillna(0)
df_filled = df.fillna({"age": df["age"].mean(), "salary": 0})

# Preencher com valor anterior/posterior
df_filled = df.fillna(method="ffill")  # forward fill
df_filled = df.fillna(method="bfill")  # backward fill
```

---

## 5. Agregação e Agrupamento

### 5.1 Estatísticas Básicas

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["Ana", "Bob", "Carol", "David"],
    "age": [25, 30, 35, 28],
    "salary": [5000, 6000, 7000, 5500]
})

# Estatísticas de coluna
df["salary"].sum()      # 23500
df["salary"].mean()     # 5875.0
df["salary"].median()   # 5750.0
df["salary"].std()      # desvio padrão
df["salary"].min()      # 5000
df["salary"].max()      # 7000
df["salary"].count()    # 4 (não conta NaN)

# Múltiplas estatísticas
df["salary"].agg(["sum", "mean", "min", "max"])

# Estatísticas de todas as colunas numéricas
df.describe()
```

### 5.2 GroupBy

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "department": ["IT", "HR", "IT", "HR", "IT"],
    "name": ["Ana", "Bob", "Carol", "David", "Eve"],
    "salary": [5000, 4000, 6000, 4500, 5500]
})

# Agrupar e agregar
by_dept: pd.DataFrame = df.groupby("department")["salary"].mean()
# department
# HR    4250.0
# IT    5500.0

# Múltiplas agregações
summary: pd.DataFrame = df.groupby("department")["salary"].agg([
    "count", "mean", "min", "max"
])

# Múltiplas colunas
summary = df.groupby("department").agg({
    "salary": ["mean", "sum"],
    "name": "count"
})

# Agregações personalizadas
summary = df.groupby("department").agg(
    total_salary=("salary", "sum"),
    avg_salary=("salary", "mean"),
    employee_count=("name", "count")
)

# Iterar sobre grupos
for dept, group in df.groupby("department"):
    print(f"Department: {dept}")
    print(group)
```

### 5.3 Pivot Tables

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "date": ["2024-01", "2024-01", "2024-02", "2024-02"],
    "product": ["A", "B", "A", "B"],
    "sales": [100, 150, 120, 180]
})

# Pivot table básica
pivot: pd.DataFrame = df.pivot_table(
    values="sales",
    index="date",
    columns="product",
    aggfunc="sum"
)
#          A    B
# 2024-01  100  150
# 2024-02  120  180

# Com totais
pivot = df.pivot_table(
    values="sales",
    index="date",
    columns="product",
    aggfunc="sum",
    margins=True,
    margins_name="Total"
)
```

---

## 6. Combinação de DataFrames

### 6.1 Concat (Empilhar)

```python
import pandas as pd

df1: pd.DataFrame = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
df2: pd.DataFrame = pd.DataFrame({"A": [5, 6], "B": [7, 8]})

# Concatenar verticalmente (empilhar linhas)
combined: pd.DataFrame = pd.concat([df1, df2], ignore_index=True)
#    A  B
# 0  1  3
# 1  2  4
# 2  5  7
# 3  6  8

# Concatenar horizontalmente (adicionar colunas)
combined = pd.concat([df1, df2], axis=1)
```

### 6.2 Merge (JOIN)

```python
import pandas as pd

# DataFrames de exemplo
employees: pd.DataFrame = pd.DataFrame({
    "emp_id": [1, 2, 3],
    "name": ["Ana", "Bob", "Carol"],
    "dept_id": [10, 20, 10]
})

departments: pd.DataFrame = pd.DataFrame({
    "dept_id": [10, 20, 30],
    "dept_name": ["IT", "HR", "Finance"]
})

# INNER JOIN (padrão)
result: pd.DataFrame = pd.merge(employees, departments, on="dept_id")

# LEFT JOIN
result = pd.merge(employees, departments, on="dept_id", how="left")

# RIGHT JOIN
result = pd.merge(employees, departments, on="dept_id", how="right")

# OUTER JOIN (FULL)
result = pd.merge(employees, departments, on="dept_id", how="outer")

# Colunas com nomes diferentes
result = pd.merge(
    employees, departments,
    left_on="dept_id", right_on="dept_id"
)

# Múltiplas colunas
result = pd.merge(df1, df2, on=["col1", "col2"])
```

### 6.3 Join

```python
import pandas as pd

# Join usa o índice
df1: pd.DataFrame = pd.DataFrame(
    {"A": [1, 2]},
    index=["x", "y"]
)
df2: pd.DataFrame = pd.DataFrame(
    {"B": [3, 4]},
    index=["x", "y"]
)

result: pd.DataFrame = df1.join(df2)
#    A  B
# x  1  3
# y  2  4
```

---

## 7. Transformações

### 7.1 Apply

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "name": ["ana", "bob", "carol"],
    "salary": [5000, 6000, 7000]
})

# Apply em coluna (Series)
df["name_upper"] = df["name"].apply(str.upper)

# Apply com função personalizada
def calculate_bonus(salary: float) -> float:
    if salary > 6000:
        return salary * 0.15
    return salary * 0.10

df["bonus"] = df["salary"].apply(calculate_bonus)

# Apply com lambda
df["tax"] = df["salary"].apply(lambda x: x * 0.2)

# Apply em linha (axis=1)
def create_summary(row: pd.Series) -> str:
    return f"{row['name']}: ${row['salary']}"

df["summary"] = df.apply(create_summary, axis=1)
```

### 7.2 Map e Replace

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "grade": ["A", "B", "C", "A", "B"],
    "status": [1, 0, 1, 0, 1]
})

# Map - mapear valores
grade_map: dict = {"A": "Excellent", "B": "Good", "C": "Average"}
df["grade_desc"] = df["grade"].map(grade_map)

# Replace - substituir valores
df["status_text"] = df["status"].replace({1: "Active", 0: "Inactive"})

# Replace com regex
df["text"] = df["text"].replace(r"\d+", "", regex=True)
```

### 7.3 Tipos de Dados

```python
import pandas as pd

df: pd.DataFrame = pd.DataFrame({
    "id": ["1", "2", "3"],
    "value": ["10.5", "20.3", "30.1"],
    "date": ["2024-01-01", "2024-01-02", "2024-01-03"]
})

# Converter tipos
df["id"] = df["id"].astype(int)
df["value"] = df["value"].astype(float)
df["date"] = pd.to_datetime(df["date"])

# Verificar tipos
print(df.dtypes)

# Converter em lote
df = df.astype({"id": int, "value": float})

# Categorias (economia de memória)
df["category"] = df["category"].astype("category")
```

---

## 8. Trabalhando com Datas

```python
import pandas as pd

# Criar coluna de data
df: pd.DataFrame = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=5, freq="D")
})

# Extrair componentes
df["year"] = df["date"].dt.year
df["month"] = df["date"].dt.month
df["day"] = df["date"].dt.day
df["weekday"] = df["date"].dt.day_name()
df["quarter"] = df["date"].dt.quarter

# Filtrar por data
mask = (df["date"] >= "2024-01-01") & (df["date"] <= "2024-01-31")
january_data: pd.DataFrame = df[mask]

# Agrupar por período
df.groupby(df["date"].dt.month)["value"].sum()

# Resample (séries temporais)
df.set_index("date").resample("M").sum()  # mensal
df.set_index("date").resample("W").mean() # semanal
```

---

## 9. Exemplos Práticos

### 9.1 Análise de Vendas

```python
import pandas as pd

# Dados de vendas
sales: pd.DataFrame = pd.DataFrame({
    "date": pd.date_range("2024-01-01", periods=100, freq="D"),
    "product": ["A", "B", "C"] * 33 + ["A"],
    "quantity": [10, 15, 8, 20, 12, 18] * 16 + [10, 15, 8, 20],
    "price": [100, 150, 200] * 33 + [100]
})
sales["revenue"] = sales["quantity"] * sales["price"]

# Resumo por produto
product_summary: pd.DataFrame = sales.groupby("product").agg(
    total_quantity=("quantity", "sum"),
    total_revenue=("revenue", "sum"),
    avg_price=("price", "mean")
).round(2)

# Vendas mensais
sales["month"] = sales["date"].dt.to_period("M")
monthly_sales: pd.DataFrame = sales.groupby("month")["revenue"].sum()

# Top produtos
top_products: pd.DataFrame = sales.groupby("product")["revenue"].sum().nlargest(3)
```

### 9.2 Limpeza de Dados

```python
import pandas as pd

# Dados "sujos"
df: pd.DataFrame = pd.DataFrame({
    "name": ["  Ana  ", "bob", "CAROL", None],
    "email": ["ana@email.com", "invalid", "carol@email.com", "david@email.com"],
    "age": [25, -5, 35, 150]
})

# Limpar nomes
df["name"] = df["name"].str.strip().str.title()

# Validar emails
df["valid_email"] = df["email"].str.contains("@")

# Corrigir idades inválidas
df.loc[df["age"] < 0, "age"] = None
df.loc[df["age"] > 120, "age"] = None

# Preencher nulos
df["name"] = df["name"].fillna("Unknown")
df["age"] = df["age"].fillna(df["age"].median())

# Remover registros inválidos
df_clean: pd.DataFrame = df[df["valid_email"]]
```

---

## 10. Referência Rápida

| Operação | Código |
|----------|--------|
| Ler CSV | `pd.read_csv("file.csv")` |
| Salvar CSV | `df.to_csv("file.csv", index=False)` |
| Ver primeiras linhas | `df.head()` |
| Ver últimas linhas | `df.tail()` |
| Informações | `df.info()` |
| Estatísticas | `df.describe()` |
| Filtrar | `df[df["col"] > 10]` |
| Selecionar colunas | `df[["col1", "col2"]]` |
| Agrupar | `df.groupby("col").agg(...)` |
| Ordenar | `df.sort_values("col")` |
| Mesclar | `pd.merge(df1, df2, on="col")` |
| Valores nulos | `df.fillna(0)` / `df.dropna()` |

---

## Referências

- [Documentação Oficial](https://pandas.pydata.org/docs/)
- [Pandas Cheat Sheet](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)

---

[← Fundamentos](Fundamentos.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: NumPy →](NumPy.md)

