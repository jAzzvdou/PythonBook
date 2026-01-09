# 📝 docxtpl

[← Voltar ao Índice](PythonBook.md)

---

## O que é o docxtpl?

**docxtpl** é uma biblioteca que permite usar documentos Word como templates, usando a sintaxe Jinja2. É perfeita para gerar documentos personalizados a partir de um modelo, como contratos, relatórios e certificados.

### Por que usar docxtpl?

- **Templates visuais**: Crie o template no Word com formatação
- **Jinja2**: Sintaxe familiar para variáveis e loops
- **Preserva formatação**: Mantém estilos do documento original
- **Simples**: Menos código que python-docx para documentos baseados em templates

### Instalação

```bash
pip install docxtpl
```

### Importação

```python
from docxtpl import DocxTemplate
```

---

## 1. Conceito Básico

1. Crie um documento Word (.docx) com placeholders usando sintaxe `{{ variavel }}`
2. Carregue o template com docxtpl
3. Passe os dados como dicionário
4. Gere o documento final

---

## 2. Template Simples

### 2.1 Criando o Template (Word)

Crie um arquivo `template.docx` com o conteúdo:

```
Olá {{ nome }}!

Bem-vindo à {{ empresa }}.
Sua data de início é {{ data_inicio }}.
```

### 2.2 Gerando o Documento

```python
from docxtpl import DocxTemplate

# Carregar template
doc = DocxTemplate("template.docx")

# Dados para preencher
context = {
    "nome": "João Silva",
    "empresa": "Tech Corp",
    "data_inicio": "15/01/2024"
}

# Renderizar
doc.render(context)

# Salvar
doc.save("documento_gerado.docx")
```

---

## 3. Variáveis e Formatação

### 3.1 Variáveis Simples

Template:
```
Nome: {{ nome }}
Email: {{ email }}
Telefone: {{ telefone }}
```

Python:
```python
context = {
    "nome": "Maria Santos",
    "email": "maria@email.com",
    "telefone": "(11) 99999-9999"
}
```

### 3.2 Objetos e Atributos

Template:
```
Cliente: {{ cliente.nome }}
Endereço: {{ cliente.endereco.rua }}, {{ cliente.endereco.numero }}
Cidade: {{ cliente.endereco.cidade }}
```

Python:
```python
context = {
    "cliente": {
        "nome": "João",
        "endereco": {
            "rua": "Av. Paulista",
            "numero": "1000",
            "cidade": "São Paulo"
        }
    }
}
```

### 3.3 Texto Rico (RichText)

Para aplicar formatação diferente a partes do texto:

```python
from docxtpl import DocxTemplate, RichText

doc = DocxTemplate("template.docx")

# Criar texto rico
rt = RichText()
rt.add("Texto normal, ")
rt.add("texto em negrito", bold=True)
rt.add(", ")
rt.add("texto vermelho", color="#FF0000")
rt.add(" e ")
rt.add("texto grande", size=28)  # tamanho em half-points (14pt = 28)

context = {
    "mensagem": rt
}

doc.render(context)
doc.save("rich_text.docx")
```

---

## 4. Condicionais

### 4.1 If/Else

Template:
```
{% if aprovado %}
Parabéns! Você foi aprovado no processo seletivo.
{% else %}
Infelizmente você não foi aprovado desta vez.
{% endif %}
```

Python:
```python
context = {
    "aprovado": True
}
```

### 4.2 Condições Múltiplas

Template:
```
Status: 
{% if status == "ativo" %}
    Conta Ativa
{% elif status == "pendente" %}
    Aguardando Ativação
{% else %}
    Conta Inativa
{% endif %}
```

Python:
```python
context = {
    "status": "ativo"
}
```

---

## 5. Loops

### 5.1 Loop Simples

Template:
```
Lista de Produtos:
{% for produto in produtos %}
- {{ produto }}
{% endfor %}
```

Python:
```python
context = {
    "produtos": ["Notebook", "Mouse", "Teclado", "Monitor"]
}
```

### 5.2 Loop com Objetos

Template:
```
Itens do Pedido:
{% for item in itens %}
{{ item.nome }} - Qtd: {{ item.quantidade }} - R$ {{ item.preco }}
{% endfor %}

Total: R$ {{ total }}
```

Python:
```python
itens = [
    {"nome": "Produto A", "quantidade": 2, "preco": "100,00"},
    {"nome": "Produto B", "quantidade": 1, "preco": "250,00"},
    {"nome": "Produto C", "quantidade": 3, "preco": "50,00"}
]

context = {
    "itens": itens,
    "total": "500,00"
}
```

