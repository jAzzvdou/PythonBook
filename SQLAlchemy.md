# 🗄️ SQLAlchemy

[← Voltar ao Índice](PythonBook.md)

---

## O que é o SQLAlchemy?

**SQLAlchemy** é o toolkit SQL mais popular do Python e um ORM (Object-Relational Mapping) poderoso. Permite trabalhar com bancos de dados usando objetos Python em vez de escrever SQL diretamente.

### Por que usar SQLAlchemy?

- **ORM**: Mapeia tabelas para classes Python
- **Flexível**: Suporta SQL raw quando necessário
- **Portável**: Funciona com MySQL, PostgreSQL, SQLite, etc.
- **Seguro**: Previne SQL Injection automaticamente
- **Poderoso**: Relacionamentos, migrações, queries complexas

### Instalação

```bash
pip install sqlalchemy

# Drivers de banco (instale o que precisar)
pip install psycopg2-binary  # PostgreSQL
pip install pymysql           # MySQL
pip install pyodbc            # SQL Server
```

### Importação

```python
from sqlalchemy import create_engine, Column, Integer, String, ForeignKey
from sqlalchemy.orm import declarative_base, sessionmaker, relationship
```

---

## 1. Conexão com Banco de Dados

### 1.1 Strings de Conexão

```python
from sqlalchemy import create_engine

# SQLite (arquivo local)
engine = create_engine("sqlite:///database.db")

# SQLite em memória
engine = create_engine("sqlite:///:memory:")

# PostgreSQL
engine = create_engine("postgresql://user:password@localhost:5432/dbname")

# MySQL
engine = create_engine("mysql+pymysql://user:password@localhost:3306/dbname")

# SQL Server
engine = create_engine("mssql+pyodbc://user:password@server/dbname?driver=ODBC+Driver+17+for+SQL+Server")

# Com opções
engine = create_engine(
    "postgresql://user:pass@localhost/db",
    echo=True,           # mostrar SQL gerado
    pool_size=5,         # conexões no pool
    max_overflow=10      # conexões extras permitidas
)
```

### 1.2 Testando Conexão

```python
from sqlalchemy import create_engine, text

engine = create_engine("sqlite:///database.db")

# Testar conexão
with engine.connect() as conn:
    result = conn.execute(text("SELECT 1"))
    print(result.fetchone())  # (1,)
```

---

## 2. Definindo Modelos (ORM)

### 2.1 Base e Modelos

```python
from sqlalchemy import create_engine, Column, Integer, String, Float, DateTime, Boolean
from sqlalchemy.orm import declarative_base
from datetime import datetime

# Criar base para modelos
Base = declarative_base()

class User(Base):
    """User model."""
    __tablename__ = "users"
    
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
    age = Column(Integer)
    salary = Column(Float, default=0.0)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    def __repr__(self) -> str:
        return f"<User(id={self.id}, name='{self.name}', email='{self.email}')>"

# Criar tabelas no banco
engine = create_engine("sqlite:///database.db")
Base.metadata.create_all(engine)
```

### 2.2 Relacionamentos

```python
from sqlalchemy import Column, Integer, String, ForeignKey
from sqlalchemy.orm import declarative_base, relationship

Base = declarative_base()

class Department(Base):
    """Department model."""
    __tablename__ = "departments"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    
    # Relacionamento 1:N (um departamento tem muitos funcionários)
    employees = relationship("Employee", back_populates="department")
    
    def __repr__(self) -> str:
        return f"<Department(id={self.id}, name='{self.name}')>"

class Employee(Base):
    """Employee model."""
    __tablename__ = "employees"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    department_id = Column(Integer, ForeignKey("departments.id"))
    
    # Relacionamento N:1 (muitos funcionários em um departamento)
    department = relationship("Department", back_populates="employees")
    
    def __repr__(self) -> str:
        return f"<Employee(id={self.id}, name='{self.name}')>"
```

### 2.3 Relacionamento Muitos para Muitos

```python
from sqlalchemy import Column, Integer, String, Table, ForeignKey
from sqlalchemy.orm import declarative_base, relationship

Base = declarative_base()

# Tabela de associação
student_course = Table(
    "student_course",
    Base.metadata,
    Column("student_id", Integer, ForeignKey("students.id"), primary_key=True),
    Column("course_id", Integer, ForeignKey("courses.id"), primary_key=True)
)

class Student(Base):
    __tablename__ = "students"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100))
    
    courses = relationship("Course", secondary=student_course, back_populates="students")

class Course(Base):
    __tablename__ = "courses"
    
    id = Column(Integer, primary_key=True)
    title = Column(String(200))
    
    students = relationship("Student", secondary=student_course, back_populates="courses")
```

