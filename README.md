# 📋 Nominata FAAMA - Documentação Técnica

## 🎯 Visão Geral

**Nominata FAAMA** é uma aplicação web desenvolvida para coleta de dados de estudantes de teologia, armazenamento, tratamento e apresentação em formato de nominata anual tradicional.

### Público-alvo

- Time da coordenação, docentes e ministeriais do curso de teologia do FAAMA
- Estudantes do curso de teologia
- Representantes de campo
- Interessados em conhecer melhor os formandos do curso de teologia

---

## 🏗️ Arquitetura da Aplicação

### Stack Tecnológica

**Backend:**

- **Framework:** NestJS
- **Runtime:** Node.js 18.19.0
- **Linguagem:** TypeScript 4.8.4
- **Banco de Dados:** MySQL
- **ORM/Query Builder:** Knex.js

**Frontend:**

- **Framework:** Angular 15.0.5
- **Runtime:** Node.js 18.19.0
- **Linguagem:** TypeScript 4.8.4

**Infraestrutura:**

- **Hospedagem:** Azure App Service
- **Banco de Dados:** Azure Database (MySQL)
- **CI/CD:** GitHub Actions

---

## 🛠️ Tecnologias Utilizadas

### Backend

| Tecnologia     | Versão  | Descrição                      |
| -------------- | ------- | ------------------------------ |
| **NestJS**     | ^9.0.0  | Framework Node.js modular      |
| **TypeScript** | 4.8.4   | Linguagem com tipagem estática |
| **Knex.js**    | ^2.3.0  | Query builder SQL              |
| **MySQL2**     | ^2.3.3  | Driver MySQL                   |
| **JWT**        | ^10.0.1 | Autenticação e autorização     |
| **Bcrypt**     | ^5.1.0  | Hash de senhas                 |
| **Passport**   | ^0.6.0  | Middleware de autenticação     |
| **Nodemailer** | ^6.9.3  | Envio de emails                |
| **Node-Cron**  | ^3.0.2  | Agendamento de tarefas         |

### Frontend

| Tecnologia     | Versão | Descrição                     |
| -------------- | ------ | ----------------------------- |
| **Angular**    | 15.0.5 | Framework frontend            |
| **PrimeNG**    | Latest | Componentes UI                |
| **RxJS**       | Latest | Programação reativa           |
| **Ngx-Toastr** | Latest | Notificações toast            |
| **jsPDF**      | Latest | Geração de PDFs               |
| **XLSX**       | Latest | Manipulação de arquivos Excel |

### DevOps & Infraestrutura

- **Azure App Service**: Hospedagem da aplicação
- **Azure Database**: Banco de dados gerenciado
- **GitHub Actions**: CI/CD

---

## 📁 Estrutura do Projeto

### Backend (`/backend`)

```
backend/
├── src/
│   ├── modules/                 # Módulos de negócio
│   │   ├── students/           # Gerenciamento de estudantes
│   │   ├── professors/         # Gerenciamento de professores
│   │   ├── nominatas/          # Gerenciamento de nominatas
│   │   ├── approvals/          # Sistema de aprovações
│   │   ├── info/               # Informações dos estudantes
│   │   ├── invites/            # Sistema de convites
│   │   ├── vacancies/          # Gestão de vagas
│   │   ├── field-reps/         # Representantes de campo
│   │   ├── resources/          # Recursos e parâmetros
│   │   └── shared/             # Módulos compartilhados
│   ├── shared/                 # Utilitários compartilhados
│   └── main.ts                 # Entry point da aplicação
├── migrations/                 # Migrações do banco
└── package.json
```

**Padrão de Módulos:**
Cada módulo segue a estrutura:

- `controllers/` - Controladores HTTP
- `services/` - Lógica de negócio
- `models/` - Acesso a dados
- `dto/` - Objetos de transferência de dados
- `types/` - Interfaces TypeScript

### Frontend (`/frontend`)

```
frontend/
├── src/
│   ├── app/
│   │   ├── components/         # Componentes da aplicação
│   │   │   ├── login/          # Autenticação
│   │   │   ├── nominata/       # Visualização de nominatas
│   │   │   ├── records/        # Cadastros
│   │   │   ├── approvals/      # Aprovações
│   │   │   ├── vacancies/      # Vagas
│   │   │   └── shared/         # Componentes compartilhados
│   │   ├── services/          # Serviços Angular
│   │   └── ...
│   ├── assets/                # Recursos estáticos
│   └── environments/          # Configurações de ambiente
├── package.json
└── ...
```

