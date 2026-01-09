# 🪟 pywin32

[← Voltar ao Índice](PythonBook.md)

---

## O que é o pywin32?

**pywin32** é uma biblioteca que fornece acesso às APIs do Windows e à automação COM. Permite interagir com aplicativos como Outlook, Excel, Word e outros programas Windows via Python.

> ⚠️ **Nota**: Esta biblioteca funciona apenas no Windows.

### Instalação

```bash
pip install pywin32
```

### Importação

```python
import win32com.client
```

---

## 1. Outlook - Envio de E-mails

### 1.1 Enviar E-mail Simples

```python
import win32com.client

def send_email(to: str, subject: str, body: str) -> None:
    """Send email via Outlook."""
    outlook = win32com.client.Dispatch("Outlook.Application")
    mail = outlook.CreateItem(0)  # 0 = MailItem
    
    mail.To = to
    mail.Subject = subject
    mail.Body = body
    
    mail.Send()
    print(f"E-mail enviado para: {to}")

# Uso
send_email(
    to="destinatario@email.com",
    subject="Assunto do E-mail",
    body="Conteúdo do e-mail em texto simples."
)
```

### 1.2 E-mail com HTML

```python
import win32com.client

def send_html_email(to: str, subject: str, html_body: str) -> None:
    """Send HTML email via Outlook."""
    outlook = win32com.client.Dispatch("Outlook.Application")
    mail = outlook.CreateItem(0)
    
    mail.To = to
    mail.Subject = subject
    mail.HTMLBody = html_body
    
    mail.Send()

# Uso
html = """
<html>
<body>
    <h1>Olá!</h1>
    <p>Este é um e-mail com <strong>formatação HTML</strong>.</p>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
</body>
</html>
"""

send_html_email("destinatario@email.com", "E-mail HTML", html)
```

### 1.3 E-mail com Anexos

```python
import win32com.client
from pathlib import Path

def send_email_with_attachments(
    to: str,
    subject: str,
    body: str,
    attachments: list
) -> None:
    """Send email with attachments."""
    outlook = win32com.client.Dispatch("Outlook.Application")
    mail = outlook.CreateItem(0)
    
    mail.To = to
    mail.Subject = subject
    mail.Body = body
    
    # Adicionar anexos
    for attachment in attachments:
        path = Path(attachment).resolve()
        if path.exists():
            mail.Attachments.Add(str(path))
            print(f"Anexo adicionado: {path.name}")
        else:
            print(f"Arquivo não encontrado: {attachment}")
    
    mail.Send()

# Uso
send_email_with_attachments(
    to="destinatario@email.com",
    subject="Relatório Mensal",
    body="Segue em anexo o relatório.",
    attachments=["relatorio.pdf", "dados.xlsx"]
)
```

### 1.4 E-mail com CC e BCC

```python
import win32com.client

def send_email_full(
    to: str,
    cc: str = "",
    bcc: str = "",
    subject: str = "",
    body: str = ""
) -> None:
    """Send email with CC and BCC."""
    outlook = win32com.client.Dispatch("Outlook.Application")
    mail = outlook.CreateItem(0)
    
    mail.To = to
    mail.CC = cc
    mail.BCC = bcc
    mail.Subject = subject
    mail.Body = body
    
    mail.Send()

# Uso
send_email_full(
    to="principal@email.com",
    cc="copia@email.com; outra_copia@email.com",
    bcc="copia_oculta@email.com",
    subject="Reunião",
    body="Convocação para reunião."
)
```

### 1.5 Ler E-mails da Caixa de Entrada

```python
import win32com.client

def read_inbox(max_emails: int = 10) -> list:
    """Read emails from Inbox."""
    outlook = win32com.client.Dispatch("Outlook.Application")
    namespace = outlook.GetNamespace("MAPI")
    
    # 6 = Inbox
    inbox = namespace.GetDefaultFolder(6)
    messages = inbox.Items
    messages.Sort("[ReceivedTime]", True)  # Mais recentes primeiro
    
    emails = []
    for i, message in enumerate(messages):
        if i >= max_emails:
            break
        
        emails.append({
            "subject": message.Subject,
            "sender": message.SenderName,
            "received": str(message.ReceivedTime),
            "body": message.Body[:200] + "..." if len(message.Body) > 200 else message.Body
        })
    
    return emails

# Uso
emails = read_inbox(5)
for email in emails:
    print(f"De: {email['sender']}")
    print(f"Assunto: {email['subject']}")
    print(f"Recebido: {email['received']}")
    print("-" * 50)
```

