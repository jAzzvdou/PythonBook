# 🔬 SciPy

[← Voltar ao Índice](PythonBook.md)

---

## O que é o SciPy?

**SciPy** (Scientific Python) é uma biblioteca para computação científica e técnica. Construída sobre NumPy, oferece funcionalidades para otimização, álgebra linear, integração, interpolação, estatística e muito mais.

### Instalação

```bash
pip install scipy
```

### Importação

```python
import scipy
from scipy import stats, optimize, interpolate, integrate
```

---

## 1. Estatística (scipy.stats)

### 1.1 Estatísticas Descritivas

```python
from scipy import stats
import numpy as np

data = [23, 25, 27, 29, 31, 33, 35, 37, 39, 41]

# Estatísticas básicas
print(f"Média: {np.mean(data):.2f}")
print(f"Mediana: {np.median(data):.2f}")
print(f"Desvio padrão: {np.std(data):.2f}")
print(f"Variância: {np.var(data):.2f}")

# Usando stats.describe
result = stats.describe(data)
print(f"N: {result.nobs}")
print(f"Min/Max: {result.minmax}")
print(f"Média: {result.mean:.2f}")
print(f"Variância: {result.variance:.2f}")
print(f"Skewness: {result.skewness:.2f}")
print(f"Kurtosis: {result.kurtosis:.2f}")
```

### 1.2 Distribuições

```python
from scipy import stats
import numpy as np

# Distribuição Normal
norm = stats.norm(loc=0, scale=1)  # média=0, desvio=1

# Gerar valores aleatórios
samples = norm.rvs(size=1000)

# Probabilidade (PDF)
print(f"PDF em x=0: {norm.pdf(0):.4f}")

# Probabilidade acumulada (CDF)
print(f"CDF em x=0: {norm.cdf(0):.4f}")

# Percentil (inverso da CDF)
print(f"95º percentil: {norm.ppf(0.95):.4f}")

# Outras distribuições
t_dist = stats.t(df=10)              # t-Student
chi2 = stats.chi2(df=5)              # Chi-quadrado
poisson = stats.poisson(mu=3)        # Poisson
binomial = stats.binom(n=10, p=0.5)  # Binomial
```

### 1.3 Testes de Hipótese

```python
from scipy import stats
import numpy as np

# Dados de exemplo
group_a = [85, 90, 88, 92, 86, 89, 91, 87]
group_b = [78, 82, 80, 85, 79, 83, 81, 84]

# Teste t para duas amostras independentes
t_stat, p_value = stats.ttest_ind(group_a, group_b)
print(f"Teste t independente:")
print(f"  t-estatística: {t_stat:.4f}")
print(f"  p-valor: {p_value:.4f}")

# Teste t para amostras pareadas
before = [200, 210, 190, 220, 205]
after = [195, 200, 180, 215, 195]
t_stat, p_value = stats.ttest_rel(before, after)
print(f"\nTeste t pareado:")
print(f"  p-valor: {p_value:.4f}")

# Teste de normalidade (Shapiro-Wilk)
stat, p_value = stats.shapiro(group_a)
print(f"\nTeste de normalidade:")
print(f"  p-valor: {p_value:.4f}")
print(f"  Normal: {'Sim' if p_value > 0.05 else 'Não'}")

# Teste Chi-quadrado
observed = [50, 30, 20]
expected = [40, 35, 25]
chi2, p_value = stats.chisquare(observed, expected)
print(f"\nTeste Chi-quadrado:")
print(f"  p-valor: {p_value:.4f}")
```

### 1.4 Correlação

```python
from scipy import stats
import numpy as np

x = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
y = np.array([2, 4, 5, 4, 5, 7, 8, 9, 9, 10])

# Correlação de Pearson
r, p_value = stats.pearsonr(x, y)
print(f"Pearson: r={r:.4f}, p={p_value:.4f}")

# Correlação de Spearman
rho, p_value = stats.spearmanr(x, y)
print(f"Spearman: rho={rho:.4f}, p={p_value:.4f}")

# Correlação de Kendall
tau, p_value = stats.kendalltau(x, y)
print(f"Kendall: tau={tau:.4f}, p={p_value:.4f}")
```

---

## 2. Otimização (scipy.optimize)

### 2.1 Encontrar Mínimo

