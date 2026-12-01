# TripCraft ✈️

**Plataforma Web de Planejamento e Organização de Viagens**

Projeto acadêmico desenvolvido para a disciplina de **Programação Web** do curso de Engenharia de Software da Universidade Federal do Amazonas (UFAM), Instituto de Ciências Exatas e Tecnologia (ICET).

## Sobre o projeto

O TripCraft centraliza o planejamento de viagens em uma plataforma web, permitindo organizar roteiros, acompanhar despesas, consultar mapas e descobrir pontos turísticos. O sistema integra uma interface responsiva, uma API REST e um banco de dados relacional PostgreSQL.

## Funcionalidades

- Cadastro, autenticação e encerramento de sessão.
- Cadastro, consulta, edição e exclusão de viagens.
- Pesquisa por título ou destino e filtros por situação da viagem.
- Gerenciamento de atividades e roteiros organizados por data e horário.
- Marcação de atividades como concluídas ou pendentes.
- Cadastro, edição, consulta e exclusão de despesas, com filtros por categoria.
- Resumo financeiro com orçamento, total gasto, saldo e alerta de orçamento excedido.
- Mapas interativos, rotas do roteiro e trajetos personalizados.
- Sugestões turísticas e inclusão de pontos turísticos no roteiro.
- Alternância entre temas claro e escuro.

## Tecnologias utilizadas

| Camada | Tecnologias |
| --- | --- |
| Front-end | HTML5, CSS3, JavaScript, Bootstrap 5.3.3, Bootstrap Icons |
| Back-end | Node.js, Express 4, API REST |
| Banco de dados | PostgreSQL, driver `pg` |
| Autenticação | bcrypt, express-session |
| Configuração | dotenv, npm |
| Mapas e rotas | Leaflet, OpenStreetMap, CARTO, Nominatim, OSRM |
| Sugestões turísticas | Overpass API e catálogo JavaScript |
| Multimídia | Wikimedia Commons |
| Testes | node:test, node:assert/strict, Fetch API |
| Versionamento | Git e GitHub |

## Arquitetura e estrutura do projeto

O Express disponibiliza os arquivos estáticos do Front-end e a API REST na mesma origem. As rotas encaminham as requisições aos controllers, que aplicam validações e regras de negócio. Os models realizam as consultas ao PostgreSQL, enquanto os middlewares protegem as operações privadas. O navegador também consulta serviços geográficos externos.