### 5.3 Loop em Tabelas

Para criar linhas de tabela dinamicamente, use a sintaxe especial `{%tr %}`:

Template (dentro de uma tabela):
```
| Produto | Quantidade | Preço |
|---------|------------|-------|
{%tr for item in itens %}
| {{ item.nome }} | {{ item.qtd }} | {{ item.preco }} |
{%tr endfor %}
```

Python:
```python
context = {
    "itens": [
        {"nome": "Item 1", "qtd": 5, "preco": "R$ 100"},
        {"nome": "Item 2", "qtd": 3, "preco": "R$ 200"},
    ]
}
```

---

## 6. Filtros

### 6.1 Filtros Padrão Jinja2

Template:
```
Nome: {{ nome | upper }}
Email: {{ email | lower }}
Descrição: {{ descricao | truncate(50) }}
Valor: {{ valor | default("N/A") }}
```

### 6.2 Filtros Customizados

```python
from docxtpl import DocxTemplate
from jinja2 import Environment

doc = DocxTemplate("template.docx")

# Adicionar filtro customizado
def format_currency(value):
    return f"R$ {value:,.2f}".replace(",", "X").replace(".", ",").replace("X", ".")

doc.jinja_env.filters["currency"] = format_currency

context = {
    "valor": 1234.56
}

doc.render(context)
doc.save("output.docx")
```

Template:
```
Valor: {{ valor | currency }}
```

---

## 7. Imagens

### 7.1 Imagem Simples

```python
from docxtpl import DocxTemplate, InlineImage
from docx.shared import Mm, Inches

doc = DocxTemplate("template.docx")

# Criar imagem inline
logo = InlineImage(doc, "logo.png", width=Mm(30))

context = {
    "logo": logo
}

doc.render(context)
doc.save("com_imagem.docx")
```

Template:
```
{{ logo }}
```

### 7.2 Imagem com Tamanho

```python
from docxtpl import DocxTemplate, InlineImage
from docx.shared import Inches, Cm

doc = DocxTemplate("template.docx")

# Diferentes tamanhos
img_pequena = InlineImage(doc, "foto.jpg", width=Inches(1))
img_media = InlineImage(doc, "foto.jpg", width=Cm(5))
img_grande = InlineImage(doc, "foto.jpg", width=Inches(4))

context = {
    "foto_pequena": img_pequena,
    "foto_media": img_media,
    "foto_grande": img_grande
}
```

---

## 8. Subdocumentos

Incluir outro documento dentro do template:

```python
from docxtpl import DocxTemplate

doc = DocxTemplate("template_principal.docx")

# Carregar subdocumento
subdoc = doc.new_subdoc("anexo.docx")

context = {
    "anexo": subdoc
}

doc.render(context)
doc.save("documento_com_anexo.docx")
```

Template:
```
Documento Principal

{{ anexo }}
```

---

## 9. Exemplos Práticos

### 9.1 Contrato

Template `contrato_template.docx`:
```
CONTRATO DE PRESTAÇÃO DE SERVIÇOS

CONTRATANTE: {{ contratante.nome }}, inscrito no CPF/CNPJ sob nº {{ contratante.documento }}, 
residente/sediado em {{ contratante.endereco }}.

CONTRATADO: {{ contratado.nome }}, inscrito no CPF/CNPJ sob nº {{ contratado.documento }}.

CLÁUSULA 1ª - DO OBJETO
O presente contrato tem por objeto {{ objeto }}.

CLÁUSULA 2ª - DO VALOR
O valor total é de R$ {{ valor }}, a ser pago em {{ parcelas }} parcela(s).

CLÁUSULA 3ª - DO PRAZO
O prazo de vigência é de {{ prazo_meses }} meses, iniciando em {{ data_inicio }}.

{{ cidade }}, {{ data_assinatura }}

_______________________
{{ contratante.nome }}
CONTRATANTE

_______________________
{{ contratado.nome }}
CONTRATADO
```