```python
from scipy import optimize
import numpy as np

# Função a minimizar
def f(x):
    return x**2 + 10*np.sin(x)

# Encontrar mínimo
result = optimize.minimize(f, x0=0)  # x0 é o ponto inicial
print(f"Mínimo em x = {result.x[0]:.4f}")
print(f"Valor mínimo = {result.fun:.4f}")

# Minimização com restrições
def objective(x):
    return x[0]**2 + x[1]**2

def constraint(x):
    return x[0] + x[1] - 1

cons = {"type": "eq", "fun": constraint}
result = optimize.minimize(objective, x0=[0, 0], constraints=cons)
print(f"Mínimo restrito: x={result.x}")
```

### 2.2 Encontrar Raízes

```python
from scipy import optimize
import numpy as np

# Encontrar raiz de f(x) = 0
def f(x):
    return x**3 - 2*x - 5

# Método brentq (precisa de intervalo)
root = optimize.brentq(f, 1, 3)
print(f"Raiz: {root:.6f}")

# Método fsolve (ponto inicial)
root = optimize.fsolve(f, 2)
print(f"Raiz: {root[0]:.6f}")

# Sistema de equações
def equations(vars):
    x, y = vars
    eq1 = x**2 + y**2 - 4
    eq2 = x - y - 1
    return [eq1, eq2]

solution = optimize.fsolve(equations, [1, 1])
print(f"Solução: x={solution[0]:.4f}, y={solution[1]:.4f}")
```

### 2.3 Ajuste de Curva

```python
from scipy import optimize
import numpy as np

# Dados
x_data = np.array([0, 1, 2, 3, 4, 5])
y_data = np.array([0.1, 0.9, 2.2, 2.8, 3.9, 5.1])

# Função para ajustar (linear: y = a*x + b)
def linear(x, a, b):
    return a * x + b

# Ajustar curva
params, covariance = optimize.curve_fit(linear, x_data, y_data)
a, b = params
print(f"Ajuste linear: y = {a:.4f}x + {b:.4f}")

# Função exponencial
def exponential(x, a, b, c):
    return a * np.exp(b * x) + c

# y_exp = ...
# params, _ = optimize.curve_fit(exponential, x_data, y_exp)
```

---

## 3. Interpolação (scipy.interpolate)

```python
from scipy import interpolate
import numpy as np

# Dados conhecidos
x = np.array([0, 1, 2, 3, 4, 5])
y = np.array([0, 0.8, 0.9, 0.1, -0.8, -1])

# Interpolação linear
f_linear = interpolate.interp1d(x, y, kind="linear")

# Interpolação cúbica
f_cubic = interpolate.interp1d(x, y, kind="cubic")

# Calcular valores interpolados
x_new = np.linspace(0, 5, 50)
y_linear = f_linear(x_new)
y_cubic = f_cubic(x_new)

# Interpolação 2D (spline)
from scipy.interpolate import RectBivariateSpline

x = np.arange(0, 5)
y = np.arange(0, 5)
z = np.random.rand(5, 5)

spline = RectBivariateSpline(x, y, z)
z_interp = spline(2.5, 2.5)
```

---

## 4. Integração (scipy.integrate)

```python
from scipy import integrate
import numpy as np

# Integral definida
def f(x):
    return x**2

result, error = integrate.quad(f, 0, 2)  # integral de 0 a 2
print(f"Integral de x² de 0 a 2: {result:.4f}")

# Integral dupla
def f2(y, x):
    return x * y

result, error = integrate.dblquad(f2, 0, 1, 0, 1)
print(f"Integral dupla: {result:.4f}")

# Resolver EDO (dy/dx = f(x, y))
def dydt(y, t):
    return -2 * y  # dy/dt = -2y

t = np.linspace(0, 5, 100)
y0 = 1
solution = integrate.odeint(dydt, y0, t)
```

---

## 5. Álgebra Linear (scipy.linalg)

```python
from scipy import linalg
import numpy as np

# Matriz
A = np.array([[1, 2], [3, 4]])

# Determinante
det = linalg.det(A)
print(f"Determinante: {det}")

# Inversa
A_inv = linalg.inv(A)
print(f"Inversa:\n{A_inv}")

# Autovalores e autovetores
eigenvalues, eigenvectors = linalg.eig(A)
print(f"Autovalores: {eigenvalues}")

# Resolver sistema linear Ax = b
b = np.array([5, 11])
x = linalg.solve(A, b)
print(f"Solução: {x}")

# Decomposição LU
P, L, U = linalg.lu(A)

# Decomposição SVD
U, s, Vh = linalg.svd(A)
```

---

## 6. Processamento de Sinais (scipy.signal)