```text
tripcraft/
├── backend/
│   ├── src/
│   │   ├── config/         # Conexão com PostgreSQL
│   │   ├── controllers/    # Operações e regras de negócio
│   │   ├── middlewares/    # Controle de autenticação
│   │   ├── models/         # Consultas ao banco de dados
│   │   ├── routes/         # Rotas da API REST
│   │   ├── utils/          # Validações e tratamento de erros
│   │   ├── app.js
│   │   └── server.js
│   └── tests/
│       └── api.test.js
├── frontend/
│   ├── css/
│   ├── js/
│   ├── index.html
│   ├── auth.html
│   ├── dashboard.html
│   ├── viagem-form.html
│   └── viagem.html
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

O projeto também inclui o script `schema.sql`, utilizado para inicializar o banco de dados. Consulte sua localização no repositório.

## Banco de dados

| Tabela | Responsabilidade |
| --- | --- |
| `usuarios` | Armazenar contas e hashes das senhas. |
| `viagens` | Armazenar destino, período, orçamento e proprietário da viagem. |
| `atividades` | Armazenar os compromissos e passeios de cada viagem. |
| `despesas` | Armazenar os registros financeiros de cada viagem. |

Relacionamentos: um usuário pode possuir várias viagens; cada viagem pode possuir várias atividades e despesas. A exclusão de uma viagem remove seus registros dependentes por meio de `ON DELETE CASCADE`.

## Instalação e execução local

### 1. Pré-requisitos

- Node.js (versão 22 recomendada) e npm.
- PostgreSQL instalado e em execução.
- Git (para clonar o repositório).
- pgAdmin (opcional).
- Internet para instalação das dependências e carregamento dos serviços externos.

### 2. Obter o projeto

Clone o repositório utilizando a URL disponibilizada no botão **Code** do GitHub ou baixe o ZIP e extraia os arquivos. Abra um terminal na pasta que contém o `package.json`.

### 3. Instalar as dependências

```bash
npm ci
```

### 4. Configurar o PostgreSQL

No pgAdmin, abra o Query Tool conectado ao banco administrativo (por exemplo, `postgres`) e execute:

```sql
CREATE DATABASE tripcraft;
```

Em seguida, conecte-se ao banco `tripcraft`, abra o Query Tool, carregue o arquivo `schema.sql` do projeto e execute todo o script. Confirme a criação das quatro tabelas.

### 5. Configurar as variáveis de ambiente

Na raiz do projeto, crie um arquivo `.env` a partir de `.env.example`. No PowerShell:

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

Edite o `.env` conforme as configurações locais:

```dotenv
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tripcraft
DB_USER=postgres
DB_PASSWORD=sua_senha_local
SESSION_SECRET=substitua_por_um_segredo_aleatorio
```

Para gerar um segredo aleatório, utilize `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` e copie o resultado para `SESSION_SECRET`.

**Atenção:** não publique o arquivo `.env` nem credenciais reais no GitHub.

### 6. Iniciar a aplicação

```bash
npm start
```

Abra [http://localhost:3000](http://localhost:3000) no navegador. O Front-end é servido pelo próprio Express; não é necessário iniciar outro servidor.

Para desenvolvimento com reinicialização automática:

```bash
npm run dev
```

### 7. Verificar a conexão

Acesse [http://localhost:3000/api/health](http://localhost:3000/api/health). Resposta esperada quando o servidor e o banco estiverem disponíveis:

```json
{"status":"ok","database":"connected"}
```

## API REST

As rotas privadas utilizam autenticação por cookie de sessão. Os parâmetros `:id` representam os identificadores dos recursos.

| Método | Endpoint | Finalidade | Acesso |
| --- | --- | --- | --- |
| GET | `/api/health` | Verificar servidor e banco | Público |
| POST | `/api/auth/cadastro` | Cadastrar usuário | Público |
| POST | `/api/auth/login` | Autenticar usuário | Público |
| POST | `/api/auth/logout` | Encerrar sessão | Privado |
| GET | `/api/auth/me` | Consultar usuário autenticado | Privado |
| GET | `/api/viagens` | Listar viagens próprias; busca opcional `?busca=Manaus` | Privado |
| POST | `/api/viagens` | Cadastrar viagem | Privado |
| GET | `/api/viagens/:id` | Consultar viagem | Privado |
| PUT | `/api/viagens/:id` | Editar viagem | Privado |
| DELETE | `/api/viagens/:id` | Excluir viagem | Privado |
| GET | `/api/viagens/:id/atividades` | Listar atividades | Privado |
| POST | `/api/viagens/:id/atividades` | Cadastrar atividade | Privado |
| PUT | `/api/atividades/:id` | Editar atividade | Privado |
| PATCH | `/api/atividades/:id/conclusao` | Alterar conclusão | Privado |
| DELETE | `/api/atividades/:id` | Excluir atividade | Privado |
| GET | `/api/viagens/:id/despesas` | Listar despesas | Privado |
| POST | `/api/viagens/:id/despesas` | Cadastrar despesa | Privado |
| PUT | `/api/despesas/:id` | Editar despesa | Privado |
| DELETE | `/api/despesas/:id` | Excluir despesa | Privado |
| GET | `/api/viagens/:id/resumo` | Consultar resumo financeiro | Privado |

## Testes

O arquivo `backend/tests/api.test.js` contém testes de integração da API, incluindo autenticação, operações de gerenciamento e verificações de acesso.

Antes de executar, crie um banco separado para testes (por exemplo, `tripcraft_test`), execute nele o `schema.sql` e configure `DB_NAME` para esse banco no `.env`.

```bash
npm test
```

Após os testes, restaure a configuração do banco de desenvolvimento. Não execute a suíte em um banco com dados importantes. Os testes utilizam datas fixas de dezembro de 2026; verificações de status temporal poderão exigir atualização dessas datas.

## Segurança e limitações

- Senhas protegidas por hash bcrypt e consultas SQL parametrizadas.
- Rotas privadas protegidas por sessão e verificação de propriedade dos registros.
- Validação dos dados no servidor e restrições de integridade no banco.
- Sessões mantidas em memória, perdidas ao reiniciar o servidor.
- Mapas, sugestões e vídeos dependem da disponibilidade de serviços externos; estimativas de rota não são garantidas.
- A administração técnica ocorre no ambiente de desenvolvimento e infraestrutura, sem painel administrativo exclusivo.
- A aplicação foi concebida para execução acadêmica local; recomenda-se revisar os controles de segurança antes de uma publicação em produção.

## Possibilidades de evolução

- Recuperação de senha e confirmação de e-mail.
- Planejamento colaborativo de viagens.
- Exportação de roteiros e relatórios financeiros.
- Armazenamento persistente de sessões e ampliação dos testes.

## Equipe e contexto acadêmico

- **Instituição:** Universidade Federal do Amazonas — UFAM / ICET
- **Curso:** Engenharia de Software
- **Disciplina:** Programação Web
- **Período:** 2º semestre de 2026
- **Professor(a):** Antônio Alberto
- **Integrantes:** Marcos Gabriel Peixoto Almeida, Luanna Vitoria Benezar Viana e Hélio Nogueira da Silva

---

TripCraft — Projeto acadêmico, 2026.