---

## ⚙️ Configuração e Instalação

### Pré-requisitos

- Node.js 18.19.0+
- npm 10.2.3+
- MySQL 8.0+
- Git

### Instalação Local

1. **Clone o repositório**

```bash
git clone https://github.com/seu-usuario/nominata-faama.git
cd nominata-faama
```

2. **Configuração do Backend**

```bash
cd backend
npm install
```

3. **Configuração do Frontend**

```bash
cd frontend
npm install
```

4. **Configuração do Banco de Dados**

```bash
# Execute as migrações
cd backend
npx knex migrate:latest
```

5. **Configuração das Variáveis de Ambiente**

Crie o arquivo `backend/.env`:

```env
SQL_DEV_HOST=localhost
SQL_DEV_PORT=3306
SQL_DEV_USER=root
SQL_DEV_PASS=senha_mysql
SQL_DEV_DB=nominata_faama
JWT_SECRET=seu_jwt_secret_aqui
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=seu_email@gmail.com
EMAIL_PASS=sua_senha_email
```

### Executando a Aplicação

1. **Backend**

```bash
cd backend
npm run dev
```

2. **Frontend**

```bash
cd frontend
npm start
```

3. **Acesso**

- Frontend: `http://localhost:4200`
- Backend API: `http://localhost:3000`

---

## 🔌 API Reference

### Base URL

```
http://localhost:3000
```

### Autenticação

#### POST `/auth/login`

Realiza login no sistema.

**Body:**

```json
{
  "email": "usuario@email.com",
  "password": "senha123"
}
```

**Response:**

```json
{
  "access_token": "jwt_token_here",
  "user": {
    "id": 1,
    "email": "usuario@email.com",
    "roles": ["ESTUDANTE"]
  }
}
```

---

### Estudantes

#### GET `/students`

Lista todos os estudantes.

**Headers:** `Authorization: Bearer {token}`

**Response:**

```json
[
  {
    "id": 1,
    "person_id": 1,
    "person": {
      "name": "João Silva",
      "email": "joao@email.com"
    }
  }
]
```

#### GET `/students/:id`

Busca um estudante específico.

#### POST `/students`

Cria um novo estudante.

**Body:**

```json
{
  "person_id": 1,
  "hiring_status_id": 1,
  "association_id": 1
}
```

#### PUT `/students`

Atualiza um estudante.

#### DELETE `/students/:id`

Remove um estudante.

---

### Professores

#### GET `/professors`

Lista todos os professores.

#### GET `/professors/:id`

Busca um professor específico.

#### POST `/professors`

Cria um novo professor.

#### PUT `/professors`

Atualiza um professor.

#### DELETE `/professors/:id`

Remove um professor.

---

### Nominatas

#### GET `/nominatas`

Lista todas as nominatas.

#### GET `/nominatas/:id`

Busca uma nominata específica.

#### POST `/nominatas`

Cria uma nova nominata.

#### PUT `/nominatas`

Atualiza uma nominata.

#### DELETE `/nominatas/:id`

Remove uma nominata.

#### PUT `/nominatas/students`

Atualiza estudantes de uma nominata.

#### PUT `/nominatas/professors`

Atualiza professores de uma nominata.

---

### Aprovações

#### GET `/approvals`

Lista todas as aprovações pendentes.

#### GET `/approvals/students`

Lista estudantes pendentes de aprovação.

#### GET `/approvals/representations`

Lista representações pendentes de aprovação.

#### POST `/approvals`

Cria uma nova solicitação de aprovação.

#### PUT `/approvals`

Aprova ou rejeita uma solicitação.

---

### Convites

#### GET `/invites`

Lista todos os convites.

#### GET `/invites/rep/:repId`

Lista convites de um representante específico.

#### GET `/invites/notEvaluated`

Lista convites não avaliados.

#### GET `/invites/student`

Lista convites do estudante logado.

#### POST `/invites`

Cria um novo convite.

#### PUT `/invites`

Atualiza um convite.

#### DELETE `/invites/:id`

Remove um convite.

---

### Vagas

#### GET `/vacancies`

Lista todas as vagas.

#### GET `/vacancies/:id`

Busca uma vaga específica.

#### POST `/vacancies`

Cria uma nova vaga.