```python
from scipy import signal
import numpy as np

# Criar sinal
t = np.linspace(0, 1, 1000)
signal_data = np.sin(2 * np.pi * 10 * t) + 0.5 * np.sin(2 * np.pi * 50 * t)

# Filtro passa-baixa
b, a = signal.butter(4, 0.1)  # ordem 4, frequência de corte 0.1
filtered = signal.filtfilt(b, a, signal_data)

# Encontrar picos
peaks, _ = signal.find_peaks(signal_data, height=0.5)
print(f"Picos encontrados: {len(peaks)}")

# Convolução
kernel = np.array([1, 2, 1]) / 4
convolved = signal.convolve(signal_data, kernel, mode="same")
```

---

## 7. Exemplo Prático: Análise Estatística Completa

```python
from scipy import stats
import numpy as np

def statistical_analysis(data1: np.ndarray, data2: np.ndarray) -> dict:
    """Perform complete statistical analysis on two datasets."""
    
    results = {
        "group1": {},
        "group2": {},
        "comparison": {}
    }
    
    # Estatísticas descritivas
    for name, data in [("group1", data1), ("group2", data2)]:
        desc = stats.describe(data)
        results[name] = {
            "n": desc.nobs,
            "mean": desc.mean,
            "std": np.std(data),
            "median": np.median(data),
            "min": desc.minmax[0],
            "max": desc.minmax[1],
            "skewness": desc.skewness,
            "kurtosis": desc.kurtosis
        }
    
    # Testes de normalidade
    _, p1 = stats.shapiro(data1)
    _, p2 = stats.shapiro(data2)
    results["comparison"]["normality_g1"] = p1 > 0.05
    results["comparison"]["normality_g2"] = p2 > 0.05
    
    # Teste de variâncias iguais (Levene)
    _, p_levene = stats.levene(data1, data2)
    results["comparison"]["equal_variance"] = p_levene > 0.05
    
    # Teste t ou Mann-Whitney
    if results["comparison"]["normality_g1"] and results["comparison"]["normality_g2"]:
        stat, p_value = stats.ttest_ind(data1, data2, equal_var=results["comparison"]["equal_variance"])
        results["comparison"]["test"] = "t-test"
    else:
        stat, p_value = stats.mannwhitneyu(data1, data2)
        results["comparison"]["test"] = "Mann-Whitney U"
    
    results["comparison"]["statistic"] = stat
    results["comparison"]["p_value"] = p_value
    results["comparison"]["significant"] = p_value < 0.05
    
    return results

# Uso
np.random.seed(42)
group1 = np.random.normal(100, 15, 30)
group2 = np.random.normal(110, 15, 30)

results = statistical_analysis(group1, group2)

print("=== Análise Estatística ===\n")
print(f"Grupo 1: média={results['group1']['mean']:.2f}, dp={results['group1']['std']:.2f}")
print(f"Grupo 2: média={results['group2']['mean']:.2f}, dp={results['group2']['std']:.2f}")
print(f"\nTeste: {results['comparison']['test']}")
print(f"p-valor: {results['comparison']['p_value']:.4f}")
print(f"Diferença significativa: {'Sim' if results['comparison']['significant'] else 'Não'}")
```

---

## 8. Referência Rápida

### Estatística

| Função | Descrição |
|--------|-----------|
| `stats.describe()` | Estatísticas descritivas |
| `stats.ttest_ind()` | Teste t independente |
| `stats.ttest_rel()` | Teste t pareado |
| `stats.shapiro()` | Teste de normalidade |
| `stats.pearsonr()` | Correlação de Pearson |
| `stats.norm.pdf()` | PDF da normal |
| `stats.norm.cdf()` | CDF da normal |

### Otimização

| Função | Descrição |
|--------|-----------|
| `optimize.minimize()` | Encontrar mínimo |
| `optimize.fsolve()` | Encontrar raiz |
| `optimize.curve_fit()` | Ajuste de curva |

### Outros

| Função | Descrição |
|--------|-----------|
| `interpolate.interp1d()` | Interpolação 1D |
| `integrate.quad()` | Integral definida |
| `linalg.solve()` | Resolver sistema linear |
| `linalg.eig()` | Autovalores |

---

## Referências

- [Documentação Oficial](https://docs.scipy.org/doc/scipy/)
- [SciPy Lecture Notes](https://scipy-lectures.org/)

---

[← TKinter](TKinter.md) | [Voltar ao Índice](PythonBook.md)

