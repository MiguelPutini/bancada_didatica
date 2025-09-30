

Criar pasta do projeto e entrar

mkdir C:\Users\<seu_usuario>\bancada-mqtt-api
cd C:\Users\<seu_usuario>\bancada-mqtt-api


Criar ambiente virtual (venv)

python -m venv .venv


Ativar o ambiente virtual

.\.venv\Scripts\Activate.ps1


⚠️ Se der erro de execução, rode:

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser


e depois tente ativar novamente.

Criar requirements.txt com as dependências

@"
fastapi==0.115.0
uvicorn[standard]==0.30.0
paho-mqtt==1.6.1
SQLAlchemy==2.0.36
python-dotenv==1.0.1
mysql-connector-python==9.0.0
pydantic==2.9.2
"@ > requirements.txt


Instalar dependências no venv

pip install -r requirements.txt


Criar pasta src e arquivo __init__.py

mkdir src
New-Item -Path src\__init__.py -ItemType File


Criar arquivo .env (abrirá no Notepad para você colar as variáveis)

notepad .env


Conteúdo sugerido para .env:

MQTT_BROKER_HOST=localhost
MQTT_BROKER_PORT=1883
MQTT_USERNAME=
MQTT_PASSWORD=
MQTT_TOPICS=bancada/camila/#

MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=bancada_user
MYSQL_PASSWORD=senha_forte_aqui
MYSQL_DB=bancada_db

API_HOST=0.0.0.0
API_PORT=8000


Criar .gitignore para não versionar arquivos indesejados

@"
.venv/
__pycache__/
*.pyc
.env
"@ > .gitignore


Criar o banco no MySQL (rodar dentro do console do MySQL, não no PowerShell):

CREATE DATABASE bancada_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'bancada_user'@'localhost' IDENTIFIED BY 'SENHA_FORTE_AQUI';
GRANT ALL PRIVILEGES ON bancada_db.* TO 'bancada_user'@'localhost';
FLUSH PRIVILEGES;


Rodar script de criação das tabelas (depois que você criar o arquivo create_db.py)

python create_db.py


Rodar a API (subir FastAPI + consumidor MQTT)

uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload


Testar no navegador ou via Swagger
Abra:
👉 http://127.0.0.1:8000/docs