#### PUT `/vacancies`

Atualiza uma vaga.

#### DELETE `/vacancies/:id`

Remove uma vaga.

#### POST `/vacancies/students`

Associa estudante a uma vaga.

#### DELETE `/vacancies/students/:id`

Remove associação estudante-vaga.

---

### Representantes de Campo

#### GET `/field-reps`

Lista todos os representantes.

#### GET `/field-reps/:id`

Busca um representante específico.

#### POST `/field-reps`

Cria um novo representante.

#### PUT `/field-reps`

Atualiza um representante.

#### DELETE `/field-reps/:id`

Remove um representante.

#### POST `/field-reps/favorites`

Define favorito.

---

### Recursos - Graus Acadêmicos

#### GET `/academic-degrees`

Lista todos os graus acadêmicos.

#### GET `/academic-degrees/:id`

Busca um grau específico.

#### POST `/academic-degrees`

Cria um novo grau.

#### PUT `/academic-degrees`

Atualiza um grau.

#### DELETE `/academic-degrees/:id`

Remove um grau.

---

### Recursos - Associações

#### GET `/associations`

Lista todas as associações.

#### GET `/associations/:id`

Busca uma associação específica.

#### POST `/associations`

Cria uma nova associação.

#### PUT `/associations`

Atualiza uma associação.

#### DELETE `/associations/:id`

Remove uma associação.

---

### Recursos - Status de Contratação

#### GET `/hiring-status`

Lista todos os status de contratação.

#### GET `/hiring-status/:id`

Busca um status específico.

#### POST `/hiring-status`

Cria um novo status.

#### PUT `/hiring-status`

Atualiza um status.

#### DELETE `/hiring-status/:id`

Remove um status.

---

### Recursos - Estado Civil

#### GET `/marital-status`

Lista todos os estados civis.

#### GET `/marital-status/:id`

Busca um estado civil específico.

#### POST `/marital-status`

Cria um novo estado civil.

#### PUT `/marital-status`

Atualiza um estado civil.

#### DELETE `/marital-status/:id`

Remove um estado civil.

---

### Recursos - Uniões

#### GET `/unions`

Lista todas as uniões.

#### GET `/unions/:id`

Busca uma união específica.

#### POST `/unions`

Cria uma nova união.

#### PUT `/unions`

Atualiza uma união.

#### DELETE `/unions/:id`

Remove uma união.

---

### Recursos - Tipos de Idioma

#### GET `/language-types`

Lista todos os tipos de idioma.

#### GET `/language-types/:id`

Busca um tipo específico.

#### POST `/language-types`

Cria um novo tipo.

#### PUT `/language-types`

Atualiza um tipo.

#### DELETE `/language-types/:id`

Remove um tipo.

---

### Recursos - Tipos de Experiência Eclesiástica

#### GET `/ecl-exp-types`

Lista todos os tipos de experiência eclesiástica.

#### GET `/ecl-exp-types/:id`

Busca um tipo específico.

#### POST `/ecl-exp-types`

Cria um novo tipo.

#### PUT `/ecl-exp-types`

Atualiza um tipo.

#### DELETE `/ecl-exp-types/:id`

Remove um tipo.

---

### Recursos - Tipos de Experiência Evangelística

#### GET `/evang-exp-types`

Lista todos os tipos de experiência evangelística.

#### GET `/evang-exp-types/:id`

Busca um tipo específico.

#### POST `/evang-exp-types`

Cria um novo tipo.

#### PUT `/evang-exp-types`

Atualiza um tipo.

#### DELETE `/evang-exp-types/:id`

Remove um tipo.

---

### Recursos - Tipos de Dons

#### GET `/endowments-types`

Lista todos os tipos de dons.

#### GET `/endowments-types/:id`

Busca um tipo específico.

#### POST `/endowments-types`

Cria um novo tipo.

#### PUT `/endowments-types`

Atualiza um tipo.

#### DELETE `/endowments-types/:id`

Remove um tipo.

---

### Recursos - Tipos de Publicação

#### GET `/publication-types`

Lista todos os tipos de publicação.

#### GET `/publication-types/:id`

Busca um tipo específico.

#### POST `/publication-types`

Cria um novo tipo.

#### PUT `/publication-types`

Atualiza um tipo.

#### DELETE `/publication-types/:id`

Remove um tipo.

---

### Recursos - Tipos de Ministério

#### GET `/ministry-types`

