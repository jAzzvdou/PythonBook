# 🔢 NumPy

[← Voltar ao Índice](PythonBook.md)

---

## O que é o NumPy?

**NumPy** (Numerical Python) é a biblioteca fundamental para computação científica em Python. Ela fornece suporte para arrays multidimensionais, funções matemáticas de alto desempenho e ferramentas para integração com C/C++ e Fortran.

### Por que usar NumPy?

- **Performance**: Operações vetorizadas são muito mais rápidas que loops Python
- **Memória**: Arrays NumPy usam menos memória que listas Python
- **Funcionalidade**: Milhares de funções matemáticas e científicas
- **Base**: É a fundação para Pandas, SciPy, Scikit-learn e muitas outras bibliotecas

### Instalação

```bash
pip install numpy
```

### Importação Padrão

```python
import numpy as np
```

---

## 1. Criação de Arrays

### 1.1 A partir de Listas

```python
import numpy as np

# Array 1D
arr1d: np.ndarray = np.array([1, 2, 3, 4, 5])
print(arr1d)  # [1 2 3 4 5]

# Array 2D (matriz)
arr2d: np.ndarray = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
print(arr2d)
# [[1 2 3]
#  [4 5 6]
#  [7 8 9]]

# Array 3D
arr3d: np.ndarray = np.array([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])
```

### 1.2 Funções de Criação

```python
import numpy as np

# Zeros
zeros: np.ndarray = np.zeros((3, 4))      # matriz 3x4 de zeros
zeros_int: np.ndarray = np.zeros((3, 4), dtype=int)

# Uns
ones: np.ndarray = np.ones((2, 3))        # matriz 2x3 de uns

# Valor específico
full: np.ndarray = np.full((2, 2), 7)     # matriz 2x2 preenchida com 7
# [[7 7]
#  [7 7]]

# Matriz identidade
identity: np.ndarray = np.eye(3)          # matriz identidade 3x3
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

# Array vazio (não inicializado - valores aleatórios)
empty: np.ndarray = np.empty((2, 3))

# Cópia de outro array
original: np.ndarray = np.array([1, 2, 3])
copy: np.ndarray = np.copy(original)
```

### 1.3 Sequências

```python
import numpy as np

# arange - similar ao range do Python
arr: np.ndarray = np.arange(0, 10, 2)     # [0 2 4 6 8]
arr = np.arange(10)                        # [0 1 2 3 4 5 6 7 8 9]

# linspace - N valores espaçados uniformemente
arr = np.linspace(0, 1, 5)                # [0.   0.25 0.5  0.75 1.  ]
arr = np.linspace(0, 10, 11)              # [0 1 2 3 4 5 6 7 8 9 10]

# logspace - escala logarítmica
arr = np.logspace(0, 2, 5)                # [1. 3.16... 10. 31.6... 100.]
```

### 1.4 Arrays Aleatórios

```python
import numpy as np

# Semente para reprodutibilidade
np.random.seed(42)

# Valores aleatórios entre 0 e 1
rand: np.ndarray = np.random.rand(3, 3)

# Distribuição normal (média 0, desvio 1)
randn: np.ndarray = np.random.randn(3, 3)

# Inteiros aleatórios
randint: np.ndarray = np.random.randint(0, 10, size=(3, 3))  # 0 a 9

# Escolha aleatória
arr: np.ndarray = np.array([1, 2, 3, 4, 5])
choice: np.ndarray = np.random.choice(arr, size=3, replace=False)

# Embaralhar array
np.random.shuffle(arr)
```

---

## 2. Propriedades do Array

```python
import numpy as np

arr: np.ndarray = np.array([
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12]
])

# Dimensões
print(arr.ndim)      # 2 (número de dimensões)
print(arr.shape)     # (3, 4) (linhas, colunas)
print(arr.size)      # 12 (total de elementos)

# Tipo de dados
print(arr.dtype)     # int64 (ou int32 no Windows)

# Tamanho em bytes
print(arr.itemsize)  # 8 (bytes por elemento)
print(arr.nbytes)    # 96 (total de bytes)
```

---

## 3. Indexação e Fatiamento

### 3.1 Indexação Básica

```python
import numpy as np

# Array 1D
arr: np.ndarray = np.array([10, 20, 30, 40, 50])
print(arr[0])        # 10 (primeiro)
print(arr[-1])       # 50 (último)
print(arr[1:4])      # [20 30 40] (do índice 1 ao 3)
print(arr[::2])      # [10 30 50] (passo 2)
print(arr[::-1])     # [50 40 30 20 10] (invertido)

# Array 2D
arr2d: np.ndarray = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
print(arr2d[0, 0])       # 1 (linha 0, coluna 0)
print(arr2d[1, 2])       # 6 (linha 1, coluna 2)
print(arr2d[0])          # [1 2 3] (linha inteira)
print(arr2d[:, 0])       # [1 4 7] (coluna inteira)
print(arr2d[0:2, 1:3])   # submatriz
# [[2 3]
#  [5 6]]
```