---

## 2. Excel - Automação

### 2.1 Criar Planilha

```python
import win32com.client

def create_excel_file(filename: str, data: list) -> None:
    """Create Excel file with data."""
    excel = win32com.client.Dispatch("Excel.Application")
    excel.Visible = False  # Não mostrar Excel
    
    workbook = excel.Workbooks.Add()
    sheet = workbook.ActiveSheet
    
    # Preencher dados
    for row_idx, row_data in enumerate(data, start=1):
        for col_idx, value in enumerate(row_data, start=1):
            sheet.Cells(row_idx, col_idx).Value = value
    
    # Salvar
    workbook.SaveAs(filename)
    workbook.Close()
    excel.Quit()
    
    print(f"Arquivo criado: {filename}")

# Uso
data = [
    ["Nome", "Idade", "Cidade"],
    ["Ana", 25, "São Paulo"],
    ["Bob", 30, "Rio de Janeiro"],
    ["Carol", 28, "Belo Horizonte"]
]

create_excel_file(r"C:\Users\User\dados.xlsx", data)
```

### 2.2 Ler Planilha

```python
import win32com.client

def read_excel_file(filename: str) -> list:
    """Read data from Excel file."""
    excel = win32com.client.Dispatch("Excel.Application")
    excel.Visible = False
    
    workbook = excel.Workbooks.Open(filename)
    sheet = workbook.ActiveSheet
    
    # Encontrar última linha e coluna
    last_row = sheet.UsedRange.Rows.Count
    last_col = sheet.UsedRange.Columns.Count
    
    # Ler dados
    data = []
    for row in range(1, last_row + 1):
        row_data = []
        for col in range(1, last_col + 1):
            value = sheet.Cells(row, col).Value
            row_data.append(value)
        data.append(row_data)
    
    workbook.Close(False)
    excel.Quit()
    
    return data

# Uso
data = read_excel_file(r"C:\Users\User\dados.xlsx")
for row in data:
    print(row)
```

### 2.3 Formatar Planilha

```python
import win32com.client

def format_excel(filename: str) -> None:
    """Format Excel file."""
    excel = win32com.client.Dispatch("Excel.Application")
    excel.Visible = True  # Mostrar para ver formatação
    
    workbook = excel.Workbooks.Open(filename)
    sheet = workbook.ActiveSheet
    
    # Formatar cabeçalho
    header_range = sheet.Range("A1:C1")
    header_range.Font.Bold = True
    header_range.Font.Size = 12
    header_range.Interior.Color = 0xFFFF00  # Amarelo (BGR)
    
    # Ajustar largura das colunas
    sheet.Columns.AutoFit()
    
    # Adicionar bordas
    used_range = sheet.UsedRange
    used_range.Borders.LineStyle = 1  # Linha contínua
    
    workbook.Save()
    # workbook.Close()
    # excel.Quit()

# Uso
format_excel(r"C:\Users\User\dados.xlsx")
```

---

## 3. Word - Automação

### 3.1 Criar Documento

```python
import win32com.client

def create_word_document(filename: str, content: str) -> None:
    """Create Word document."""
    word = win32com.client.Dispatch("Word.Application")
    word.Visible = False
    
    doc = word.Documents.Add()
    
    # Adicionar conteúdo
    doc.Content.Text = content
    
    # Salvar
    doc.SaveAs(filename)
    doc.Close()
    word.Quit()
    
    print(f"Documento criado: {filename}")

# Uso
create_word_document(
    r"C:\Users\User\documento.docx",
    "Este é o conteúdo do documento."
)
```

### 3.2 Converter para PDF

```python
import win32com.client

def word_to_pdf(word_file: str, pdf_file: str) -> None:
    """Convert Word document to PDF."""
    word = win32com.client.Dispatch("Word.Application")
    word.Visible = False
    
    doc = word.Documents.Open(word_file)
    doc.SaveAs(pdf_file, FileFormat=17)  # 17 = PDF
    doc.Close()
    word.Quit()
    
    print(f"PDF criado: {pdf_file}")

# Uso
word_to_pdf(
    r"C:\Users\User\documento.docx",
    r"C:\Users\User\documento.pdf"
)
```