Lista todos os tipos de ministério.

#### GET `/ministry-types/:id`

Busca um tipo específico.

#### POST `/ministry-types`

Cria um novo tipo.

#### PUT `/ministry-types`

Atualiza um tipo.

#### DELETE `/ministry-types/:id`

Remove um tipo.

---

### Informações do Estudante - Formação Acadêmica

#### GET `/academic-formations`

Lista todas as formações acadêmicas.

#### GET `/academic-formations/student/:studentId`

Lista formações de um estudante.

#### POST `/academic-formations`

Cria uma nova formação.

#### PUT `/academic-formations`

Atualiza uma formação.

#### DELETE `/academic-formations/:id`

Remove uma formação.

---

### Informações do Estudante - Cônjuges

#### GET `/spouses`

Lista todos os cônjuges.

#### GET `/spouses/student/:studentId`

Busca cônjuge de um estudante.

#### POST `/spouses`

Cria um novo cônjuge.

#### PUT `/spouses`

Atualiza um cônjuge.

#### DELETE `/spouses/:id`

Remove um cônjuge.

---

### Informações do Estudante - Filhos

#### GET `/children`

Lista todos os filhos.

#### GET `/children/student/:studentId`

Lista filhos de um estudante.

#### POST `/children`

Cria um novo filho.

#### PUT `/children`

Atualiza um filho.

#### DELETE `/children/:id`

Remove um filho.

---

### Informações do Estudante - Cursos

#### GET `/courses`

Lista todos os cursos.

#### GET `/courses/student/:studentId`

Lista cursos de um estudante.

#### POST `/courses`

Cria um novo curso.

#### PUT `/courses`

Atualiza um curso.

#### DELETE `/courses/:id`

Remove um curso.

---

### Informações do Estudante - Idiomas

#### GET `/languages`

Lista todos os idiomas.

#### GET `/languages/student/:studentId`

Lista idiomas de um estudante.

#### POST `/languages`

Cria um novo idioma.

#### PUT `/languages`

Atualiza um idioma.

#### DELETE `/languages/:id`

Remove um idioma.

---

### Informações do Estudante - Experiências Profissionais

#### GET `/professional-experiences`

Lista todas as experiências profissionais.

#### GET `/professional-experiences/student/:studentId`

Lista experiências de um estudante.

#### POST `/professional-experiences`

Cria uma nova experiência.

#### PUT `/professional-experiences`

Atualiza uma experiência.

#### DELETE `/professional-experiences/:id`

Remove uma experiência.

---

### Informações do Estudante - Experiências Eclesiásticas

#### GET `/ecl-experiences`

Lista todas as experiências eclesiásticas.

#### GET `/ecl-experiences/student/:studentId`

Lista experiências de um estudante.

#### POST `/ecl-experiences`

Cria uma nova experiência.

#### PUT `/ecl-experiences`

Atualiza uma experiência.

#### DELETE `/ecl-experiences/:id`

Remove uma experiência.

---

### Informações do Estudante - Experiências Evangelísticas

#### GET `/evangelistic-experiences`

Lista todas as experiências evangelísticas.

#### GET `/evangelistic-experiences/student/:studentId`

Lista experiências de um estudante.

#### POST `/evangelistic-experiences`

Cria uma nova experiência.

#### PUT `/evangelistic-experiences`

Atualiza uma experiência.

#### DELETE `/evangelistic-experiences/:id`

Remove uma experiência.

---

### Informações do Estudante - Publicações

#### GET `/publications`

Lista todas as publicações.

#### GET `/publications/student/:studentId`

Lista publicações de um estudante.

#### POST `/publications`

Cria uma nova publicação.

#### PUT `/publications`

Atualiza uma publicação.

#### DELETE `/publications/:id`

Remove uma publicação.

---

### Informações do Estudante - Dons

#### GET `/endowments`

Lista todos os dons.

#### GET `/endowments/student/:studentId`

Lista dons de um estudante.

#### POST `/endowments`

Cria um novo dom.

#### PUT `/endowments`

Atualiza um dom.

#### DELETE `/endowments/:id`

Remove um dom.

---

### Informações do Estudante - Ordenações

#### GET `/ordinations`

Lista todas as ordenações.

#### GET `/ordinations/student/:studentId`

Lista ordenações de um estudante.

#### POST `/ordinations`

Cria uma nova ordenação.

#### PUT `/ordinations`