Python:
```python
from docxtpl import DocxTemplate
from datetime import datetime

def gerar_contrato(dados: dict, output: str) -> None:
    doc = DocxTemplate("contrato_template.docx")
    
    context = {
        "contratante": dados["contratante"],
        "contratado": dados["contratado"],
        "objeto": dados["objeto"],
        "valor": f"{dados['valor']:,.2f}".replace(",", "."),
        "parcelas": dados["parcelas"],
        "prazo_meses": dados["prazo_meses"],
        "data_inicio": dados["data_inicio"],
        "cidade": dados["cidade"],
        "data_assinatura": datetime.now().strftime("%d de %B de %Y")
    }
    
    doc.render(context)
    doc.save(output)

# Uso
dados = {
    "contratante": {
        "nome": "Empresa XYZ Ltda",
        "documento": "12.345.678/0001-90",
        "endereco": "Av. Principal, 1000, São Paulo - SP"
    },
    "contratado": {
        "nome": "João Silva",
        "documento": "123.456.789-00"
    },
    "objeto": "desenvolvimento de sistema web",
    "valor": 50000.00,
    "parcelas": 5,
    "prazo_meses": 6,
    "data_inicio": "01/02/2024",
    "cidade": "São Paulo"
}

gerar_contrato(dados, "contrato_joao.docx")
```

### 9.2 Certificado

Template `certificado_template.docx`:
```
CERTIFICADO

Certificamos que {{ nome }} participou do curso "{{ curso }}", 
realizado no período de {{ periodo }}, com carga horária de {{ carga_horaria }} horas.

{% if aprovado %}
Aprovado com nota {{ nota }}.
{% endif %}

{{ cidade }}, {{ data }}

_______________________
{{ instrutor }}
Instrutor
```

Python:
```python
from docxtpl import DocxTemplate

def gerar_certificados(participantes: list, curso_info: dict) -> None:
    for participante in participantes:
        doc = DocxTemplate("certificado_template.docx")
        
        context = {
            "nome": participante["nome"],
            "curso": curso_info["nome"],
            "periodo": curso_info["periodo"],
            "carga_horaria": curso_info["carga_horaria"],
            "aprovado": participante["nota"] >= 7,
            "nota": participante["nota"],
            "cidade": curso_info["cidade"],
            "data": curso_info["data"],
            "instrutor": curso_info["instrutor"]
        }
        
        doc.render(context)
        filename = f"certificado_{participante['nome'].lower().replace(' ', '_')}.docx"
        doc.save(filename)
        print(f"Gerado: {filename}")

# Uso
participantes = [
    {"nome": "Ana Silva", "nota": 9.5},
    {"nome": "Bob Santos", "nota": 8.0},
    {"nome": "Carol Lima", "nota": 6.5}
]

curso = {
    "nome": "Python Avançado",
    "periodo": "01/01/2024 a 31/01/2024",
    "carga_horaria": 40,
    "cidade": "São Paulo",
    "data": "01 de Fevereiro de 2024",
    "instrutor": "Prof. João"
}

gerar_certificados(participantes, curso)
```

### 9.3 Relatório com Tabela

```python
from docxtpl import DocxTemplate, InlineImage
from docx.shared import Inches

def gerar_relatorio_vendas(dados: dict, output: str) -> None:
    doc = DocxTemplate("relatorio_template.docx")
    
    # Calcular totais
    total_vendas = sum(item["vendas"] for item in dados["produtos"])
    total_receita = sum(item["receita"] for item in dados["produtos"])
    
    context = {
        "titulo": dados["titulo"],
        "periodo": dados["periodo"],
        "produtos": dados["produtos"],
        "total_vendas": total_vendas,
        "total_receita": f"R$ {total_receita:,.2f}",
        "data_geracao": dados["data_geracao"]
    }
    
    doc.render(context)
    doc.save(output)

# Uso
dados = {
    "titulo": "Relatório de Vendas - Janeiro 2024",
    "periodo": "01/01/2024 a 31/01/2024",
    "produtos": [
        {"nome": "Produto A", "vendas": 150, "receita": 15000.00},
        {"nome": "Produto B", "vendas": 200, "receita": 30000.00},
        {"nome": "Produto C", "vendas": 100, "receita": 8000.00}
    ],
    "data_geracao": "01/02/2024"
}

gerar_relatorio_vendas(dados, "relatorio_janeiro.docx")
```

---

## 10. Referência Rápida

| Sintaxe | Descrição |
|---------|-----------|
| `{{ variavel }}` | Inserir variável |
| `{{ obj.attr }}` | Acessar atributo |
| `{% if cond %}...{% endif %}` | Condicional |
| `{% for item in lista %}...{% endfor %}` | Loop |
| `{%tr for %}...{%tr endfor %}` | Loop em linha de tabela |
| `{{ var \| upper }}` | Filtro |
| `RichText()` | Texto formatado |
| `InlineImage()` | Imagem |

---

## Referências

- [Documentação Oficial](https://docxtpl.readthedocs.io/)
- [Jinja2 Templates](https://jinja.palletsprojects.com/)

---

[← docx](docx.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: docx2pdf →](docx2pdf.md)