### 3.2 Indexação Booleana

```python
import numpy as np

arr: np.ndarray = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# Criar máscara booleana
mask: np.ndarray = arr > 5
print(mask)  # [False False False False False True True True True True]

# Aplicar máscara
print(arr[mask])      # [6 7 8 9 10]
print(arr[arr > 5])   # [6 7 8 9 10]

# Condições combinadas
print(arr[(arr > 3) & (arr < 8)])   # [4 5 6 7]
print(arr[(arr < 3) | (arr > 8)])   # [1 2 9 10]
```

### 3.3 Fancy Indexing

```python
import numpy as np

arr: np.ndarray = np.array([10, 20, 30, 40, 50])

# Selecionar múltiplos índices
indices: list = [0, 2, 4]
print(arr[indices])   # [10 30 50]

# Array 2D
arr2d: np.ndarray = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

# Selecionar linhas específicas
print(arr2d[[0, 2]])  # linhas 0 e 2
# [[1 2 3]
#  [7 8 9]]
```

---

## 4. Operações Matemáticas

### 4.1 Operações Básicas (Element-wise)

```python
import numpy as np

a: np.ndarray = np.array([1, 2, 3, 4])
b: np.ndarray = np.array([10, 20, 30, 40])

# Operações aritméticas
print(a + b)     # [11 22 33 44]
print(a - b)     # [-9 -18 -27 -36]
print(a * b)     # [10 40 90 160]
print(b / a)     # [10. 10. 10. 10.]
print(a ** 2)    # [1 4 9 16]
print(b // a)    # [10 10 10 10] (divisão inteira)
print(b % a)     # [0 0 0 0] (módulo)

# Com escalares
print(a + 10)    # [11 12 13 14]
print(a * 2)     # [2 4 6 8]
```

### 4.2 Funções Matemáticas

```python
import numpy as np

arr: np.ndarray = np.array([1, 4, 9, 16, 25])

# Raiz quadrada
print(np.sqrt(arr))     # [1. 2. 3. 4. 5.]

# Potência
print(np.power(arr, 2)) # [1 16 81 256 625]

# Exponencial e logaritmo
print(np.exp([1, 2, 3]))    # [2.718... 7.389... 20.085...]
print(np.log([1, 10, 100])) # [0. 2.302... 4.605...]
print(np.log10([1, 10, 100])) # [0. 1. 2.]

# Trigonometria
angles: np.ndarray = np.array([0, np.pi/2, np.pi])
print(np.sin(angles))   # [0. 1. 0.]
print(np.cos(angles))   # [1. 0. -1.]

# Arredondamento
arr = np.array([1.2, 2.5, 3.7, 4.4])
print(np.round(arr))    # [1. 2. 4. 4.]
print(np.floor(arr))    # [1. 2. 3. 4.]
print(np.ceil(arr))     # [2. 3. 4. 5.]

# Valor absoluto
print(np.abs([-1, -2, 3]))  # [1 2 3]
```

### 4.3 Funções de Agregação

```python
import numpy as np

arr: np.ndarray = np.array([1, 2, 3, 4, 5])

# Estatísticas básicas
print(np.sum(arr))      # 15
print(np.mean(arr))     # 3.0
print(np.median(arr))   # 3.0
print(np.std(arr))      # 1.414... (desvio padrão)
print(np.var(arr))      # 2.0 (variância)
print(np.min(arr))      # 1
print(np.max(arr))      # 5
print(np.argmin(arr))   # 0 (índice do mínimo)
print(np.argmax(arr))   # 4 (índice do máximo)

# Soma cumulativa
print(np.cumsum(arr))   # [1 3 6 10 15]

# Produto cumulativo
print(np.cumprod(arr))  # [1 2 6 24 120]

# Operações em eixos (2D)
arr2d: np.ndarray = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
print(np.sum(arr2d))           # 21 (total)
print(np.sum(arr2d, axis=0))   # [5 7 9] (soma das colunas)
print(np.sum(arr2d, axis=1))   # [6 15] (soma das linhas)
```

---

## 5. Operações com Matrizes

### 5.1 Álgebra Linear