Atualiza uma ordenação.

#### DELETE `/ordinations/:id`

Remove uma ordenação.

---

### Informações do Estudante - Ministérios Relacionados

#### GET `/related-ministries`

Lista todos os ministérios relacionados.

#### GET `/related-ministries/student/:studentId`

Lista ministérios de um estudante.

#### POST `/related-ministries`

Cria um novo ministério.

#### PUT `/related-ministries`

Atualiza um ministério.

#### DELETE `/related-ministries/:id`

Remove um ministério.

---

### Informações do Estudante - Fotos

#### GET `/student-photos`

Lista todas as fotos de estudantes.

#### GET `/student-photos/student/:studentId`

Lista fotos de um estudante.

#### POST `/student-photos`

Cria uma nova foto.

#### PUT `/student-photos`

Atualiza uma foto.

#### DELETE `/student-photos/:id`

Remove uma foto.

---

### Usuários

#### GET `/users`

Lista todos os usuários.

#### GET `/users/to-approve`

Lista usuários pendentes de aprovação.

#### POST `/users`

Cria um novo usuário.

#### PUT `/users`

Atualiza um usuário.

#### PUT `/users/approve`

Aprova um usuário.

#### DELETE `/users/:id`

Remove um usuário.

---

### Notificações

#### GET `/notifications`

Lista todas as notificações.

#### GET `/notifications/user`

Lista notificações do usuário logado.

#### POST `/notifications`

Cria uma nova notificação.

#### PUT `/notifications`

Atualiza uma notificação.

#### DELETE `/notifications/:id`

Remove uma notificação.

---

### Envio de Email

#### POST `/send-email`

Envia um email.

**Body:**

```json
{
  "to": "destinatario@email.com",
  "subject": "Assunto",
  "text": "Conteúdo do email"
}
```

---

## 📝 Códigos de Status HTTP

- `200` - Sucesso
- `201` - Criado com sucesso
- `400` - Requisição inválida
- `401` - Não autorizado
- `403` - Acesso negado
- `404` - Não encontrado
- `500` - Erro interno do servidor

---

## 🔐 Autenticação e Autorização

A API utiliza JWT (JSON Web Tokens) para autenticação. Todas as rotas protegidas requerem o header:

```
Authorization: Bearer {seu_jwt_token}
```

### Roles do Sistema

- **ADMINISTRACAO** - Acesso total ao sistema
- **DIRECAO** - Acesso de direção
- **ESTUDANTE** - Acesso de estudante
- **REPRESENTANTE** - Acesso de representante de campo

---

## 📊 Estrutura do Banco de Dados

O sistema utiliza MySQL com as seguintes tabelas principais:

- `people` - Dados pessoais
- `users` - Usuários do sistema
- `students` - Estudantes
- `professors` - Professores
- `nominatas` - Nominatas anuais
- `vacancies` - Vagas disponíveis
- `invites` - Convites para vagas
- `field_reps` - Representantes de campo

E diversas tabelas de recursos e informações complementares dos estudantes.

---

## 🚀 Deploy em Servidor Local com Nginx e PM2

### Pré-requisitos do Servidor

```bash
# Atualizar sistema (Ubuntu/Debian)
sudo apt update && sudo apt upgrade -y

# Instalar Node.js 18+
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Instalar PM2 globalmente
sudo npm install -g pm2

# Instalar Nginx
sudo apt install nginx -y

# Instalar MySQL
sudo apt install mysql-server -y
```

### 1. Configuração do Banco de Dados

```bash
# Configurar MySQL
sudo mysql_secure_installation

# Acessar MySQL
sudo mysql -u root -p
```

```sql
-- Criar banco de dados
CREATE DATABASE nominata_faama;

-- Criar usuário
CREATE USER 'nominata_user'@'localhost' IDENTIFIED BY 'senha_forte_aqui';

-- Conceder privilégios
GRANT ALL PRIVILEGES ON nominata_faama.* TO 'nominata_user'@'localhost';
FLUSH PRIVILEGES;

-- Sair
EXIT;
```

### 2. Preparação dos Arquivos

```bash
# Criar diretório da aplicação
sudo mkdir -p /var/www/nominata-faama
sudo chown -R $USER:$USER /var/www/nominata-faama

# Navegar para o diretório
cd /var/www/nominata-faama

# Clonar repositório
git clone https://github.com/seu-usuario/nominata-faama.git .

# Ou fazer upload dos arquivos via SCP/SFTP
```