---

## 3. Sessões e CRUD

### 3.1 Criando Sessão

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine("sqlite:///database.db")
Session = sessionmaker(bind=engine)

# Criar sessão
session = Session()

# Usar sessão
try:
    # operações...
    session.commit()
except Exception:
    session.rollback()
    raise
finally:
    session.close()

# Ou como context manager
with Session() as session:
    # operações...
    session.commit()
```

### 3.2 CREATE - Inserir Dados

```python
from sqlalchemy.orm import Session

# Inserir um registro
with Session() as session:
    user = User(name="João", email="joao@email.com", age=30)
    session.add(user)
    session.commit()
    
    print(f"ID gerado: {user.id}")

# Inserir múltiplos registros
with Session() as session:
    users = [
        User(name="Ana", email="ana@email.com", age=25),
        User(name="Bob", email="bob@email.com", age=35),
        User(name="Carol", email="carol@email.com", age=28)
    ]
    session.add_all(users)
    session.commit()
```

### 3.3 READ - Consultar Dados

```python
from sqlalchemy.orm import Session

with Session() as session:
    # Buscar por ID
    user = session.get(User, 1)
    print(user)
    
    # Buscar todos
    users = session.query(User).all()
    for user in users:
        print(user)
    
    # Buscar primeiro
    user = session.query(User).first()
    
    # Filtrar
    users = session.query(User).filter(User.age >= 30).all()
    
    # Filtrar com múltiplas condições
    users = session.query(User).filter(
        User.age >= 25,
        User.is_active == True
    ).all()
    
    # Filtrar com OR
    from sqlalchemy import or_
    users = session.query(User).filter(
        or_(User.age < 25, User.age > 35)
    ).all()
    
    # Buscar um (erro se mais de um ou nenhum)
    user = session.query(User).filter(User.email == "joao@email.com").one()
    
    # Buscar um ou None
    user = session.query(User).filter(User.email == "xxx@email.com").one_or_none()
```

### 3.4 UPDATE - Atualizar Dados

```python
with Session() as session:
    # Buscar e atualizar
    user = session.get(User, 1)
    if user:
        user.name = "João Silva"
        user.age = 31
        session.commit()
    
    # Update em massa
    session.query(User).filter(User.is_active == False).update(
        {"is_active": True}
    )
    session.commit()
```

### 3.5 DELETE - Remover Dados

```python
with Session() as session:
    # Buscar e remover
    user = session.get(User, 1)
    if user:
        session.delete(user)
        session.commit()
    
    # Deletar em massa
    session.query(User).filter(User.is_active == False).delete()
    session.commit()
```

---

## 4. Consultas Avançadas

### 4.1 Ordenação e Limite

```python
with Session() as session:
    # Ordenar
    users = session.query(User).order_by(User.name).all()
    users = session.query(User).order_by(User.age.desc()).all()
    
    # Limitar resultados
    users = session.query(User).limit(10).all()
    
    # Paginação
    page = 2
    per_page = 10
    users = session.query(User).offset((page - 1) * per_page).limit(per_page).all()
```

### 4.2 Agregações

```python
from sqlalchemy import func

with Session() as session:
    # Contar
    count = session.query(func.count(User.id)).scalar()
    
    # Soma
    total_salary = session.query(func.sum(User.salary)).scalar()
    
    # Média
    avg_age = session.query(func.avg(User.age)).scalar()
    
    # Máximo e Mínimo
    max_age = session.query(func.max(User.age)).scalar()
    min_age = session.query(func.min(User.age)).scalar()
    
    # Group By
    results = session.query(
        User.is_active,
        func.count(User.id)
    ).group_by(User.is_active).all()
    
    for is_active, count in results:
        print(f"Active={is_active}: {count} users")
```

### 4.3 Joins

```python
with Session() as session:
    # Join implícito (relationship)
    employees = session.query(Employee).join(Department).filter(
        Department.name == "TI"
    ).all()
    
    # Join explícito
    results = session.query(Employee, Department).join(
        Department, Employee.department_id == Department.id
    ).all()
    
    for employee, department in results:
        print(f"{employee.name} - {department.name}")
    
    # Left Join
    results = session.query(Employee, Department).outerjoin(
        Department, Employee.department_id == Department.id
    ).all()
```

### 4.4 Subqueries

```python
from sqlalchemy import func