```python
import numpy as np

# Matrizes
A: np.ndarray = np.array([[1, 2], [3, 4]])
B: np.ndarray = np.array([[5, 6], [7, 8]])

# Multiplicação de matrizes
print(np.dot(A, B))     # multiplicação matricial
print(A @ B)            # mesmo que np.dot (Python 3.5+)
# [[19 22]
#  [43 50]]

# Transposta
print(A.T)
# [[1 3]
#  [2 4]]

# Determinante
print(np.linalg.det(A))  # -2.0

# Inversa
print(np.linalg.inv(A))
# [[-2.   1. ]
#  [ 1.5 -0.5]]

# Autovalores e autovetores
eigenvalues, eigenvectors = np.linalg.eig(A)

# Resolver sistema linear (Ax = b)
b: np.ndarray = np.array([1, 2])
x: np.ndarray = np.linalg.solve(A, b)
print(x)  # [0. 0.5]
```

### 5.2 Produto de Vetores

```python
import numpy as np

a: np.ndarray = np.array([1, 2, 3])
b: np.ndarray = np.array([4, 5, 6])

# Produto escalar (dot product)
print(np.dot(a, b))     # 32 (1*4 + 2*5 + 3*6)

# Produto vetorial (cross product)
print(np.cross(a, b))   # [-3 6 -3]

# Produto externo (outer product)
print(np.outer(a, b))
# [[ 4  5  6]
#  [ 8 10 12]
#  [12 15 18]]
```

---

## 6. Manipulação de Arrays

### 6.1 Reshape (Reformatar)

```python
import numpy as np

arr: np.ndarray = np.arange(12)  # [0 1 2 ... 11]

# Reformatar para 2D
reshaped: np.ndarray = arr.reshape(3, 4)
print(reshaped)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

# Reformatar para 3D
reshaped = arr.reshape(2, 2, 3)

# Usar -1 para calcular automaticamente
reshaped = arr.reshape(3, -1)  # 3 linhas, colunas automáticas
reshaped = arr.reshape(-1, 4)  # linhas automáticas, 4 colunas

# Achatar (flatten)
flat: np.ndarray = reshaped.flatten()     # cópia
flat = reshaped.ravel()                    # view (mais eficiente)

# Transpor
transposed: np.ndarray = reshaped.T
```

### 6.2 Concatenar e Dividir

```python
import numpy as np

a: np.ndarray = np.array([[1, 2], [3, 4]])
b: np.ndarray = np.array([[5, 6], [7, 8]])

# Concatenar verticalmente (empilhar)
vertical: np.ndarray = np.vstack([a, b])
# [[1 2]
#  [3 4]
#  [5 6]
#  [7 8]]

# Concatenar horizontalmente
horizontal: np.ndarray = np.hstack([a, b])
# [[1 2 5 6]
#  [3 4 7 8]]

# Concatenar em eixo específico
concat: np.ndarray = np.concatenate([a, b], axis=0)  # vertical
concat = np.concatenate([a, b], axis=1)              # horizontal

# Dividir array
arr: np.ndarray = np.arange(12).reshape(3, 4)
parts: list = np.split(arr, 3, axis=0)  # divide em 3 partes
parts = np.hsplit(arr, 4)  # divide horizontalmente em 4
parts = np.vsplit(arr, 3)  # divide verticalmente em 3
```

### 6.3 Adicionar e Remover Elementos

```python
import numpy as np

arr: np.ndarray = np.array([1, 2, 3])

# Adicionar elementos
with_append: np.ndarray = np.append(arr, [4, 5])  # [1 2 3 4 5]
with_insert: np.ndarray = np.insert(arr, 1, 10)   # [1 10 2 3]

# Remover elementos
without: np.ndarray = np.delete(arr, 1)           # [1 3] (remove índice 1)
without = np.delete(arr, [0, 2])                   # [2] (remove índices 0 e 2)

# Elementos únicos
arr = np.array([1, 2, 2, 3, 3, 3])
unique: np.ndarray = np.unique(arr)               # [1 2 3]
unique, counts = np.unique(arr, return_counts=True)  # contagem
```

---

## 7. Broadcasting

Broadcasting permite operações entre arrays de formas diferentes.

```python
import numpy as np

# Escalar com array
arr: np.ndarray = np.array([1, 2, 3, 4])
print(arr * 2)      # [2 4 6 8]

# Array 1D com 2D
matrix: np.ndarray = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
row: np.ndarray = np.array([10, 20, 30])

# Broadcasting automático
print(matrix + row)
# [[11 22 33]
#  [14 25 36]
#  [17 28 39]]

# Coluna (precisa reshape)
col: np.ndarray = np.array([[1], [2], [3]])
print(matrix + col)
# [[ 2  3  4]
#  [ 6  7  8]
#  [10 11 12]]

# Regras de broadcasting:
# 1. Arrays são comparados da direita para esquerda
# 2. Dimensões são compatíveis se iguais ou uma delas é 1
# 3. Arrays com menos dimensões recebem 1s à esquerda
```