### 3. Configuração do Backend

```bash
# Navegar para o backend
cd /var/www/nominata-faama/backend

# Instalar dependências
npm install --production

# Configurar variáveis de ambiente
sudo nano .env
```

**Arquivo `.env` de produção:**

```env
# Banco de dados
SQL_DEV_HOST=localhost
SQL_DEV_PORT=3306
SQL_DEV_USER=nominata_user
SQL_DEV_PASS=senha_forte_aqui
SQL_DEV_DB=nominata_faama

# JWT
JWT_SECRET=seu_jwt_secret_super_seguro_aqui

# Email (configurar com dados reais)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=seu_email@gmail.com
EMAIL_PASS=sua_senha_app_gmail

# Ambiente
NODE_ENV=production
```

```bash
# Executar migrações
npx knex migrate:latest

# Testar aplicação
npm start
```

### 4. Configuração do Frontend

```bash
# Navegar para o frontend
cd /var/www/nominata-faama/frontend

# Instalar dependências
npm install

# Configurar ambiente de produção
sudo nano src/environments/environment.prod.ts
```

**Arquivo `environment.prod.ts`:**

```typescript
export const environment = {
  production: true,
  apiUrl: 'http://SEU_DOMINIO_OU_IP/api',
}
```

```bash
# Build de produção
npm run build

# Arquivos compilados estarão em dist/
```

### 5. Configuração do PM2

**Arquivo `ecosystem.config.js` no diretório raiz:**

```javascript
module.exports = {
  apps: [
    {
      name: 'nominata-backend',
      script: './backend/dist/main.js',
      cwd: '/var/www/nominata-faama',
      env: {
        NODE_ENV: 'production',
        PORT: 3000,
      },
      instances: 'max',
      exec_mode: 'cluster',
      watch: false,
      max_memory_restart: '1G',
      error_file: '/var/log/pm2/nominata-backend-error.log',
      out_file: '/var/log/pm2/nominata-backend-out.log',
      log_file: '/var/log/pm2/nominata-backend-combined.log',
      time: true,
    },
  ],
}
```

```bash
# Criar diretório de logs
sudo mkdir -p /var/log/pm2
sudo chown -R $USER:$USER /var/log/pm2

# Compilar backend TypeScript
cd /var/www/nominata-faama/backend
npm run build

# Iniciar aplicação com PM2
cd /var/www/nominata-faama
pm2 start ecosystem.config.js

# Salvar configuração PM2
pm2 save

# Configurar PM2 para iniciar no boot
pm2 startup
# Execute o comando que aparecer na tela

# Verificar status
pm2 status
pm2 logs nominata-backend
```

### 6. Configuração do Nginx

**Arquivo `/etc/nginx/sites-available/nominata-faama`:**

```nginx
server {
    listen 80;
    server_name SEU_DOMINIO_OU_IP;

    # Frontend - Angular
    location / {
        root /var/www/nominata-faama/frontend/dist;
        index index.html;
        try_files $uri $uri/ /index.html;

        # Cache para assets estáticos
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }

    # Backend - API
    location /api/ {
        proxy_pass http://localhost:3000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_redirect off;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;

        # Buffers
        proxy_buffering on;
        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
    }

    # Logs
    access_log /var/log/nginx/nominata-access.log;
    error_log /var/log/nginx/nominata-error.log;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private must-revalidate auth;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;
}
```

```bash
# Habilitar site
sudo ln -s /etc/nginx/sites-available/nominata-faama /etc/nginx/sites-enabled/

# Remover site padrão (opcional)
sudo rm /etc/nginx/sites-enabled/default

# Testar configuração
sudo nginx -t

# Reiniciar Nginx
sudo systemctl restart nginx

# Habilitar Nginx no boot
sudo systemctl enable nginx
```

### 7. Configuração HTTPS com Let's Encrypt (Opcional)

```bash
# Instalar Certbot
sudo apt install snapd
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot

# Criar link simbólico
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Obter certificado
sudo certbot --nginx -d SEU_DOMINIO

# Renovação automática
sudo crontab -e
# Adicionar linha:
# 0 12 * * * /usr/bin/certbot renew --quiet
```

### 8. Monitoramento e Logs