---

## 4. Exemplo Completo: Sistema de E-mails

```python
import win32com.client
from pathlib import Path
from typing import List, Optional
from dataclasses import dataclass

@dataclass
class EmailConfig:
    to: str
    subject: str
    body: str
    html_body: Optional[str] = None
    cc: Optional[str] = None
    bcc: Optional[str] = None
    attachments: Optional[List[str]] = None

class OutlookEmailSender:
    """Send emails via Outlook."""
    
    def __init__(self):
        self.outlook = win32com.client.Dispatch("Outlook.Application")
    
    def send(self, config: EmailConfig) -> bool:
        """Send email based on configuration."""
        try:
            mail = self.outlook.CreateItem(0)
            
            mail.To = config.to
            mail.Subject = config.subject
            
            if config.html_body:
                mail.HTMLBody = config.html_body
            else:
                mail.Body = config.body
            
            if config.cc:
                mail.CC = config.cc
            
            if config.bcc:
                mail.BCC = config.bcc
            
            if config.attachments:
                for attachment in config.attachments:
                    path = Path(attachment).resolve()
                    if path.exists():
                        mail.Attachments.Add(str(path))
            
            mail.Send()
            return True
        
        except Exception as e:
            print(f"Erro ao enviar e-mail: {e}")
            return False
    
    def send_bulk(self, recipients: List[str], subject: str, body: str) -> dict:
        """Send same email to multiple recipients."""
        results = {"success": [], "failed": []}
        
        for recipient in recipients:
            config = EmailConfig(to=recipient, subject=subject, body=body)
            if self.send(config):
                results["success"].append(recipient)
            else:
                results["failed"].append(recipient)
        
        return results

# Uso
sender = OutlookEmailSender()

# E-mail único
config = EmailConfig(
    to="destinatario@email.com",
    subject="Relatório Semanal",
    body="Segue o relatório da semana.",
    attachments=["relatorio.pdf"]
)
sender.send(config)

# E-mail em massa
recipients = ["user1@email.com", "user2@email.com", "user3@email.com"]
results = sender.send_bulk(
    recipients,
    "Comunicado Importante",
    "Prezados, segue comunicado..."
)
print(f"Enviados: {len(results['success'])}")
print(f"Falharam: {len(results['failed'])}")
```

---

## 5. Referência Rápida

### Outlook

| Operação | Código |
|----------|--------|
| Conectar | `win32com.client.Dispatch("Outlook.Application")` |
| Criar e-mail | `outlook.CreateItem(0)` |
| Definir destinatário | `mail.To = "email"` |
| Definir assunto | `mail.Subject = "assunto"` |
| Corpo texto | `mail.Body = "texto"` |
| Corpo HTML | `mail.HTMLBody = "<html>..."` |
| Adicionar anexo | `mail.Attachments.Add(path)` |
| Enviar | `mail.Send()` |

### Excel

| Operação | Código |
|----------|--------|
| Conectar | `win32com.client.Dispatch("Excel.Application")` |
| Nova planilha | `excel.Workbooks.Add()` |
| Abrir arquivo | `excel.Workbooks.Open(path)` |
| Ler célula | `sheet.Cells(row, col).Value` |
| Escrever célula | `sheet.Cells(row, col).Value = valor` |
| Salvar | `workbook.SaveAs(path)` |

### Word

| Operação | Código |
|----------|--------|
| Conectar | `win32com.client.Dispatch("Word.Application")` |
| Novo documento | `word.Documents.Add()` |
| Abrir arquivo | `word.Documents.Open(path)` |
| Adicionar texto | `doc.Content.Text = "texto"` |
| Salvar como PDF | `doc.SaveAs(path, FileFormat=17)` |

---

## Referências

- [pywin32 Documentation](https://github.com/mhammond/pywin32)
- [Microsoft COM Reference](https://docs.microsoft.com/en-us/office/vba/api/overview/)

---

[← pyPDF2](pyPDF2.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: TKinter →](TKinter.md)