---

## 8. Comparações e Lógica

```python
import numpy as np

arr: np.ndarray = np.array([1, 2, 3, 4, 5])

# Comparações (retornam arrays booleanos)
print(arr > 3)       # [False False False  True  True]
print(arr == 3)      # [False False  True False False]
print(arr != 3)      # [ True  True False  True  True]

# Operações lógicas
a: np.ndarray = np.array([True, True, False, False])
b: np.ndarray = np.array([True, False, True, False])

print(np.logical_and(a, b))  # [ True False False False]
print(np.logical_or(a, b))   # [ True  True  True False]
print(np.logical_not(a))     # [False False  True  True]

# any e all
arr = np.array([1, 2, 3, 4, 5])
print(np.any(arr > 4))   # True (algum é > 4?)
print(np.all(arr > 0))   # True (todos são > 0?)

# where - condição ternária
result: np.ndarray = np.where(arr > 3, "big", "small")
# ['small' 'small' 'small' 'big' 'big']

# where - índices onde a condição é verdadeira
indices: tuple = np.where(arr > 3)
print(indices)  # (array([3, 4]),)
```

---

## 9. Entrada e Saída

```python
import numpy as np

arr: np.ndarray = np.array([[1, 2, 3], [4, 5, 6]])

# Salvar em arquivo binário (.npy)
np.save("array.npy", arr)

# Carregar arquivo binário
loaded: np.ndarray = np.load("array.npy")

# Salvar múltiplos arrays (.npz)
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
np.savez("arrays.npz", first=a, second=b)

# Carregar múltiplos arrays
data = np.load("arrays.npz")
print(data["first"])   # [1 2 3]
print(data["second"])  # [4 5 6]

# Salvar como texto (CSV)
np.savetxt("array.csv", arr, delimiter=",", fmt="%d")

# Carregar texto
loaded = np.loadtxt("array.csv", delimiter=",")
```

---

## 10. Exemplos Práticos

### 10.1 Normalização de Dados

```python
import numpy as np

# Dados de exemplo
data: np.ndarray = np.array([10, 20, 30, 40, 50])

# Min-Max Normalization (0 a 1)
normalized: np.ndarray = (data - data.min()) / (data.max() - data.min())
print(normalized)  # [0.   0.25 0.5  0.75 1.  ]

# Z-Score Normalization
z_score: np.ndarray = (data - data.mean()) / data.std()
print(z_score)  # [-1.41... -0.70... 0. 0.70... 1.41...]
```

### 10.2 Cálculo de Distância

```python
import numpy as np

# Pontos 2D
point1: np.ndarray = np.array([0, 0])
point2: np.ndarray = np.array([3, 4])

# Distância Euclidiana
distance: float = np.sqrt(np.sum((point1 - point2) ** 2))
print(distance)  # 5.0

# Ou usando linalg.norm
distance = np.linalg.norm(point1 - point2)
print(distance)  # 5.0

# Distância entre múltiplos pontos
points: np.ndarray = np.array([
    [0, 0],
    [1, 1],
    [2, 2],
    [3, 4]
])
# Distância de cada ponto à origem
distances: np.ndarray = np.linalg.norm(points, axis=1)
print(distances)  # [0. 1.41... 2.82... 5.]
```

### 10.3 Média Móvel

```python
import numpy as np

# Dados de série temporal
data: np.ndarray = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])

# Média móvel com janela de 3
window_size: int = 3
moving_avg: np.ndarray = np.convolve(
    data,
    np.ones(window_size) / window_size,
    mode="valid"
)
print(moving_avg)  # [2. 3. 4. 5. 6. 7. 8. 9.]
```

---

## 11. Referência Rápida

| Operação | Código |
|----------|--------|
| Criar array | `np.array([1, 2, 3])` |
| Zeros | `np.zeros((3, 4))` |
| Uns | `np.ones((3, 4))` |
| Sequência | `np.arange(0, 10, 2)` |
| Espaçado | `np.linspace(0, 1, 5)` |
| Aleatório | `np.random.rand(3, 3)` |
| Shape | `arr.shape` |
| Reshape | `arr.reshape(3, 4)` |
| Soma | `np.sum(arr)` |
| Média | `np.mean(arr)` |
| Máximo | `np.max(arr)` |
| Multiplicação | `np.dot(A, B)` ou `A @ B` |
| Transposta | `arr.T` |

---

## Referências

- [Documentação Oficial](https://numpy.org/doc/)
- [NumPy for MATLAB Users](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html)

---

[← Pandas](Pandas.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Polars →](Polars.md)