```bash
# Monitorar PM2
pm2 monit

# Logs do backend
pm2 logs nominata-backend --lines 100

# Logs do Nginx
sudo tail -f /var/log/nginx/nominata-access.log
sudo tail -f /var/log/nginx/nominata-error.log

# Status dos serviços
sudo systemctl status nginx
sudo systemctl status mysql
pm2 status
```

### 9. Scripts de Manutenção

**Arquivo `scripts/deploy.sh`:**

```bash
#!/bin/bash
set -e

echo "🚀 Iniciando deploy da Nominata FAAMA..."

# Backup do banco
echo "📦 Fazendo backup do banco..."
mysqldump -u nominata_user -p nominata_faama > backup_$(date +%Y%m%d_%H%M%S).sql

# Atualizar código
echo "📥 Atualizando código..."
git pull origin main

# Backend
echo "🔧 Atualizando backend..."
cd backend
npm install --production
npm run build
cd ..

# Frontend
echo "🎨 Atualizando frontend..."
cd frontend
npm install
npm run build
cd ..

# Restart PM2
echo "🔄 Reiniciando aplicação..."
pm2 restart nominata-backend

# Reload Nginx
echo "🌐 Recarregando Nginx..."
sudo nginx -s reload

echo "✅ Deploy concluído com sucesso!"
```

```bash
# Tornar executável
chmod +x scripts/deploy.sh

# Executar deploy
./scripts/deploy.sh
```

**Arquivo `scripts/backup.sh`:**

```bash
#!/bin/bash

# Diretório de backups
BACKUP_DIR="/var/backups/nominata"
DATE=$(date +%Y%m%d_%H%M%S)

# Criar diretório se não existir
mkdir -p $BACKUP_DIR

# Backup do banco
echo "Fazendo backup do banco de dados..."
mysqldump -u nominata_user -p nominata_faama > $BACKUP_DIR/db_backup_$DATE.sql

# Backup dos arquivos (opcional)
echo "Fazendo backup dos arquivos..."
tar -czf $BACKUP_DIR/files_backup_$DATE.tar.gz /var/www/nominata-faama --exclude=node_modules --exclude=dist

# Remover backups antigos (manter últimos 7 dias)
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Backup concluído: $BACKUP_DIR"
```

### 10. Troubleshooting

**Problemas Comuns:**

1. **Erro de conexão com banco:**

```bash
# Verificar se MySQL está rodando
sudo systemctl status mysql

# Testar conexão
mysql -u nominata_user -p nominata_faama
```

2. **Backend não inicia:**

```bash
# Verificar logs
pm2 logs nominata-backend

# Verificar se porta está em uso
sudo netstat -tulpn | grep :3000
```

3. **Frontend não carrega:**

```bash
# Verificar se arquivos foram buildados
ls -la /var/www/nominata-faama/frontend/dist

# Verificar logs do Nginx
sudo tail -f /var/log/nginx/nominata-error.log
```

4. **Problemas de permissão:**

```bash
# Ajustar permissões
sudo chown -R www-data:www-data /var/www/nominata-faama/frontend/dist
sudo chmod -R 755 /var/www/nominata-faama
```

### 11. Configurações de Segurança

**Firewall:**

```bash
# Configurar UFW
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 'Nginx Full'
sudo ufw allow mysql
sudo ufw status
```

**MySQL:**

```bash
# Configurar MySQL para aceitar apenas conexões locais
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# Verificar se existe: bind-address = 127.0.0.1
```

**Nginx rate limiting:**

```nginx
# Adicionar no bloco http do nginx.conf
http {
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # No bloco location /api/
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        # ... resto da configuração
    }
}
```

### 12. Manutenção Regular

**Crontab para automação:**

```bash
sudo crontab -e

# Adicionar:
# Backup diário às 2h
0 2 * * * /var/www/nominata-faama/scripts/backup.sh

# Restart semanal do PM2 (domingo às 3h)
0 3 * * 0 pm2 restart nominata-backend

# Limpeza de logs mensalmente
0 4 1 * * find /var/log/pm2 -name "*.log" -mtime +30 -delete
```

Este guia completo permite deployar a aplicação Nominata FAAMA em um servidor físico local com alta disponibilidade, monitoramento adequado e práticas de segurança recomendadas.

---

Esta documentação cobre todos os principais endpoints e funcionalidades da API Nominata FAAMA. Para informações mais específicas sobre campos obrigatórios ou estruturas de dados, consulte os DTOs correspondentes no código fonte.