with Session() as session:
    # Subquery: funcionários em departamentos com mais de 5 pessoas
    subq = session.query(
        Employee.department_id,
        func.count(Employee.id).label("count")
    ).group_by(Employee.department_id).having(
        func.count(Employee.id) > 5
    ).subquery()
    
    employees = session.query(Employee).join(
        subq, Employee.department_id == subq.c.department_id
    ).all()
```

---

## 5. SQL Raw

```python
from sqlalchemy import text

with Session() as session:
    # Query simples
    result = session.execute(text("SELECT * FROM users WHERE age > :age"), {"age": 25})
    for row in result:
        print(row)
    
    # Com mapeamento para modelo
    result = session.execute(text("SELECT * FROM users WHERE age > :age"), {"age": 25})
    users = result.mappings().all()
    for user in users:
        print(user["name"], user["email"])
```

---

## 6. Exemplo Completo

```python
from sqlalchemy import create_engine, Column, Integer, String, Float, ForeignKey, func
from sqlalchemy.orm import declarative_base, sessionmaker, relationship
from typing import List, Optional

# Configuração
Base = declarative_base()

class Department(Base):
    __tablename__ = "departments"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    employees = relationship("Employee", back_populates="department")

class Employee(Base):
    __tablename__ = "employees"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
    salary = Column(Float, default=0.0)
    department_id = Column(Integer, ForeignKey("departments.id"))
    
    department = relationship("Department", back_populates="employees")

class EmployeeRepository:
    """Repository for Employee operations."""
    
    def __init__(self, session):
        self.session = session
    
    def create(self, name: str, email: str, salary: float, department_id: int) -> Employee:
        employee = Employee(name=name, email=email, salary=salary, department_id=department_id)
        self.session.add(employee)
        self.session.commit()
        return employee
    
    def get_by_id(self, employee_id: int) -> Optional[Employee]:
        return self.session.get(Employee, employee_id)
    
    def get_all(self) -> List[Employee]:
        return self.session.query(Employee).all()
    
    def get_by_department(self, department_name: str) -> List[Employee]:
        return self.session.query(Employee).join(Department).filter(
            Department.name == department_name
        ).all()
    
    def get_salary_stats(self) -> dict:
        result = self.session.query(
            func.count(Employee.id).label("count"),
            func.sum(Employee.salary).label("total"),
            func.avg(Employee.salary).label("average")
        ).one()
        return {"count": result.count, "total": result.total, "average": result.average}
    
    def update_salary(self, employee_id: int, new_salary: float) -> Optional[Employee]:
        employee = self.get_by_id(employee_id)
        if employee:
            employee.salary = new_salary
            self.session.commit()
        return employee
    
    def delete(self, employee_id: int) -> bool:
        employee = self.get_by_id(employee_id)
        if employee:
            self.session.delete(employee)
            self.session.commit()
            return True
        return False

# Uso
if __name__ == "__main__":
    engine = create_engine("sqlite:///company.db", echo=True)
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)
    
    with Session() as session:
        # Criar departamentos
        ti = Department(name="TI")
        rh = Department(name="RH")
        session.add_all([ti, rh])
        session.commit()
        
        # Usar repository
        repo = EmployeeRepository(session)
        
        # Criar funcionários
        repo.create("João", "joao@empresa.com", 5000.0, ti.id)
        repo.create("Maria", "maria@empresa.com", 6000.0, ti.id)
        repo.create("Pedro", "pedro@empresa.com", 4500.0, rh.id)
        
        # Consultas
        print("Todos:", repo.get_all())
        print("TI:", repo.get_by_department("TI"))
        print("Stats:", repo.get_salary_stats())
```

---

## 7. Referência Rápida

| Operação | Código |
|----------|--------|
| Criar engine | `create_engine("sqlite:///db.db")` |
| Criar tabelas | `Base.metadata.create_all(engine)` |
| Criar sessão | `Session = sessionmaker(bind=engine)` |
| Adicionar | `session.add(obj)` |
| Buscar por ID | `session.get(Model, id)` |
| Buscar todos | `session.query(Model).all()` |
| Filtrar | `session.query(Model).filter(...)` |
| Ordenar | `.order_by(Model.col)` |
| Limitar | `.limit(10)` |
| Atualizar | `obj.attr = value; session.commit()` |
| Deletar | `session.delete(obj)` |
| Commit | `session.commit()` |
| Rollback | `session.rollback()` |

---

## Referências

- [Documentação Oficial](https://docs.sqlalchemy.org/)
- [Tutorial ORM](https://docs.sqlalchemy.org/en/14/orm/tutorial.html)

---

[← Selenium](Selenium.md) | [Voltar ao Índice](PythonBook.md) | [Próximo: Arrow →](Arrow.md)

