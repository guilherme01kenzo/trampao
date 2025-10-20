# 🧠 Persistência de Dados para a Bancada Smart 4.0 N1 (IoT)

Este repositório contém o código responsável pela **persistência de dados coletados pela bancada Smart 4.0 N1**, utilizando um banco de dados **MySQL**.
O objetivo é **armazenar e gerenciar os dados de sensores e dispositivos conectados à bancada**, facilitando a análise e o monitoramento em tempo real.

---

## ⚙️ Requisitos

* **Python 3.x**
* **MySQL Server**
* **Biblioteca:** `mysql-connector-python`
* **Biblioteca:** `python-dotenv`

---

## 🚀 Configuração do Ambiente

### 1️⃣ Clone o repositório

```bash
git clone <link do repositório>
```

### 2️⃣ Instale as dependências

```bash
pip install -r requirements.txt
```

### 3️⃣ Configure as variáveis de ambiente

Crie um arquivo **.env** na raiz do projeto com as informações do modelo.
Exemplo:

```env
DB_HOST=localhost
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_NAME=iot_camila_db
```

### 4️⃣ Crie o banco de dados e as tabelas

Execute o script SQL no seu servidor MySQL:

```bash
mysql -u seu_usuario -p seu_banco_de_dados < data/iot_camila_db.sql
```

### Execute o programa

Abra um terminal e, com o ambiente virtual ativado, execute esse código:
```bash
uvicorn app.main:app --reload
```
Em outro terminal, também com o ambiente virtual ativo, execute esse código:
```bash
python mqtt_consumer/consumer.py
```

---

## 🧩 Observações

* Certifique-se de que o serviço **MySQL** está em execução antes de iniciar o projeto.
* O módulo `database.py` pode ser importado em outros scripts para realizar operações no banco de dados de forma centralizada.

---
